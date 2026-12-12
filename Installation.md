# Installation

GoyGram 0.8.41 requires **CPython 3.13 or newer**. Create a virtual environment for your bot and use its Python for both installation and startup.

```bash
python3.13 -m venv .venv
source .venv/bin/activate
python -m pip install goygram==0.8.41
python -c "from importlib.metadata import version; print(version('goygram'))"
```

On Windows, activate with `.\.venv\Scripts\Activate.ps1` in PowerShell, or use `.\.venv\Scripts\python.exe` directly. Use [the PyPI file list](https://pypi.org/project/goygram/0.8.41/#files) to check the available `cp313-abi3` wheels for your platform.

## Which install do I need?

- **Bot API:** the standard install above. Create a token with [BotFather](https://t.me/BotFather).
- **MTProto user account:** register a Telegram application at [my.telegram.org](https://my.telegram.org) for an API ID and hash. To add the optional richer login prompts and QR rendering, install `python -m pip install "goygram[login]==0.8.41"`.

## Termux

Use a Termux Python build that supports Android wheel tags:

```bash
pkg update
pkg install python-pip
python -m pip install goygram==0.8.41
```

The release publishes Android API 24 wheels for ARM64 and x86-64. Dependency availability still depends on your environment.

## Source installation

If no release wheel matches your platform, use a Rust toolchain and a C compiler:

```bash
git clone --branch v0.8.41 --depth 1 https://github.com/GoyGram/GoyGram.git
cd GoyGram
python -m pip install .
```

Keep bot tokens, API hashes, vault keys, and session files out of source control.

Next: [Build a Bot API bot](https://github.com/GoyGram/GoyGram/wiki/Quick-Start-Bot-API) or [Connect an MTProto account](https://github.com/GoyGram/GoyGram/wiki/Quick-Start-MTProto-Userbot).
