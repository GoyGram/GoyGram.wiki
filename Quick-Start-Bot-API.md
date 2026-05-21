# Quick Start: Bot API

Get a Telegram bot running in 30 seconds with GoyGram.

## 1. Install

```bash
pip install goygram
```

Requires Python 3.11+.

## 2. Get a Bot Token

Talk to [@BotFather](https://t.me/BotFather) on Telegram to create a bot and get a token.

## 3. Write Your Bot

```python
import asyncio
from goygram import GoyGram, filters

app = GoyGram(bot_token="123456:ABC_TOKEN")

@app.on_msg(filt=filters.text)
async def echo(msg):
    await msg.reply(f"You said: {msg.text}")

asyncio.run(app.run())
```

## 4. Run It

```bash
python bot.py
```

Your bot is now running. Send it a message and it echoes back.

## Going Further

### Commands

```python
@app.on_cmd("/start")
async def start(msg):
    await msg.reply("Welcome to GoyGram!")
```

### Inline Keyboards

```python
from goygram import InlineKbd

@app.on_cmd("/menu")
async def menu(msg):
    kbd = InlineKbd()
    kbd.add_btn("Option A", data="opt_a")
    kbd.add_btn("Option B", data="opt_b")
    await msg.reply("Choose:", kbd=kbd)

@app.on_cb()
async def on_callback(cb):
    await cb.answer(f"You picked {cb.data}")
    await cb.edit(f"Selected: {cb.data}")
```

### Send Photos/Documents

```python
@app.on_cmd("/photo")
async def send_photo(msg):
    await app.send_photo(msg.chat_id, "https://example.com/photo.jpg",
                         caption="Check this out")

@app.on_cmd("/file")
async def send_file(msg):
    with open("report.pdf", "rb") as f:
        await app.send_doc(msg.chat_id, ("report.pdf", f.read()))
```

### Dynamic API Calls

Any Bot API method works, even undocumented ones:

```python
await app.sendAnimation(chat_id=..., animation=..., caption=...)
await app.getUserProfilePhotos(user_id=...)
await app.setMyCommands(commands=[...])
```

### Formatting

```python
await msg.reply(**app.html("<b>Bold</b> and <i>italic</i>"))
await msg.reply(**app.md("**Bold** and *italic*"))
```

### Webhooks (Instead of Polling)

```python
await app.set_webhook("https://myserver.com/webhook")
# GoyGram still polls by default. For a pure webhook setup,
# call set_webhook and handle webhook events on your HTTP server.
```

## Logging

```bash
GOYGRAM_LOG=DEBUG python bot.py  # verbose
GOYGRAM_LOG=WARNING python bot.py  # quiet
```

Levels: `DEBUG`, `INFO`, `WARNING`, `ERROR`.
