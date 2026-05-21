# CbObj Reference

`CbObj` wraps callback query events from inline keyboard button presses. Bot API only — MTProto doesn't use the Bot API callback mechanism.

## Class Definition

```python
class CbObj:
    __slots__ = ("src", "raw", "app", "id", "chat_id", "from_id", "msg_id", "data", "text")

    def __init__(self, src, raw, app):
        self.src = src                    # almost always "bot"
        self.raw = raw                    # original event dict
        self.app = app                    # AppCore reference
        self.id = raw.get("query_id") or raw.get("id")  # callback query ID
        self.chat_id = raw.get("chat_id") # source chat ID
        self.from_id = raw.get("from_id") # user who pressed the button
        self.msg_id = raw.get("msg_id")   # message ID with the keyboard
        self.data = raw.get("data", "")   # callback_data from pressed button
        self.text = raw.get("text", "")   # source message text
```

## Properties

| Property | Type | Description |
|----------|------|-------------|
| `id` | `str \| None` | Callback query ID (required for answer) |
| `chat_id` | `int \| str \| None` | Chat where the keyboard message lives |
| `from_id` | `int \| None` | User who pressed the button |
| `msg_id` | `int \| None` | Message ID of the keyboard message |
| `data` | `str` | `callback_data` value from the pressed button |
| `text` | `str` | Text of the original message (or caption) |

## Methods

### `answer(text=None, alert=False, url=None, cache_time=0)`

Send a callback query answer (toast or popup). This is required — Telegram expects you to answer every callback query.

```python
await cb.answer("Got it!")                              # toast
await cb.answer("Error!", alert=True)                   # alert popup
await cb.answer("Open site", url="https://example.com") # open URL
```

Returns `None` if `id` is missing.

### `edit(text, kbd=None, **kw)`

Edit the message that contained the keyboard. The message must have been sent by your bot.

```python
await cb.edit("Updated text")
await cb.edit("New text", kbd=new_keyboard)
```

Bot API only. Returns the API result. Returns `None` if `chat_id` or `msg_id` is missing.

## Handler Registration

```python
@app.on_cb()
async def my_callback(cb):
    match cb.data:
        case "btn_yes":
            await cb.answer("You picked YES")
            await cb.edit("✅ Confirmed!")
        case "btn_no":
            await cb.answer("You picked NO")
            await cb.edit("❌ Declined")
```

Multiple `on_cb` handlers fire in registration order — all matching handlers will execute if you don't implement your own routing logic.
