# Dynamic Method Resolution

GoyGram lets you call **any Telegram Bot API method** without it being explicitly coded. `app.sendDocument(...)`, `app.getChat(...)`, `app.banChatMember(...)` — all work through `__getattr__` magic.

## How It Works

### 1. The `__getattr__` Chain

When you write `app.sendDocument(...)`, Python can't find `sendDocument` on the `GoyGram` object. The fallback `__getattr__` is called:

```python
class GoyGram:
    def __getattr__(self, name: str) -> Any:
        return getattr(self.core, name)
```

Which delegates to `AppCore.__getattr__`:

```python
class AppCore:
    def __getattr__(self, name: str) -> Any:
        # Priority 1: Check BotAPI typed methods
        if self.api is not None and hasattr(self.api, name):
            return getattr(self.api, name)

        # Priority 2: Dynamic dispatch for bot or mt methods
        if (self.bot is not None and not name.startswith("mt_")) or \
           (self.mt is not None and name.startswith("mt_")):
            return self._dynamic_method(name)

        raise AttributeError(name)
```

### 2. Name Resolution

**Snake_case conversion** happens before the API call:

```python
def _bot_method_name(self, name: str) -> str:
    if "_" in name:
        parts = name.split("_")
        return parts[0] + "".join(x[:1].upper() + x[1:] for x in parts[1:])
    return name
```

Examples:
- `send_document` → `sendDocument`
- `get_chat_administrators` → `getChatAdministrators`
- `answer_callback_query` → `answerCallbackQuery`
- `sendDocument` (no underscores) → `sendDocument` (passed through)

**MTProto prefix stripping**:
- `mt_get_dialogs` → `get_dialogs` (the `mt_` prefix is stripped, then the method is routed to MTProto)

### 3. Dynamic Method Factory

```python
def _dynamic_method(self, name: str):
    async def call(**kw: Any) -> Any:
        if name.startswith("mt_"):
            return await self.mt_req(name[3:], **kw)
        return await self.bot_req(self._bot_method_name(name), **kw)
    return call
```

Every time you call an unknown method, a new async closure is created, calls the right transport, and returns the result. The closure is **not cached** — a fresh one is created per attribute access. This is intentional simplicity over micro-optimization.

## Static Wrapper Generation

For commonly-used methods, GoyGram generates static wrappers at module load time:

```python
_BOT_WRAP = [
    "ban_chat_member", "unban_chat_member", "restrict_chat_member",
    "promote_chat_member", "set_chat_administrator_custom_title",
    "ban_chat_sender_chat", "unban_chat_sender_chat",
    "set_chat_permissions", "export_chat_invite_link",
    "create_chat_invite_link", "edit_chat_invite_link",
    "revoke_chat_invite_link", "approve_chat_join_request",
    "decline_chat_join_request", "set_chat_photo",
    "delete_chat_photo", "set_chat_title", "set_chat_description",
    "pin_chat_message", "unpin_chat_message",
    "unpin_all_chat_messages", "leave_chat", "get_chat",
    # ... and more
]

_MT_WRAP = [
    "get_me", "resolve_peer", "get_dialogs", "get_history",
    "get_messages", "send_reaction", "forward_messages",
    "copy_messages", "pin_message", "unpin_message",
    # ... and more
]
```

These are bound via `setattr`:

```python
def _mk_bot(name: str) -> Any:
    async def fn(self: AppCore, **kw: Any) -> Any:
        return await self.bot_req(_camel(name), **kw)
    fn.__name__ = name
    return fn

for _name in _BOT_WRAP:
    setattr(AppCore, _name, _mk_bot(_name))
    setattr(GoyGram, _name, _mk_fac(_name))
```

This means commonly-used methods have **direct attribute access** (faster than `__getattr__`) and appear in `dir()` for IDE autocomplete.

## Three-Tier Resolution

| Tier | Mechanism | Speed | Examples |
|------|-----------|-------|----------|
| 1. Direct attribute | `setattr` at module load | Fastest | `send_msg`, `get_chat`, `mt_get_dialogs` |
| 2. BotAPI typed | `BotAPI.__getattr__` | Fast | `get_me`, `send_message`, `edit_message_text` |
| 3. Dynamic dispatch | `_dynamic_method()` closure | Slightly slower | `sendAnimation`, `getUserProfilePhotos`, any method not in tiers 1/2 |

## The `help()` Method

```python
app.help()  # prints DX overview
```

Or:

```python
from goygram.utils import print_methods
print_methods(app)
```

Prints a list of shortcuts, filters, and dynamic method hints. Useful for exploring what's available.

## `__dir__` Augmentation

```python
class GoyGram:
    def __dir__(self) -> list[str]:
        base = set(super().__dir__())
        base.update({"help", "sendDocument", "getChat",
                      "getUpdates", "mt_get_dialogs"})
        return sorted(base)
```

This ensures common methods show up in IDE autocomplete and `dir(app)`, even though they're caught by `__getattr__`. The `AppCore.__dir__` has the same augmentation.
