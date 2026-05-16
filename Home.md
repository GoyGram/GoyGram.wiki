# Welcome to GoyGram! 🚀

<p align="center">
  <img src="https://raw.githubusercontent.com/sepiol026-wq/GoyGram/refs/heads/main/GoyGram.png" alt="GoyGram Logo" width="650">
</p>

GoyGram is a next-generation, unified Telegram framework written in **Python**, powered by a blazing-fast cryptography core written in **Rust**. 

Whether you want to write a simple Telegram Bot, create a powerful Userbot, or run a massive farm of accounts, GoyGram makes it ridiculously easy. 

### ✨ Why choose GoyGram?
* **Two-in-One:** Supports both the standard Telegram Bot API (via tokens) and low-level MTProto (via API ID/Hash for userbots).
* **Stupidly Fast:** All heavy cryptography (AES-IGE, Diffie-Hellman) is handled by our custom Rust extension (`goygram_ext`).
* **Dynamic Routing:** Bypass DPI and censorship automatically with built-in SOCKS5/HTTP proxy support and dynamic DC routing.
* **Farm-Ready:** Native multi-session management. Run hundreds of accounts in the same folder using `.vault` files without session collisions.
* **Smart Handlers:** Clean, decorator-based event dispatching (`@app.on_msg()`, `@app.on_cmd()`).

---

## ⚡ Quickstart: Your First Bot

GoyGram hides all the complex network and cryptographic logic under the hood. Let's write some code!

### 1. Installation

Install GoyGram via pip (requires Python 3.11+):

```bash
pip install goygram
```

### 2. Classic Telegram Bot (Bot API)

If you have a bot token from [@BotFather](https://t.me/BotFather), you can start a bot in 5 lines of code:

```python
import asyncio
from goygram import GoyGram, filters

# Initialize the app with your token
app = GoyGram(bot_token="YOUR_BOT_TOKEN_HERE")

# Listen for text messages
@app.on_msg(filt=filters.text)
async def echo(msg):
    # Reply directly using the message object
    await msg.reply("Hello from GoyGram! 🤖")

# Run the framework
asyncio.run(app.run())
```

### 3. Userbot (MTProto)

A Userbot controls a real human Telegram account. You need an `API ID` and `API Hash` (get them from [my.telegram.org](https://my.telegram.org)). 

GoyGram automatically handles the scary stuff (authorization, SMS codes, 2FA passwords, session saving) right in your terminal!

```python
import asyncio
from goygram import GoyGram

# Initialize with your API credentials
app = GoyGram(api_id=123456, api_hash="your_api_hash_here")

# Listen for a specific command
@app.on_cmd("ping")
async def ping(msg):
    await msg.reply("Pong! My MTProto userbot is alive!")

asyncio.run(app.run())
```

### 4. Farming (Multi-Session)

Want to run multiple accounts from the same script? Just use the `session_name` parameter. GoyGram will securely isolate and save each session into its own `.vault` file.

```python
import asyncio
from goygram import GoyGram

# Create two isolated instances
worker_1 = GoyGram(api_id=123456, api_hash="hash", session_name="acc_1")
worker_2 = GoyGram(api_id=123456, api_hash="hash", session_name="acc_2")

async def main():
    # Run them simultaneously
    await asyncio.gather(
        worker_1.core.run(),
        worker_2.core.run()
    )

asyncio.run(main())
```
*(Note: If GoyGram detects old `.session` files from Pyrogram or Telethon, it will automatically migrate them to `.vault` format!)*
