# Bot API Dynamic Dispatch

GoyGram provides transparent access to the entire Bot API method surface through Python's `__getattr__` mechanism. Any `snake_case` method name is converted to `CamelCase` on the fly and dispatched as a Bot API call — no manual method registration needed.

## How It Works

Two layers of dynamic dispatch cover all Bot API methods:

### Layer 1: AppCore.\_\_getattr\_\_

```python
def __getattr__(self, name: str) -> Any:
    # Prefer typed BotAPI methods if available
    if self.api is not None and hasattr(self.api, name):
        return getattr(self.api, name)
    # Fall back to dynamic method generation
    if (self.bot is not None and not name.startswith("mt_")) or \
       (self.mt is not None and name.startswith("mt_")):
        return self._dynamic_method(name)
    raise AttributeError(name)
```

This checks whether `BotAPI` has a typed method first, then falls back to dynamic generation. Methods starting with `mt_` are routed to MTProto.

### Layer 2: BotAPI.\_\_getattr\_\_

```python
class BotAPI:
    def __getattr__(self, name: str) -> Any:
        async def dyn(**kw: Any) -> Any:
            parts = name.split("_")
            meth = parts[0] + "".join(
                x[:1].upper() + x[1:] for x in parts[1:]
            )
            return await self.call(meth, **kw)
        return dyn
```

This is the fully dynamic layer — any `snake_case` name is converted and dispatched. `BotAPI.call()` runs `dump(kw)` on all parameters and calls `self.net.req(method_name, data)`.

## Name Conversion

`_bot_method_name` / `_camel` converts `snake_case` → `CamelCase`:

```python
def _bot_method_name(self, name: str) -> str:
    if "_" in name:
        parts = name.split("_")
        return parts[0] + "".join(
            x[:1].upper() + x[1:] for x in parts[1:]
        )
    return name
```

Examples:

| `app.method_name(...)` | Bot API method |
|---|---|
| `send_message` | `sendMessage` |
| `get_chat_administrators` | `getChatAdministrators` |
| `delete_webhook` | `deleteWebhook` |
| `set_my_commands` | `setMyCommands` |
| `edit_message_reply_markup` | `editMessageReplyMarkup` |

## Dynamic Method Generation

`_dynamic_method` creates an `async` callable on the fly:

```python
def _dynamic_method(self, name: str):
    async def call(**kw: Any) -> Any:
        if name.startswith("mt_"):
            return await self.mt_req(name[3:], **kw)
        return await self.bot_req(
            self._bot_method_name(name), **kw
        )
    return call
```

The generated function is returned from `__getattr__` and cached by the Python attribute lookup mechanism for subsequent calls.

## Pre-built Method Wrappers

For commonly-used methods, GoyGram also registers concrete wrappers at module load time. `_BOT_WRAP` in `client.py` lists ~40 Bot API methods that get `AppCore` methods via `_mk_bot()`:

```python
_BOT_WRAP = [
    "ban_chat_member", "unban_chat_member",
    "restrict_chat_member", "promote_chat_member",
    "set_chat_permissions", "export_chat_invite_link",
    "get_chat", "get_chat_member", "send_poll", "stop_poll",
    "pin_chat_message", "unpin_chat_message", "leave_chat",
    # ... ~30 more
]

def _mk_bot(name: str) -> Any:
    async def fn(self: AppCore, **kw: Any) -> Any:
        return await self.bot_req(_camel(name), **kw)
    fn.__name__ = name
    return fn

for _name in _BOT_WRAP:
    setattr(AppCore, _name, _mk_bot(_name))
    setattr(GoyGram, _name, _mk_fac(_name))
```

These pre-built wrappers exist for `help()` / `__dir__` introspection and slightly faster attribute lookup, but the dynamic `__getattr__` fallback handles everything else.

## Usage Examples

```python
app = GoyGram(bot_token="...")

# All of these work through dynamic dispatch:
await app.send_message(chat_id=123, text="Hello")
await app.get_chat(chat_id=123)
await app.get_chat_administrators(chat_id=123)
await app.set_my_commands(commands=[...])
await app.send_document(chat_id=123, document=open("file.pdf", "rb"))
await app.delete_webhook(drop_pending_updates=True)

# Any Bot API method — even newly released ones — works immediately:
await app.get_business_connection(business_connection_id="...")
```

## MTProto Parallel

The same mechanism applies to MTProto methods with the `mt_` prefix:

```python
# MTProto calls — prefix drops, dispatched via mt_req()
await app.mt_get_dialogs(limit=50)
await app.mt_get_history(chat_id=123, limit=100)
await app.mt_send_reaction(chat_id=456, msg_id=789, reaction="👍")
await app.mt_resolve_peer(username="durov")
```

Pre-built MTProto wrappers from `_MT_WRAP` (50+ methods) follow the same pattern.
