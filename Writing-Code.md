# Writing GoyGram code

This is the shortest useful path from an empty folder to a working bot.

## 1. Create a bot

Create `bot.py`:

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

Run it with:

```bash
python bot.py
```

`bot_token` is the password of your bot. Keep it out of Git and logs.

## 2. Listen for messages

```python
from goygram import filters

@app.on_msg(filt=filters.text)
async def echo(msg):
    await msg.reply("I received: " + msg.text)
```

`on_msg` registers a function. The function receives a `MsgObj`. `msg.text` is the incoming text and `msg.reply()` sends a reply in the same chat.

## 3. Add a command

```python
@app.on_cmd("ping")
async def ping(msg):
    await msg.reply("pong")
```

The handler runs for `/ping`. Write the command name without `/`.

## 4. Combine filters

```python
@app.on_msg(filt=filters.text & ~filters.me)
async def text_from_other_people(msg):
    await msg.reply("I received a message from someone else")
```

- `&` means both conditions must match;
- `|` means either condition may match;
- `~` means not;
- `filters.me` matches messages from the current bot or account.

The `F` magic filter builds the same conditions from attribute paths:

```python
from goygram.filters import F

@app.on_msg(filt=(F.text == "hi") & ~F.is_me)
async def only_hi(msg):
    await msg.reply("hi back")
```

After a `command` filter matches, `msg.cmd` holds the command name and `msg.args` holds the rest of the text.

## 5. Use an MTProto account

```python
import asyncio
import os

from goygram import GoyGram

app = GoyGram(
    api_id=int(os.environ["TELEGRAM_API_ID"]),
    api_hash=os.environ["TELEGRAM_API_HASH"],
    session_name="main",
)

@app.on_cmd("ping")
async def ping(msg):
    await msg.reply("pong from MTProto")

asyncio.run(app.run())
```

On the first run, GoyGram asks for the phone number, Telegram login code, and the 2FA password when needed. The session is stored in a vault file. Do not put these values in source code.

## 6. Call Bot API methods

```python
await app.getChat(chat_id=123456789)
await app.send_message(chat_id=123456789, text="Hello")
await app.set_my_commands(commands=[])
```

Bot API names can be written in snake case. Bot API and MTProto are different interfaces, so their method names and arguments are not interchangeable.

## 7. Enable complete IDE autocomplete

GoyGram resolves methods dynamically and ships typing stubs for known arguments and return shapes. Use the published stubs in your normal project environment. If you intentionally need to regenerate against newer Telegram schemas, run:

```bash
python -m goygram.stubgen
```

For Bot API, start with `app.send_message(...)`. For the direct MTProto equivalent, use `app.mt_messages_send_message(...)` with TL fields including `random_id`, or use `app.send_msg(..., via="mtproto")` to fill the request for you. Known keyword mistakes can be caught by a type checker; `dev_validate=True` adds optional runtime checking for known Bot API methods.

## 8. Handle errors

```python
try:
    await msg.reply("Reply")
except Exception as error:
    import logging
    logging.getLogger("goygram.app").exception("Could not send reply: %s", error)
```

Do not print tokens, vault files, or authentication keys.

## 9. Add a new feature

1. Choose Bot API or MTProto.
2. Choose the event your feature needs.
3. Write one small handler.
4. Add a filter.
5. Test the normal case and the error case.
6. If the handler changes state, test restart and state cleanup.
7. Reuse the application client instead of opening a new network client per message.

More detail: [handlers and updates](https://github.com/GoyGram/GoyGram/wiki/Handlers-and-Updates), [filters](https://github.com/GoyGram/GoyGram/wiki/Filters), [events](https://github.com/GoyGram/GoyGram/wiki/Event-Objects), and [client reference](https://github.com/GoyGram/GoyGram/wiki/GoyGram-Client-Reference).
