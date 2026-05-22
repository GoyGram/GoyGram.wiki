# MTProto Message Format

GoyGram implements Telegram's MTProto transport protocol directly, handling both the intermediate transport framing and the internal encrypted message structure.

## Transport Layer: IntermediateTransport

GoyGram uses MTProto's intermediate transport format:

```
[length: 4 bytes LE] [payload: length bytes]
```

```python
class IntermediateTransport:
    @staticmethod
    def pack(payload: bytes) -> bytes:
        return len(payload).to_bytes(4, 'little') + payload
```

On connection, the client sends the abridged transport tag `\xee\xee\xee\xee` (4 bytes), but the actual framing uses the intermediate format (4-byte LE length prefix).

### Frame Parsing

Incoming data is assembled in a buffer and split into frames:

```python
def cut(self) -> list[bytes]:
    out = []
    raw = bytes(self.buf)
    i = 0
    while i < len(raw):
        if i + 4 > len(raw):
            break
        ln = int.from_bytes(raw[i:i+4], 'little')
        i += 4
        if i + ln > len(raw):
            i -= 4  # incomplete frame, wait for more data
            break
        out.append(raw[i:i+ln])
        i += ln
    self.buf[:] = raw[i:]
    return out
```

## Encrypted Message Structure

After completing DH key exchange and establishing `auth_key`, all messages are encrypted with AES-256-IGE:

```
[auth_key_id: 8 bytes] [msg_key: 16 bytes] [encrypted_data: N bytes]
```

### auth_key_id

Lower 8 bytes of SHA1(auth_key):

```python
auth_key_id = int.from_bytes(sha1(self.auth_key).digest()[-8:], 'little')
```

This allows the server to identify which session key to use.

### msg_key

```python
msg_key_large = sha256(auth_key[88:120] + plaintext_with_padding).digest()
msg_key = msg_key_large[8:24]  # 16 bytes
```

Where `plaintext_with_padding` is the message body with 12–96 bytes of random padding added.

### encrypted_data

Encrypted with AES-256-IGE. Keys are derived via `kdf_msg()`:

```python
def kdf_msg(auth_key, msg_key, to_server):
    x = 0 if to_server else 8
    a = sha256(msg_key + auth_key[x:x+36]).digest()
    b = sha256(auth_key[40+x:76+x] + msg_key).digest()
    aes_key = a[:8] + b[8:24] + a[24:32]    # 32 bytes
    aes_iv  = b[:8] + a[8:24] + b[24:32]    # 32 bytes
    return aes_key, aes_iv
```

The `to_server` flag offsets the slices to produce different keys for outbound vs inbound traffic.

## Decrypted Payload Structure

```
[salt: 8 bytes] [session_id: 8 bytes] [msg_id: 8 bytes LE]
[seq_no: 4 bytes LE] [body_length: 4 bytes LE] [body: body_length bytes]
```

### Assembly in send()

```python
m = b''
m += self.server_salt                    # 8 bytes
m += self.session_id                     # 8 bytes (random, generated at connection)
m += msg_id.to_bytes(8, 'little', signed=True)  # monotonically increasing
m += seq_no.to_bytes(4, 'little', signed=True)  # starts at 1, increments by 2
m += len(body).to_bytes(4, 'little', signed=True) + body  # TL-encoded body

# Random padding: 12–96 bytes
pad = secrets.token_bytes((16 - (len(m) + 12) % 16) % 16 + 12)
```

### Parsing in _handle_encrypted_packet()

```python
r = Reader(dec)
_salt = r.take(8)       # verify server salt
_sid = r.take(8)        # session ID
_msg_id = r.i64()       # message ID
_seq = r.i32()          # sequence number
ln = r.i32()            # body length
msg = r.take(ln)        # TL-encoded body
```

## Body: TL Schema Encoding

The message body uses Telegram's binary TL (Type Language) format:

```python
# Constructor ID: 4 bytes LE
cid = int.from_bytes(body[:4], 'little')

# Fields serialized according to type:
# int     → 4 bytes LE signed
# long    → 8 bytes LE signed
# int128  → 16 bytes raw
# int256  → 32 bytes raw
# double  → 8 bytes LE float
# string  → TL-bytes (length prefix + data + 4-byte alignment)
# bytes   → TL-bytes
# Bool    → 4 bytes: 0x997275b5 (true) or 0xbc799737 (false)
# Vector<T> → 4 bytes (0x1cb5c415) + 4 bytes (count) + items
```

Example: `invokeWithLayer` constructor `0xda9b0d0d` wraps an RPC call with a layer version:

```python
body = self.codec.wrap_init(self._api_id, body)
# Produces: [invokeWithLayer#da9b0d0d] [layer:int] [query:bytes]
```

## Unencrypted Messages (Pre-DH)

Before `auth_key` is established, messages use a simpler format:

```
[auth_key_id=0: 8 bytes] [msg_id: 8 bytes] [body_length: 4 bytes] [body]
```

Used for:
- `req_pq_multi` — initial PQ factorization request
- `req_DH_params` — Diffie-Hellman parameter exchange
- `set_client_DH_params` — DH key confirmation

```python
async def invoke_unencrypted(self, body: bytes) -> bytes:
    await self.boot()
    pkt = self.pack(MTMessage.unencrypted(self.msg_ids.next(), body))
    self.wr.write(pkt)
    await self.wr.drain()
    resp = await self.read_packet()
    return resp
```

## RPC Result Handling

Server responses arrive as `rpc_result#f35c6d01` containers:

```python
if cid == 0xf35c6d01:  # rpc_result
    req_msg_id = rm.i64()
    result = inner[12:]
    entry = self.pending.pop(req_msg_id, None)
    fut = entry[0]
    if fut and not fut.done():
        parsed = self._parse_rpc_result(result)
        fut.set_result(parsed)
```

GZipped results (`gzip_packed#3072cfa1`) are transparently decompressed:

```python
if cid == 0x3072cfa1:  # gzip_packed
    packed = rm.tl_bytes()
    decompressed = gzip.decompress(packed)
    _consume(decompressed)
```

## See Also

- [AES-IGE](AES-IGE) — IGE encryption details
- [TL Schema Generator](TL-Schema-Generator) — TL schema code generation
