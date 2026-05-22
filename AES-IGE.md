# AES-IGE Encryption

AES-256-IGE (Infinite Garble Extension) — режим блочного шифрования, используемый в MTProto для шифрования сообщений. Реализован в Rust-экстеншне `goygram.ext` (`ext_rust/src/lib.rs`).

## Математика

Для каждого блока (16 байт):

```
C_i = E_k(P_i ⊕ X_i) ⊕ Y_i
```

Где:
- `E_k` — AES-256 шифрование с ключом `k`
- `P_i` — i-й блок plaintext
- `C_i` — i-й блок ciphertext
- `X_0, Y_0` — половины IV (первые 16 байт и вторые 16 байт)
- `X_i = C_{i-1}`, `Y_i = P_{i-1}` для i > 0

## Rust-реализация

```rust
fn enc_raw(key: &[u8], iv: &[u8], data: &[u8]) -> PyResult<Vec<u8>> {
    chk(key, iv, data)?;  // проверка: key=32, iv=32, data % 16 == 0
    let aes = Aes256::new_from_slice(key)?;
    let mut x = iv[..16].to_vec();
    let mut y = iv[16..].to_vec();
    let mut out = Vec::with_capacity(data.len());
    for blk in data.chunks_exact(16) {
        let mut tmp = [0u8; 16];
        for i in 0..16 { tmp[i] = blk[i] ^ x[i]; }
        let mut ga = GenericArray::clone_from_slice(&tmp);
        aes.encrypt_block(&mut ga);
        let mut c = [0u8; 16];
        for i in 0..16 { c[i] = ga[i] ^ y[i]; }
        x.copy_from_slice(&c);   // x = C_{i-1}
        y.copy_from_slice(blk);  // y = P_{i-1}
        out.extend_from_slice(&c);
    }
    Ok(out)
}
```

## PKCS7 Padding

Перед шифрованием данные дополняются до кратности 16 байтам:

```rust
fn pad(src: &[u8]) -> Vec<u8> {
    let n = 16 - (src.len() % 16);
    let p = if n == 0 { 16 } else { n };
    let mut out = Vec::with_capacity(src.len() + p);
    out.extend_from_slice(src);
    out.resize(src.len() + p, p as u8);
    out
}
```

После расшифровки padding проверяется и удаляется:

```rust
fn unpad(src: &[u8]) -> PyResult<Vec<u8>> {
    let p = *src.last().unwrap() as usize;
    if p == 0 || p > 16 || src.len() < p {
        return Err(PyValueError::new_err("bad pad"));
    }
    // проверка всех байтов паддинга
    Ok(src[..src.len() - p].to_vec())
}
```

## Python API

Доступно 4 функции:

```python
from goygram import ext as rx

# С PKCS7-паддингом:
rx.aes_ige_enc(data, key, iv)     # pad → encrypt
rx.aes_ige_dec(data, key, iv)     # decrypt → unpad

# Raw (без паддинга, data должен быть кратен 16):
rx.aes_ige_enc_raw(data, key, iv)
rx.aes_ige_dec_raw(data, key, iv)
```

## Использование в MTProto

1. **DH key exchange**: расшифровка `server_DH_inner_data` временным ключом (`tmp_key`, `tmp_iv`), полученным через `kdf(new_nonce, server_nonce)`.

2. **Шифрование сообщений**: после установки `auth_key`, каждое сообщение шифруется через `kdf_msg(auth_key, msg_key, to_server=True)` → `aes_ige_enc_raw`.

3. **Расшифровка ответов**: через `kdf_msg(auth_key, msg_key, to_server=False)` → `aes_ige_dec_raw`.

## См. также

- [MTProto Message Format](MTProto-Message-Format) — структура зашифрованного сообщения
- [MTProto Raw Calls](MTProto-Raw-Calls) — `send()` и `_handle_encrypted_packet()`
