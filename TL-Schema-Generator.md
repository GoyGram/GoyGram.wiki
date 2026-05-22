# TL Schema Generator

Утилита `tools/gen_mtproto.py` генерирует `goygram/tl/schema.py` — Python-классы для всех TL-конструкторов, используемых в MTProto.

## Принцип работы

1. Парсит TL-схему (либо из файла `--in`, либо встроенный `FALLBACK`)
2. Разбирает строки вида `name#crc fields... = ResultType;`
3. Генерирует классы-наследники `TlObj` с `__slots__`, `to_dict()`, `to_bytes()`

## Формат TL-строки

```
resPQ#05162463 nonce:int128 server_nonce:int128 pq:bytes
    server_public_key_fingerprints:Vector<long> = ResPQ;
```

- `resPQ` — имя конструктора
- `#05162463` — CRC32-идентификатор
- Поля в формате `name:type`
- `= ResPQ` — возвращаемый тип

## Структура сгенерированного класса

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

## enc_val() — сериализация полей

Универсальная функция сериализации TL-типов:

```python
def enc_val(tp: str, v: Any) -> bytes:
    if tp == "int":    return struct.pack("<i", int(v))
    if tp == "long":   return struct.pack("<q", int(v))
    if tp == "int128": return bytes(v)          # ровно 16 байт
    if tp == "int256": return bytes(v)          # ровно 32 байта
    if tp == "string": return enc_str(str(v))
    if tp == "bytes":  return enc_bytes(bytes(v))
    if tp == "Bool":   return struct.pack("<I", 0x997275b5 if v else 0xbc799737)
    if tp.startswith("Vector<"): return enc_vec(tp[7:-1], list(v))
    ...
```

## enc_bytes() — префиксное кодирование

```python
def enc_bytes(v: bytes) -> bytes:
    n = len(v)
    if n < 254:
        head = bytes([n])                     # 1 байт
    else:
        head = bytes([254]) + n.to_bytes(3, "little")  # 4 байта
    raw = head + v
    return raw + (b"\x00" * pad4(len(raw)))   # выравнивание до 4
```

## REG — словарь конструкторов

```python
REG = {
    0x05162463: ResPQ,
    0x83c95aec: P_Q_inner_data,
    ...
}
```

## FALLBACK-схема

Если TL-схема не передана через `--in`, используется встроенная минимальная схема:

```python
FALLBACK = """
resPQ#05162463 nonce:int128 server_nonce:int128 pq:bytes
    server_public_key_fingerprints:Vector<long> = ResPQ;
p_q_inner_data#83c95aec pq:bytes p:bytes q:bytes nonce:int128
    server_nonce:int128 new_nonce:int256 = P_Q_inner_data;
...
"""
```

Этого достаточно для key exchange и базовой авторизации.

## Разделение types/functions

Парсер поддерживает разделители `---functions---` и `---types---`. Для каждого элемента сохраняется `kind` (`"ctor"` или `"func"`), что позволяет различать конструкторы типов и RPC-методы.
