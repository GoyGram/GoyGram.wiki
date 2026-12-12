# Storage and interactive flows

Use the in-memory FSM for short-lived state you can afford to lose on restart. Use persistent storage if users should resume a conversation after a restart. This is separate from a Telegram login vault: the vault authorizes an account; FSM storage stores application state.

## State for one chat and user

A state belongs to `(chat_id, user_id)`. A state name can be an ordinary string or a `StrEnum` member. Keep data small, JSON-compatible when using SQLite, and free of credentials.

```python
from enum import StrEnum
from goygram import filters

class Signup(StrEnum):
    NAME = "signup:name"

@app.on_cmd("register")
async def register(msg):
    await app.fsm.aset(msg.chat_id, msg.from_id, Signup.NAME, ttl=300)
    await msg.reply("What should I call you?")

@app.on_msg(filt=filters.text & ~filters.is_command() & filters.state(Signup.NAME))
async def save_name(msg):
    await app.fsm.aclear(msg.chat_id, msg.from_id)
    await msg.reply("Thanks!")
```

The caller must have a usable chat and sender ID. In channels or anonymous contexts, check them before using state. `aset`, `aget`, `aget_data`, `aupdate_data` and `aclear` work with an async backend. Do not mix synchronous shortcuts with an async store.

## SQLite and lifecycle

```python
import os
from goygram import GoyGram
from goygram.storage import SQLiteStorage

async def main():
    async with SQLiteStorage("state.sqlite3") as storage:
        app = GoyGram(bot_token=os.environ["TELEGRAM_BOT_TOKEN"], fsm_storage=storage)
        await app.run()
```

The async storage context belongs to your application. Keep it open for as long as handlers use it. SQLite uses disk state, not encrypted Telegram vault storage. Choose a private writable directory, restrict access and include state in your backup policy only if you need it. One SQLite file is not a distributed persistence service; use a suitable backend if workers do not share a filesystem.

## A persistent window

A `Flow` owns a named set of `Screen` definitions, message and navigation state, and callbacks. Use `flow.bind()` once to register its handlers, and `await flow.show(chat_id, user_id, screen)` to open or update its window.

```python
from goygram.ui import Back, Flow, Screen, Toggle

flow = Flow(
    app, "settings",
    {
        "home": Screen("Settings", links={"Notifications": "notifications"}),
        "notifications": Screen(
            lambda data: "Alerts on" if data.get("alerts") else "Alerts off",
            widgets=(Toggle("Toggle alerts", "alerts"), Back()),
        ),
    },
    storage=storage,
).bind()

@app.on_cmd("settings")
async def settings(msg):
    await flow.show(msg.chat_id, msg.from_id, "home")
```

Other widgets include `Paginator` and `Select`. A screen can include `Photo` or `Document`; `TextInput` captures an answer to that window's prompt. Keep the same flow name, screen IDs, storage and transport across a restart if you expect an existing window to continue working. A flow's per-window state is not a replacement for configuration or domain data that must outlive the window TTL.

For custom persistence, start from `goygram.core.fsm.AsyncStorage` and validate your backend's atomicity and namespace behavior with your own deployment model.

### Custom storage

A backend passed as `fsm_storage` implements the `AsyncStorage` contract in `goygram.core.fsm`: `get`, `set`, `update_data`, `clear`, and an atomic `merge_state`. That final operation commits the state name, data merge and expiration together. SQLite uses one transaction for that merge across database connections. If you implement another backend, use its own atomic write primitive and test it with concurrent updates to the same key.
