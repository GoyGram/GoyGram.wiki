# Quick Start: MTProto Userbot

[Install GoyGram](https://github.com/GoyGram/GoyGram/wiki/Installation), register an application at [my.telegram.org](https://my.telegram.org), and set `TELEGRAM_API_ID` and `TELEGRAM_API_HASH` in your environment.

```python
import asyncio
import os

from goygram import GoyGram, filters

app = GoyGram(
    api_id=int(os.environ["TELEGRAM_API_ID"]),
    api_hash=os.environ["TELEGRAM_API_HASH"],
    session_name="my_first_userbot",
)

@app.on_msg(filt=filters.command("ping") & filters.me)
async def ping(msg):
    await msg.reply("Pong!")

if __name__ == "__main__":
    asyncio.run(app.run())
```

Save this as `userbot.py` and run `python userbot.py`. On the first run, authorize the account in the terminal. Telegram may ask for a login code and a two-step verification password. Then send `/ping` from that same account, for example in Saved Messages. The `filters.me` check prevents other users from triggering the reply.

Keep `my_first_userbot.vault` and any explicit vault key private. Later runs reuse the session. Initial construction may fetch the current TL schema if it is not already cached; see [configuration](https://github.com/GoyGram/GoyGram/wiki/Configuration-and-Transports) for cache-only mode.

## Use a bot token with MTProto

Supply `bot_token` **and** the API ID and hash when you need the same bot to be available over both APIs. With automatic intake, a bot session receives updates through MTProto, and its Bot API client is still available for outgoing calls. The default **outgoing** route is separate:

```python
app = GoyGram(
    bot_token=os.environ["TELEGRAM_BOT_TOKEN"],
    api_id=int(os.environ["TELEGRAM_API_ID"]),
    api_hash=os.environ["TELEGRAM_API_HASH"],
    session_name="my_bot",
    default_transport="mtproto",
)
```

For helpers such as `send_msg`, you can override the route with `via="api"` or `via="mtproto"`. Setting a route does not change the account's permissions or circumvent the limitations on bot accounts.

Next: [Sessions and authentication](https://github.com/GoyGram/GoyGram/wiki/Sessions-and-Authentication) or [MTProto method calls](https://github.com/GoyGram/GoyGram/wiki/MTProto-Calls).

## New in 2.0

- [Native MTProto networking](https://github.com/GoyGram/GoyGram/wiki/Native-Networking)
- [Secret chats](https://github.com/GoyGram/GoyGram/wiki/Secret-Chats)
- [Voice, video and live streams](https://github.com/GoyGram/GoyGram/wiki/Voice-Video-and-Live-Streams)
