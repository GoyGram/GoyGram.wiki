# Native MTProto networking

In 2.0, Rust handles MTProto socket I/O, framing, authorization-key exchange, encrypted packet handling and route attempts. Python still owns application APIs, handlers and update dispatch. Bot API uses HTTP through aiohttp; it does not use this engine. Install a wheel that contains the Rust extension, or build it from source; there is no Python-only MTProto engine.

## Client configuration

```python
from os import environ
from goygram import GoyGram

app = GoyGram(
    api_id=int(environ["TG_API_ID"]),
    api_hash=environ["TG_API_HASH"],
    session_name="worker",
    proxy=environ.get("TG_MTPROTO_PROXY"),
)
```

Pass the route as `proxy=` to `GoyGram`; `TG_MTPROTO_PROXY` above is your application's variable, not a built-in setting. Without an explicit proxy, the MTProto configuration checks `ALL_PROXY`, `HTTPS_PROXY` and `HTTP_PROXY` (including their lowercase variants). Review inherited settings on your host. An explicitly configured HTTP CONNECT or SOCKS5 proxy URL needs a port; credentials, if used, belong in the URL's user-info component. Do not copy real credentials into source or logs.

| Route | Address format |
| --- | --- |
| Direct | Leave `proxy` unset and omit inherited proxy variables. The client can bootstrap DC selection; use both `mt_host` and `mt_port` to specify an endpoint. |
| SOCKS5 | `socks5://host:port` or `socks5h://host:port` |
| HTTP CONNECT | `http://host:port`; this is not a Bot API setting. |
| MTProxy | `tg://proxy?server=host&port=443&secret=...`, a Telegram proxy link, or `mtproxy://host:443?secret=...`. Standard and `dd` secrets are supported; fake-TLS (`ee`) is not. |
| WebSocket | Explicit `ws://` or `wss://` URL to an endpoint that carries compatible MTProto frames, not an arbitrary WebSocket server. |

Route selection and reconnection are automatic where applicable; they do not make an unavailable proxy, revoked session or unauthorized RPC work. Keep per-operation timeouts and handle errors. If an operation with side effects timed out, verify its outcome before retrying it yourself. `offline_schema=True` avoids a schema refresh; it does not make Telegram or application API calls offline. Bot API proxy/environment behavior remains independently controlled by `bot_trust_env`.

## File transfers and throughput

Start with `send_doc` and `download_media` for ordinary files. For MTProto transfers where you control the upload or download descriptor, `charged_upload(source, file_name=None, part_size=524288, progress=None, connections=None)` returns an uploaded file reference. `charged_download(location, destination, size=0, part_size=524288, progress=None, media_source=None, connections=None)` returns the number of bytes written. Supply the actual byte size for parallel download; an unknown size falls back to the regular path. `location` is the MTProto input-file location, not a Bot API file ID. `media_source` is useful when the client needs to refresh an expired reference. Set `connections` only if you have measured a benefit; extra connections can cost more on small transfers.

The [[benchmarks|Benchmarks]] separate fresh authorization, sustained RPC, framed TCP, file throughput and media/secret-chat workloads. Loopback with simulated delay shows the measured workload, not your Internet speed or Telegram's production latency.
