# Proxies and Farming

Running a bot on your local PC is easy, but what if Telegram is blocked in your country by DPI (Deep Packet Inspection), or you need to run 50 accounts at the same time? 

GoyGram has built-in, production-ready solutions for both.

## 1. Bypassing Blocks with Proxies (SOCKS5 / HTTP)

If your ISP blocks Telegram's MTProto connections (e.g., `Connection reset by peer` errors), you need a proxy. GoyGram natively supports connecting through local or remote proxies (like Xray, v2ray, NekoBox, or Tor).

You don't need to write complex proxy logic in your code. GoyGram automatically reads the standard `ALL_PROXY` environment variable.

**Method A: Via Terminal (Recommended)**
Before running your script, just export the proxy variable in your terminal:
```bash
# Example for Xray / v2rayNG default local SOCKS5 port
export ALL_PROXY="socks5://127.0.0.1:10808"

python main.py
```

**Method B: Inside your Python code**
If you prefer to set it inside your script, do it *before* importing GoyGram:
```python
import os
import asyncio

# Set the proxy dynamically
os.environ["ALL_PROXY"] = "socks5://127.0.0.1:10808"

from goygram import GoyGram
app = GoyGram(api_id=12345, api_hash="HASH")

asyncio.run(app.run())
```
*Note: GoyGram uses the highly secure `IntermediateTransport` protocol for MTProto, which makes it much harder for DPI systems to detect your traffic!*

## 2. Farming (Managing Multiple Sessions)

If you run multiple Userbots, you cannot save all their sessions into a single file. They will overwrite each other. 

GoyGram solves this with the `session_name` parameter. Every named session gets its own isolated, encrypted `.vault` file.

```python
import asyncio
from goygram import GoyGram

# Initialize three different accounts
acc_1 = GoyGram(api_id=111, api_hash="hash1", session_name="worker_1")
acc_2 = GoyGram(api_id=222, api_hash="hash2", session_name="worker_2")
acc_3 = GoyGram(api_id=333, api_hash="hash3", session_name="worker_3")

async def main():
    # Run all 3 accounts simultaneously in the same folder!
    await asyncio.gather(
        acc_1.core.run(),
        acc_2.core.run(),
        acc_3.core.run()
    )

asyncio.run(main())
```

### 💡 Auto-Migration from Pyrogram / Telethon
Already have a bunch of old `.session` files from Pyrogram or Telethon? You don't need to log in and enter SMS codes again!

1. Place your old `my_bot.session` file in the same folder as your script.
2. Initialize GoyGram with the same name: `GoyGram(..., session_name="my_bot")`.
3. Start the script.

GoyGram has a built-in SQLite parser. It will automatically extract your keys, migrate them into the highly secure `my_bot.vault` format, and securely delete the old SQLite database!
