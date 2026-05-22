# TL Schema Generator

`tools/gen_mtproto.py` generates `goygram/tl/schema.py` — typed Python classes for every TL constructor used by the MTProto client. It parses TL schema definitions and outputs serializable class hierarchies.

## How It Works

1. **Parses a TL schema** — either from a file (`--in`) or a built-in `FALLBACK`
2. **Splits each line** of the form `name#crc fields... = ResultType;`
3. **Generates classes** inheriting from `TlObj` with `__slots__`, `to_dict()`, and `to_bytes()`

## TL Line Format

```
resPQ#05162463 nonce:int128 server_nonce:int128 pq:bytes
    server_public_key_fingerprints:Vector<long> = ResPQ;
```

Breakdown:
- `resPQ` — constructor name
- `#05162463` — CRC32 constructor ID in hex
- Fields: `nonce:int128`, `server_nonce:int128`, etc.
- `= ResPQ` — return type

The parser splits types and functions via separator lines:

```
---types---
resPQ#05162463 ... = ResPQ;

---functions---
ping#7abe77ec ping_id:long = Pong;
```

```python
def split_tl(raw: str) -> list[dict[str, Any]]:
    kind = "ctor"
    for ln in raw.splitlines():
        line = ln.strip()
        if line.startswith("---functions---"):
            kind = "func"
            continue
        if line.startswith("---types---"):
            kind = "ctor"
            continue

        m = re.match(
            r"([A-Za-z0-9_.]+)#([0-9a-fA-F]+)\s*(.*?)\s*=\s*([A-Za-z0-9_.<>]+)$",
            line
        )
        if not m:
            continue
        name, cid, rest, res = m.groups()
        fields = []
        if rest:
            for item in rest.split():
                if ":" not in item:
                    continue
                k, v = item.split(":", 1)
                fields.append({"name": k, "type": v})
        out.append({
            "kind": kind,
            "name": name,
            "id": int(cid, 16),
            "res": res,
            "fields": fields,
        })
    return out
```

## Generated Class Structure

Each TL constructor becomes a class:

```python
class ResPQ(TlObj):
    __slots__ = ('nonce', 'server_nonce', 'pq', 'server_public_key_fingerprints')
    cid = 0x05162463
    res = 'ResPQ'

    def __init__(self, nonce: Any, server_nonce: Any,
                 pq: Any, server_public_key_fingerprints: Any) -> None:
        self.nonce = nonce
        self.server_nonce = server_nonce
        self.pq = pq
        self.server_public_key_fingerprints = server_public_key_fingerprints

    def to_bytes(self) -> bytes:
        raw = struct.pack("<I", self.cid)
        raw += enc_val('int128', self.nonce)
        raw += enc_val('int128', self.server_nonce)
        raw += enc_val('bytes', self.pq)
        raw += enc_val('Vector<long>', self.server_public_key_fingerprints)
        return raw
```

## enc_val() — Type Serialization

A universal dispatcher that serializes TL types to bytes:

```python
def enc_val(tp: str, v: Any) -> bytes:
    if tp == "int":
        return struct.pack("<i", int(v))
    if tp == "long":
        return struct.pack("<q", int(v))
    if tp == "int128":
        raw = bytes(v)
        if len(raw) != 16:
            raise ValueError("int128 must be 16 bytes")
        return raw
    if tp == "int256":
        raw = bytes(v)
        if len(raw) != 32:
            raise ValueError("int256 must be 32 bytes")
        return raw
    if tp == "double":
        return struct.pack("<d", float(v))
    if tp == "string":
        return enc_str(str(v))
    if tp == "bytes":
        return enc_bytes(bytes(v))
    if tp == "Bool":
        return struct.pack("<I", 0x997275b5 if v else 0xbc799737)
    if tp.startswith("Vector<") and tp.endswith(">"):
        return enc_vec(tp[7:-1], list(v))
    if hasattr(v, "to_bytes"):
        return v.to_bytes()
    raise TypeError(tp)
```

## TL-Bytes Encoding

Strings and bytes use Telegram's length-prefixed format with 4-byte alignment:

```python
def enc_bytes(v: bytes) -> bytes:
    n = len(v)
    if n < 254:
        head = bytes([n])                          # 1-byte length
    else:
        head = bytes([254]) + n.to_bytes(3, "little")  # 1 + 3 bytes
    raw = head + v
    return raw + (b"\x00" * pad4(len(raw)))        # align to 4 bytes

def pad4(n: int) -> int:
    return (4 - (n % 4)) % 4
```

If length < 254: 1 byte. If length >= 254: marker byte `0xFE` + 3 bytes LE.

## Constructor Registry

All generated classes are registered in a lookup dictionary:

```python
REG = {
    0x05162463: ResPQ,
    0x83c95aec: P_Q_inner_data,
    0x7abe77ec: Ping,
    0x62d6b459: MsgsAck,
    0xda9b0d0d: InvokeWithLayer,
    ...
}
```

## Built-in FALLBACK Schema

When no schema file is provided, a minimal inline schema is used:

```python
FALLBACK = """
resPQ#05162463 nonce:int128 server_nonce:int128 pq:bytes
    server_public_key_fingerprints:Vector<long> = ResPQ;
p_q_inner_data#83c95aec pq:bytes p:bytes q:bytes nonce:int128
    server_nonce:int128 new_nonce:int256 = P_Q_inner_data;
ping#7abe77ec ping_id:long = Pong;
msgs_ack#62d6b459 msg_ids:Vector<long> = MsgsAck;
invokeWithLayer#da9b0d0d layer:int query:bytes = X;
---functions---
ping#7abe77ec ping_id:long = Pong;
"""
```

This covers DH key exchange (ResPQ, P_Q_inner_data), acknowledgements, and basic RPC invocation — enough for authentication and bootstrap.

## Running

```bash
# Use built-in fallback schema → goygram/tl/schema.py
python tools/gen_mtproto.py

# From a custom TL schema file
python tools/gen_mtproto.py --in my_schema.tl

# Custom output directory
python tools/gen_mtproto.py --out custom/path/
```

## See Also

- [Bot API Code Generator](Bot-API-Code-Generator) — similar code generation for Bot API
- [MTProto Message Format](MTProto-Message-Format) — how TL schemas are used in message bodies
