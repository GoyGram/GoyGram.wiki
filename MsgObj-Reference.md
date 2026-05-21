# MsgObj Reference

The `MsgObj` class wraps incoming messages from both Bot API and MTProto transports. Every handler receives one.

## Class Definition

```python
class MsgObj:
    __slots__ = ("src", "raw", "app", "id", "chat_id", "from_id", "text", "is_me")

    def __init__(self, src: str, raw: dict, app):
        self.src = src                    # "bot" or "mt"
        self.raw = raw                    # original normalized event dict
        self.app = app                    # AppCore reference
        self.id = raw.get("msg_id")       # message ID
        self.chat_id = raw.get("chat_id") # chat/channel/user ID
        self.from_id = raw.get("from_id") # sender user ID
        self.text = str(raw.get("text", "")) # message text (always a string)
        self.is_me = bool(raw.get("is_me", False))  # from current account?
```

## Properties

| Property | Type | Description |
|----------|------|-------------|
| `msg_id` | `int \| None` | Alias for `id` |
| `src` | `str` | `"bot"` or `"mt"` — transport source |
| `chat_id` | `int \| str \| None` | Target chat ID |
| `from_id` | `int \| None` | Sender user ID |
| `text` | `str` | Message text (empty string if no text) |
| `is_me` | `bool` | True if the message is from the current account |
| `raw` | `dict` | Raw normalized event dict (for advanced use) |
| `app` | `AppCore` | Internal app reference |

## Methods

### `reply(text, kbd=None, topic_id=None, link_options=None, **kw)`

Reply to the message. Automatically uses the same transport the message came from.

```python
await msg.reply("Hello back")
await msg.reply("With keyboard", kbd=my_kbd)
await msg.reply("Click here", link_options=LinkOpts(disabled=True))
```

Returns the result from the transport's `send_msg` call.

### `delete()`

Delete this message.

```python
await msg.delete()
```

Returns `None` if `chat_id` or `msg_id` is missing.

## Memory Notes

`__slots__` is used — no `__dict__`. The raw dict is stored by reference (not copied), so `msg.raw` gives you the full original event data. This is useful for accessing transport-specific fields not captured in the typed attributes.

## Event Source

The `src` field follows the message through the pipeline:

```
BotNet.spin() → bus.push("bot", data) → MsgObj(src="bot")
MTNet.spin() → bus.push("mt", data) → MsgObj(src="mt")
```

The `net()` helper returns the correct transport instance:

```python
def net(self):
    if self.src == "bot":
        return self.app.bot
    return self.app.mt
```

This is used internally by `reply()` and `delete()` to call the right transport.
