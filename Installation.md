# Installation

## Requirements

- **Python 3.11+** (the Rust extension targets the stable ABI from 3.11)
- **pip** 24.0+
- **Rust is NOT required** for installation — pre-built wheels are provided for Linux, Windows, and macOS

## Install via pip

```bash
pip install goygram
```

This pulls the latest version from PyPI with the pre-compiled Rust extension.

## Platform Support

| Platform | Architecture | Wheel |
|----------|-------------|-------|
| Linux | x86-64 | `cp311-abi3-linux_x86_64.whl` |
| Windows | x86-64 | `cp311-abi3-win_amd64.whl` |
| macOS | x86-64 | `cp311-abi3-macosx_10_12_x86_64.whl` |
| macOS | ARM64 (Apple Silicon) | `cp311-abi3-macosx_11_0_arm64.whl` |

## From Source (if you have Rust)

```bash
git clone https://github.com/sepiol026-wq/GoyGram
cd GoyGram
pip install maturin
maturin develop --release
```

## Dependencies

```
aiohttp>=3.9,<4.0    # HTTP client (Bot API)
pydantic>=2.7,<3.0   # Config models
rich>=13.0.0         # Terminal UI (login flow + help)
qrcode>=7.0          # QR code generation (login)
```

## Verify Installation

```bash
python -c "from goygram import GoyGram; print('OK')"
python -c "from goygram import ext; print(dir(ext))"
# ['aes_gcm_decrypt', 'aes_gcm_encrypt', 'aes_ige_dec',
#  'aes_ige_dec_raw', 'aes_ige_enc', 'aes_ige_enc_raw',
#  'cut', 'pack']
```

## Troubleshooting

### "Rust extension not available"

If `from goygram import ext` fails:
- You're on an unsupported platform (ARM Linux, 32-bit, etc.)
- Install from source with Rust: `pip install maturin && maturin develop --release`
- For ARM Linux, you need to compile the Rust crate yourself

### "No module named 'goygram.ext'"

The wheel might not have been built correctly. Try:
```bash
pip uninstall goygram goygram_ext -y
pip install goygram --no-cache-dir
```

### Python Version

Minimum Python 3.11. The `abi3-py311` feature means the compiled extension links against Python 3.11's stable ABI.
