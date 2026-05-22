# AES-256-GCM

AES-256-GCM (Galois/Counter Mode) — аутентифицированное шифрование, используемое в GoyGram для шифрования vault-файлов сессий. Реализован в Rust-экстеншне.

## Параметры

- **Ключ**: 32 байта (AES-256)
- **Nonce**: 12 байт (стандартный для GCM, генерируется через `secrets.token_bytes`)
- **AAD** (Additional Authenticated Data): пустая строка `b""`

## Rust-реализация

```rust
#[pyfunction]
fn aes_gcm_encrypt(py: Python, key: &[u8], nonce: &[u8],
                    plaintext: &[u8], aad: &[u8]) -> PyResult<Py<PyBytes>> {
    if key.len() != 32 {
        return Err(PyValueError::new_err("key must be 32 bytes"));
    }
    if nonce.len() != 12 {
        return Err(PyValueError::new_err("nonce must be 12 bytes"));
    }
    let cipher = Aes256Gcm::new_from_slice(key)?;
    let n = Nonce::from_slice(nonce);
    let ct = cipher.encrypt(n, Payload { msg: plaintext, aad })?;
    Ok(PyBytes::new(py, &ct).into())
}
```

Дешифровка симметрична — `aes_gcm_decrypt` с теми же параметрами.

## Использование в vault

Vault — это зашифрованный JSON-файл с данными сессии (`.vault`).

### Формат vault-файла

```
[salt: 16 байт] [nonce: 12 байт] [ciphertext + tag: остальное]
```

### Процесс шифрования

```python
def _encrypt_vault_data(data: bytes, session_name: str) -> bytes:
    key, salt = _derive_vault_key(session_name)
    nonce = _secrets.token_bytes(12)
    ciphertext = _rx.aes_gcm_encrypt(key, nonce, data, b"")
    return salt + nonce + ciphertext
```

### Процесс дешифрования

```python
def _decrypt_vault_data(raw: bytes, session_name: str) -> bytes:
    salt = raw[:16]
    nonce = raw[16:28]
    ciphertext = raw[28:]
    key, _ = _derive_vault_key(session_name, salt)
    return _rx.aes_gcm_decrypt(key, nonce, ciphertext, b"")
```

### Ключ vault

Ключ выводится через PBKDF2-HMAC-SHA256 (600,000 итераций):

```python
def _derive_vault_key(session_name: str, salt=None) -> tuple[bytes, bytes]:
    # Приоритет: переменная окружения GOYGRAM_VAULT_KEY (base64)
    env_key = os.getenv("GOYGRAM_VAULT_KEY", "").strip()
    if env_key:
        key = base64.b64decode(env_key)
        if len(key) == 32:
            return key, salt or b"\x00" * 16

    if salt is None:
        salt = _secrets.token_bytes(16)
    material = f"{_get_machine_id()}:{session_name}".encode()
    key = hashlib.pbkdf2_hmac("sha256", material, salt, 600000, dklen=32)
    return key, salt
```

### Fallback

Если Rust-экстеншн недоступен (`_rx is None`), vault пишется в plain JSON — с последующим перешифрованием при следующем сохранении.

## См. также

- [.session → .vault Migration](.session-→-vault) — миграция из SQLite-сессий в зашифрованный vault
