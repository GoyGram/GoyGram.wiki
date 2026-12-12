# Keyboards, Formatting, and State

## Keyboards

Create builders from the application:

```python
keyboard = app.ikb().btn("Open", url="https://example.com").row().btn("Ping", callback_data="ping")
await app.send_message(chat_id=123, text="Choose:", reply_markup=keyboard.build())
```

- `app.ikb()` creates an inline keyboard builder.
- `app.rkb(**opts)` creates a reply keyboard builder.
- `app.frk(**opts)` creates a force-reply builder.
- `app.rgk(**opts)` creates a remove-keyboard builder.

`KbdBuilder` supports `btn()`, `row()`, `build()`, and `to_dict()`. Button fields are passed through to the selected Telegram keyboard type.

## Formatting

Use `app.html(text)` or `app.md(text)` when a call accepts `text` and `parse_mode`:

```python
await app.send_message(chat_id=123, **app.html("<b>Hello</b>"))
```

## State

The default FSM is an in-memory store indexed by `(chat_id, user_id)`:

```python
app.set_state(msg.chat_id, msg.from_id, "awaiting_name", {"step": 1}, ttl=300)
state = app.get_state(msg.chat_id, msg.from_id)
data = app.get_state_data(msg.chat_id, msg.from_id)
app.clear_state(msg.chat_id, msg.from_id)
```

A TTL expires the entry. For restart-safe storage, create the client inside the storage context and use the async FSM methods:

```python
import os
from goygram import GoyGram
from goygram.storage import SQLiteStorage

async def main():
    async with SQLiteStorage("state.sqlite3") as storage:
        app = GoyGram(bot_token=os.environ["TELEGRAM_BOT_TOKEN"], fsm_storage=storage)

        @app.on_cmd("start")
        async def start(msg):
            await app.fsm.aset(msg.chat_id, msg.from_id, "awaiting_name", ttl=300)
            await msg.reply("What should I call you?")

        await app.run()
```

Use `aget`, `aget_data`, `aupdate_data`, and `aclear` for async storage. For a persistent interactive window, the optional `goygram.ui` module (included in the same package) provides `Flow`, `Screen`, and simple widgets. Pass storage explicitly and call `Flow.bind()` to register its handlers.

For a runnable state filter, storage lifecycle and an interactive screen flow, see [Storage and interactive flows](https://github.com/GoyGram/GoyGram/wiki/Storage-and-Interactive-Flows).
