# Quick Start: Bot API

[Install GoyGram](https://github.com/GoyGram/GoyGram/wiki/Installation), create a bot with [BotFather](https://t.me/BotFather), and set its token in the `TELEGRAM_BOT_TOKEN` environment variable. Save this as `bot.py`:

```python
import asyncio
import os

from goygram import GoyGram

app = GoyGram(bot_token=os.environ["TELEGRAM_BOT_TOKEN"])

@app.on_cmd("start")
async def start(msg):
    await msg.reply("Hello from GoyGram")

if __name__ == "__main__":
    asyncio.run(app.run())
```

Run `python bot.py`, open a private chat with the bot, and send `/start`. Running this sample starts **long polling**. If the bot already has a webhook, switching to polling clears its registration with `drop_pending_updates=False`. Run only one poller per token.

## Use a webhook instead

Replace the client setup with the following and keep the same handler and `run()` call:

```python
app = GoyGram(
    bot_token=os.environ["TELEGRAM_BOT_TOKEN"],
    webhook_url="https://bot.example.com/telegram/webhook",
    webhook_host="127.0.0.1",
    webhook_port=8080,
    webhook_path="/telegram/webhook",
    webhook_secret_token=os.environ["TELEGRAM_WEBHOOK_SECRET"],
)
```

Terminate TLS at your reverse proxy and forward the webhook path to `127.0.0.1:8080`. GoyGram registers the public URL and checks Telegram's secret header. It does not poll in webhook mode. In 0.8.41, stopping the process closes the local server but **keeps the remote registration by default**. Set `webhook_delete_on_close=True` only if shutdown should remove it.

Next: [Write handlers](https://github.com/GoyGram/GoyGram/wiki/Writing-Code) or [call Bot API methods](https://github.com/GoyGram/GoyGram/wiki/Bot-API-Calls).
