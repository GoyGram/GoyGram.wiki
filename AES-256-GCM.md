# AES-256-GCM

AES-256-GCM (Galois/Counter Mode) is used by GoyGram for encrypting session vault files (`.vault`). It provides both confidentiality and authenticated encryption, protecting against tampering. The implementation lives in the Rust extension `goygram.ext` (`ext_rust/src/lib.rs`).

## Why GCM for Vault

Unlike AES-IGE (used for MTProto transport encryption), GCM provides:

- **Authenticated encryption**: ciphertext integrity is verified via the GCM authentication tag
- **No padding needed**: GCM is a stream cipher mode, no PKCS7 padding required
- **Associated data (AAD)**: extra context can be bound to the ciphertext (GoyGram uses empty AAD)

GCM is not suitable for MTProto messages because the protocol's key derivation depends on the message plaintext, creating a circular dependency with GCM's nonce.

## Rust Implementation

```rust
use aes_gcm::aead::Aead;
use aes_gcm::{Aes256Gcm, Nonce};

#[pyfunction]
fn aes_gcm_encrypt(py: Python<'_>, key: &[u8], nonce: &[u8],
                   plaintext: &[u8], aad: &[u8]) -> PyResult<Py<PyBytes>> {
    if key.len() != 32 {
        return Err(PyValueError::new_err("key must be 32 bytes"));
    }
    if nonce.len() != 12 {
        return Err(PyValueError::new_err("nonce must be 12 bytes"));
    }
    let cipher = Aes256Gcm::new_from_slice(key)
        .map_err(|_| PyValueError::new_err("bad key"))?;
    let n = Nonce::from_slice(nonce);
    let ct = cipher
        .encrypt(n, aes_gcm::aead::Payload { msg: plaintext, aad })
        .map_err(|_| PyValueError::new_err("encryption failed"))?;
    Ok(PyBytes::new(py, &ct).into())
}
```

Decryption uses the same structure with `cipher.decrypt()`. A wrong key or corrupted ciphertext raises `PyValueError("decryption failed (wrong key or corrupted data)")`.

## Python API

```python
from goygram import ext as rx

# Encrypt: returns ciphertext + 16-byte auth tag
ciphertext = rx.aes_gcm_encrypt(key, nonce, plaintext, aad=b"")

# Decrypt: returns plaintext if tag verification passes
plaintext = rx.aes_gcm_decrypt(key, nonce, ciphertext, aad=b"")
```

Constraints:
- `key` must be exactly 32 bytes (AES-256)
- `nonce` must be exactly 12 bytes (96 bits)
- `aad` is arbitrary additional authenticated data (empty `b""` in GoyGram's usage)

## Vault Encryption Flow

The vault file format is:

```
[salt: 16 bytes] [nonce: 12 bytes] [ciphertext + GCM tag: ...]
```

### Key Derivation

```python
def _derive_vault_key(session_name: str, salt: bytes | None = None) -> tuple[bytes, bytes]:
    # Allow explicit key via environment variable
    env_key = os.getenv("GOYGRAM_VAULT_KEY", "").strip()
    if env_key:
        key = base64.b64decode(env_key)
        if len(key) == 32:
            return key, salt or b"\x00" * 16

    if salt is None:
        salt = _secrets.token_bytes(16)

    # Derive key from machine-id + session name
    material = f"{_get_machine_id()}:{session_name}".encode()
    key = hashlib.pbkdf2_hmac("sha256", material, salt, 600_000, dklen=32)
    return key, salt
```

Key derivation parameters:
- **PBKDF2-HMAC-SHA256** with **600,000 iterations**
- **Salt**: 16 random bytes, stored as the first 16 bytes of the vault file
- **Material**: `{machine_id}:{session_name}` (e.g., `/etc/machine-id` content + session name)
- **Override**: `GOYGRAM_VAULT_KEY` env variable (base64-encoded 32-byte key) bypasses derivation entirely

### Encrypt

```python
def _encrypt_vault_data(data: bytes, session_name: str) -> bytes:
    key, salt = _derive_vault_key(session_name)
    nonce = _secrets.token_bytes(12)     # fresh random nonce per save
    ciphertext = _rx.aes_gcm_encrypt(key, nonce, data, b"")
    return salt + nonce + ciphertext     # 16 + 12 + (len(data) + 16)
```

### Decrypt

```python
def _decrypt_vault_data(raw: bytes, session_name: str) -> bytes:
    salt = raw[:16]
    nonce = raw[16:28]
    ciphertext = raw[28:]
    key, _ = _derive_vault_key(session_name, salt)
    return _rx.aes_gcm_decrypt(key, nonce, ciphertext, b"")
```

### Vault JSON Payload

Inside the encrypted vault:

```json
{
  "phone": "+1234567890",
  "user": {"id": 123456789, "first_name": "John", "username": "johndoe"},
  "auth_key": "a1b2c3...",
  "dc": 2,
  "api_id": 12345,
  "api_hash": "abcdef..."
}
```

## Fallback to Plain JSON

If the Rust extension is unavailable for vault read, GoyGram detects this and falls back:

```python
raw = path.read_bytes()
if raw[0] == 0x7B:  # '{' — plain JSON
    log.info("Vault %s is in plain JSON format, will re-encrypt on next save.", path.name)
    return json.loads(raw.decode())
```

On the next successful write, the vault is re-encrypted with GCM.

## See Also

- [.session → .vault](.session-→-vault) — session migration and vault format
- [AES-IGE](AES-IGE) — IGE mode used for MTProto message encryption
