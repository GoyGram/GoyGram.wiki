# Proxy URL Parsing

GoyGram supports SOCKS5 and HTTP CONNECT proxies for MTProto connections. Proxy configuration is parsed from a URL string and applied during connection bootstrapping.

## Configuration

Set the proxy via the `proxy` parameter of the `GoyGram` constructor:

```python
app = GoyGram(
    mt_host="149.154.167.50",
    mt_port=443,
    proxy="socks5://user:pass@proxy.example.com:1080",
    api_id=12345,
    api_hash="abcdef...",
)
```

## Environment Variable Fallback

If `proxy` is not explicitly passed, GoyGram checks environment variables in order:

```python
def proxy_cfg(self) -> ProxyCfg | None:
    raw = self.proxy_url
    if not raw:
        raw = (
            os.getenv("ALL_PROXY") or os.getenv("all_proxy")
            or os.getenv("HTTPS_PROXY") or os.getenv("https_proxy")
            or os.getenv("HTTP_PROXY") or os.getenv("http_proxy")
        )
    if not raw:
        return None
    ...
```

Priority: `ALL_PROXY` → `HTTPS_PROXY` → `HTTP_PROXY` (both upper and lower case).

## ProxyCfg — URL Parsing

The proxy URL is parsed using Python's `urllib.parse`:

```python
class ProxyCfg:
    def __init__(self, scheme: str, host: str, port: int,
                 user: str | None = None, pwd: str | None = None) -> None:
        self.scheme = scheme  # "socks5", "socks5h", or "http"
        self.host = host
        self.port = port
        self.user = user
        self.pwd = pwd


def proxy_cfg(self) -> ProxyCfg | None:
    ...
    p = urllib.parse.urlparse(raw)
    scheme = p.scheme.lower()
    if scheme not in {"socks5", "socks5h", "http"}:
        return None
    if not p.hostname or not p.port:
        return None
    user = urllib.parse.unquote(p.username) if p.username else None
    pwd = urllib.parse.unquote(p.password) if p.password else None
    return ProxyCfg(scheme, p.hostname, p.port, user, pwd)
```

Supported URL formats:

```
socks5://user:pass@host:port
socks5://host:port
http://user:pass@host:port
http://host:port
```

## SOCKS5 Handshake

Full SOCKS5 implementation with username/password authentication (RFC 1929):

```python
async def socks5_handshake(self, rd: asyncio.StreamReader,
                           wr: asyncio.StreamWriter,
                           px: ProxyCfg,
                           dst_host: str, dst_port: int) -> None:
    # 1. Offer authentication methods
    methods = [0]  # NO AUTHENTICATION REQUIRED
    if px.user is not None or px.pwd is not None:
        methods.append(2)  # USERNAME/PASSWORD
    wr.write(bytes([5, len(methods), *methods]))
    await wr.drain()

    rsp = await rd.readexactly(2)
    if rsp[0] != 5 or rsp[1] == 0xFF:
        raise ConnectionError(f"SOCKS5 auth method negotiation failed: {rsp.hex()}")

    # 2. Username/password auth if server selected method 2
    if rsp[1] == 2:
        u = (px.user or "").encode()
        pw = (px.pwd or "").encode()
        if len(u) > 255 or len(pw) > 255:
            raise ValueError("SOCKS5 username/password too long")
        wr.write(bytes([1, len(u)]) + u + bytes([len(pw)]) + pw)
        await wr.drain()
        ar = await rd.readexactly(2)
        if ar[1] != 0:
            raise ConnectionError(f"SOCKS5 auth failed: {ar.hex()}")

    # 3. CONNECT request to destination
    host_b = dst_host.encode("idna")
    if len(host_b) > 255:
        raise ValueError("SOCKS5 destination host too long")
    req = bytes([5, 1, 0, 3, len(host_b)]) + host_b \
          + dst_port.to_bytes(2, "big")
    wr.write(req)
    await wr.drain()

    # 4. Read reply
    head = await rd.readexactly(4)
    if head[0] != 5 or head[1] != 0:
        raise ConnectionError(f"SOCKS5 connect failed: {head.hex()}")

    # 5. Skip bound address (variable length based on ATYP)
    atyp = head[3]
    if atyp == 1:       # IPv4
        await rd.readexactly(4 + 2)
    elif atyp == 3:     # Domain name
        ln = await rd.readexactly(1)
        await rd.readexactly(ln[0] + 2)
    elif atyp == 4:     # IPv6
        await rd.readexactly(16 + 2)
```

## HTTP CONNECT Handshake

```python
async def http_connect_handshake(self, rd: asyncio.StreamReader,
                                 wr: asyncio.StreamWriter,
                                 px: ProxyCfg,
                                 dst_host: str, dst_port: int) -> None:
    auth = ""
    if px.user is not None or px.pwd is not None:
        token = f"{px.user or ''}:{px.pwd or ''}".encode("utf-8")
        auth = f"Proxy-Authorization: Basic {base64.b64encode(token).decode('ascii')}\r\n"

    req = (
        f"CONNECT {dst_host}:{dst_port} HTTP/1.1\r\n"
        f"Host: {dst_host}:{dst_port}\r\n"
        f"{auth}"
        "Proxy-Connection: Keep-Alive\r\n\r\n"
    ).encode("ascii", errors="ignore")

    wr.write(req)
    await wr.drain()

    resp = await self._read_http_headers(rd)
    head = resp.split(b"\r\n", 1)[0].decode("iso-8859-1", errors="ignore")
    parts = head.split(" ", 2)
    status = int(parts[1])
    if status != 200:
        raise ConnectionError(
            f"HTTP proxy CONNECT failed with status {status}: {head}"
        )
```

## Connection Routing

The proxy decision happens in `boot()`, before any MTProto traffic:

```python
async def boot(self) -> None:
    if self.rd and self.wr and not self.wr.is_closing():
        return
    px = self.proxy_cfg()
    if px is not None:
        self.rd, self.wr = await self.open_via_proxy(px)
    else:
        self.rd, self.wr = await asyncio.open_connection(
            self.host, self.port
        )
    self.wr.write(b"\xee\xee\xee\xee")  # abridged transport tag
    await self.wr.drain()
    self.wrote_tag = True


async def open_via_proxy(self, px: ProxyCfg):
    rd, wr = await asyncio.open_connection(px.host, px.port)
    if px.scheme in {"socks5", "socks5h"}:
        await self.socks5_handshake(rd, wr, px, self.host, self.port)
    elif px.scheme == "http":
        await self.http_connect_handshake(rd, wr, px, self.host, self.port)
    return rd, wr
```

Note: `socks5h` is treated identically to `socks5` — the distinction (DNS resolution on proxy vs. client) is not enforced at this level since the destination is always a pre-resolved IP.
