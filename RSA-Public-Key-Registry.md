# RSA Public Key Registry

GoyGram hardcodes all 8 Telegram production RSA public keys used for the DH key exchange. These are the keys that sign the `p_q_inner_data` during auth key generation.

## Key Map

```python
TELEGRAM_RSA_KEYS: dict[int, int] = {
    # Fingerprint → 2048-bit RSA modulus
    847625836280919973:  int("2208194653103..."),
    1562291298945373506: int("2397875855310..."),
    -5859577972006586033: int("2271864697902..."),
    6491968696586960280: int("2403776680080..."),
    -4344800451088585951: int("2440344664914..."),
    -7306692244673891685: int("2508140781041..."),
    -5738946642031285640: int("2234733764462..."),
    8205599988028290019: int("2457345520795..."),
}
```

Each key is a 2048-bit RSA modulus (617 decimal digits). The public exponent is always 65537.

## Key Selection

During the DH exchange, the server returns a list of fingerprints in `resPQ`. GoyGram picks the first one that matches:

```python
fp = next((x for x in fps if x in TELEGRAM_RSA_KEYS), None)
if fp is None:
    raise RuntimeError(f"no known Telegram RSA key fingerprint in resPQ: {fps!r}")
```

If none match (e.g., Telegram rotated all keys), auth fails. This has never happened in production — Telegram's RSA keys are extremely long-lived.

## RSA Encryption

The selected key is used to encrypt `p_q_inner_data`:

```python
n_mod = TELEGRAM_RSA_KEYS[fp]
e = 65537
# SHA1(data) + data + random padding → 255 bytes
# pow(m, e, n) → 256 bytes ciphertext
enc = rsa_pad_encrypt(inner, n_mod, e)
```

## Rationale for Hardcoding

The keys are hardcoded rather than fetched because:
1. They change extremely rarely (Telegram has never rotated them in production)
2. Fetching them dynamically would require trusting a network source during the auth bootstrap
3. The DH exchange itself provides forward secrecy — the RSA keys only protect the initial handshake

## Updating Keys

If Telegram ever rotates keys:
1. Add new key entries to `TELEGRAM_RSA_KEYS`
2. The fingerprint format is a signed 64-bit integer (some are negative because they're interpreted as signed in the TL schema)
3. No other code changes needed — the lookup is automatic via fingerprint matching
