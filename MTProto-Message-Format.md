# MTProto Message Format

## Транспортный уровень: IntermediateTransport

GoyGram использует Intermediate-транспорт MTProto:

```
[length: 4 байта LE] [payload: length байт]
```

```python
@dataclass
class IntermediateTransport:
    def pack(self, payload: bytes) -> bytes:
        return len(payload).to_bytes(4, 'little') + payload
```

При подключении клиент отправляет маркер `\xee\xee\xee\xee` (abridged transport tag), но фактически используется intermediate-формат.

## Структура зашифрованного сообщения

После установки `auth_key` (через DH key exchange) все сообщения шифруются:

```
[auth_key_id: 8 байт] [msg_key: 16 байт] [encrypted_data: N байт]
```

### auth_key_id

Младшие 8 байт SHA1 от `auth_key`:

```python
auth_key_id = sha1(self.auth_key).digest()[-8:]
```

### msg_key

```python
msg_key_large = sha256(auth_key[88:120] + plaintext_with_padding).digest()
msg_key = msg_key_large[8:24]  # 16 байт
```

Где `plaintext_with_padding` — сообщение с 12-96 байтами случайного паддинга.

### encrypted_data

Шифруется AES-256-IGE. Ключи выводятся через `kdf_msg()`:

```python
def kdf_msg(auth_key, msg_key, to_server=True):
    x = 0 if to_server else 8
    a = sha256(msg_key + auth_key[x:x+36]).digest()
    b = sha256(auth_key[40+x:76+x] + msg_key).digest()
    aes_key = a[:8] + b[8:24] + a[24:32]    # 32 байта
    aes_iv  = b[:8] + a[8:24] + b[24:32]    # 32 байта
    return aes_key, aes_iv
```

## Структура расшифрованного payload

```
[salt: 8 байт] [session_id: 8 байт] [msg_id: 8 байт LE]
[seq_no: 4 байта LE] [body_length: 4 байта LE] [body: body_length байт]
```

### Сборка в send()

```python
m = b''
m += self.server_salt + self.session_id
m += msg_id.to_bytes(8, 'little', signed=True)
m += seq_no.to_bytes(4, 'little', signed=True)
m += len(body).to_bytes(4, 'little', signed=True) + body
pad = secrets.token_bytes((16 - (len(m) + 12) % 16) % 16 + 12)
```

### Разбор в _handle_encrypted_packet()

```python
r = Reader(dec)
_salt = r.take(8)
_sid = r.take(8)
_msg_id = r.i64()
_seq = r.i32()
ln = r.i32()
msg = r.take(ln)  # тело с TL-схемой
```

## Body: TL-схема

Тело сообщения кодируется в бинарном формате TL (Type Language):

- **Конструктор**: 4 байта LE — идентификатор типа (например, `0xda9b0d0d` для `invokeWithLayer`)
- **Поля**: сериализуются согласно типам (`int`=4 LE, `long`=8 LE, `string`/`bytes`=TL-bytes, `Vector`=0x1cb5c415 + count + items)

## Нешифрованные сообщения (до DH)

```
[auth_key_id=0: 8 байт] [msg_id: 8 байт] [body_length: 4 байта] [body: body_length байт]
```

Используются для `req_pq_multi`, `req_DH_params`, `set_client_DH_params`.
