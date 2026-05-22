# AES-IGE Encryption

AES-256-IGE (Infinite Garble Extension) is the block cipher mode used by Telegram's MTProto protocol for message encryption. GoyGram implements it in Rust via the `goygram.ext` native extension (`ext_rust/src/lib.rs`) and exposes it to Python through PyO3 bindings.

## Algorithm

For each 16-byte block, IGE applies a chaining scheme with two independent feedback streams:

```
C_i = E_k(P_i ⊕ X_i) ⊕ Y_i
```

Where:
- `E_k` — AES-256 encryption under key `k`
- `P_i` — i-th plaintext block
- `C_i` — i-th ciphertext block
- `X_0, Y_0` — the two halves of the IV (first 16 bytes and second 16 bytes)
- `X_i = C_{i-1}`, `Y_i = P_{i-1}` for i > 0

Unlike CBC (which uses `X_i = C_{i-1}, Y_i = C_{i-1}`), IGE feeds plaintext into `Y` and ciphertext into `X`, providing stronger diffusion. Modes like CTR or GCM are not suitable for MTProto because the protocol requires a deterministic relationship between the message body and the key derivation.

## Rust Implementation

```rust
fn enc_raw(key: &[u8], iv: &[u8], data: &[u8]) -> PyResult<Vec<u8>> {
    chk(key, iv, data)?;  // validates: key=32, iv=32, data % 16 == 0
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

Decryption reverses the process:

```rust
fn dec_raw(key: &[u8], iv: &[u8], data: &[u8]) -> PyResult<Vec<u8>> {
    chk(key, iv, data)?;
    let aes = Aes256::new_from_slice(key)?;
    let mut x = iv[..16].to_vec();
    let mut y = iv[16..].to_vec();
    let mut out = Vec::with_capacity(data.len());
    for blk in data.chunks_exact(16) {
        // P_i = D_k(C_i ⊕ Y_{i-1}) ⊕ X_{i-1}
        let mut tmp = [0u8; 16];
        for i in 0..16 { tmp[i] = blk[i] ^ y[i]; }
        let mut ga = GenericArray::clone_from_slice(&tmp);
        aes.decrypt_block(&mut ga);
        let mut p = [0u8; 16];
        for i in 0..16 { p[i] = ga[i] ^ x[i]; }
        x.copy_from_slice(blk);
        y.copy_from_slice(&p);
        out.extend_from_slice(&p);
    }
    Ok(out)
}
```

## PKCS7 Padding

Before encryption, data is padded to a multiple of 16 bytes:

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

After decryption, padding is validated and stripped:

```rust
fn unpad(src: &[u8]) -> PyResult<Vec<u8>> {
    let p = *src.last().unwrap() as usize;
    if p == 0 || p > 16 || src.len() < p {
        return Err(PyValueError::new_err("bad pad"));
    }
    if src[src.len() - p..].iter().any(|b| *b as usize != p) {
        return Err(PyValueError::new_err("bad pad"));
    }
    Ok(src[..src.len() - p].to_vec())
}
```

## Python API

Four functions are exported from the Rust extension:

```python
from goygram import ext as rx

# With PKCS7 padding:
rx.aes_ige_enc(data, key, iv)     # pad → encrypt
rx.aes_ige_dec(data, key, iv)     # decrypt → unpad

# Raw (no padding, data must be a multiple of 16 bytes):
rx.aes_ige_enc_raw(data, key, iv)
rx.aes_ige_dec_raw(data, key, iv)
```

Constraints:
- `key` must be exactly 32 bytes
- `iv` must be exactly 32 bytes
- `data` for raw functions must be a multiple of 16 bytes

## Usage in MTProto

IGE is used at two critical points in the MTProto protocol:

1. **DH key exchange**: The `server_DH_inner_data` payload is decrypted using a temporary key derived from `kdf(new_nonce, server_nonce)`. The Rust extension is called directly:
```python
dec = bytes(rx.aes_ige_dec_raw(encrypted_answer, tmp_key, tmp_iv))
answer = dec[20:]  # skip SHA1 hash prefix
```

2. **Message encryption/decryption**: After `auth_key` is established, all messages are encrypted with keys derived via `kdf_msg(auth_key, msg_key, to_server)`:
```python
aes_key, aes_iv = kdf_msg(self.auth_key, msg_key, True)
enc = bytes(rx.aes_ige_enc_raw(m + pad, aes_key, aes_iv))
```

3. **Incoming message decryption**:
```python
aes_key, aes_iv = kdf_msg(self.auth_key, msg_key, False)
dec = bytes(rx.aes_ige_dec_raw(enc, aes_key, aes_iv))
```

## See Also

- [MTProto Message Format](MTProto-Message-Format) — encrypted message structure
- [AES-256-GCM](AES-256-GCM) — GCM mode used for vault encryption
