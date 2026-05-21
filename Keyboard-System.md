# Keyboard System

GoyGram provides inline keyboards, reply keyboards, force-reply, and keyboard removal — all through simple builder classes in `goygram/types/kbd.py`.

## Inline Keyboard (InlineKbd)

```python
from goygram import GoyGram, InlineKbd

kbd = InlineKbd()
kbd.add_btn("Click Me", data="btn_click")              # row 0
kbd.add_btn("Google", url="https://google.com")         # row 0
kbd.add_btn("Row 2 Button", data="row2", row=1)        # row 1

# Or with add_row:
kbd.add_row(
    Btn("Yes", data="yes"),
    Btn("No", data="no")
)

await msg.reply("Choose:", kbd=kbd)
```

### Btn Class
```python
class Btn:
    __slots__ = ("text", "data", "url")
    # data → callback_data in Bot API output
    # url → url in Bot API output
    # Both are optional — at least one should be provided
```

### InlineKbd Class
```python
class InlineKbd:
    __slots__ = ("rows",)
    # rows is a list of lists of Btn
```

Methods:
- `add_btn(text, data=None, url=None, row=-1)` — add to existing row (default: new row)
- `add_row(*btns)` — add an entire row at once

Serialization:
```python
def to_dict(self):
    return {"inline_keyboard": [[x.to_dict() for x in row] for row in self.rows]}
```

## Reply Keyboard (ReplyKbd)

```python
from goygram import ReplyKbd

kbd = ReplyKbd(resize=True, once=False)
kbd.add_btn("Option A")
kbd.add_btn("Option B")
kbd.add_btn("More Options", row=1)

await msg.reply("Pick one:", kbd=kbd)
```

```python
class ReplyKbd:
    __slots__ = ("rows", "resize", "once")
    # resize: shrink keyboard to fit buttons
    # once: hide keyboard after first use
```

Serialization:
```python
def to_dict(self):
    return {
        "keyboard": [[{"text": x.text} for x in row] for row in self.rows],
        "resize_keyboard": self.resize,
        "one_time_keyboard": self.once,
    }
```

## Force Reply

```python
from goygram import ForceReply

await msg.reply("Enter your name:", kbd=ForceReply(placeholder="Your name..."))
```

```python
class ForceReply:
    __slots__ = ("selective", "placeholder")
    # selective: only show to mentioned users
    # placeholder: input field placeholder text
```

## Remove Keyboard

```python
from goygram import ReplyGone

await msg.reply("Keyboard removed.", kbd=ReplyGone(selective=True))
```

```python
class ReplyGone:
    __slots__ = ("selective",)
    # selective: only remove for mentioned users
```

## Link Preview Options

```python
from goygram import LinkOpts

# Disable preview
await msg.reply("https://example.com", link_options=LinkOpts(disabled=True))

# Custom preview
await msg.reply("Check this out", link_options=LinkOpts(
    url="https://example.com",
    small=True,       # prefer small media
    large=False,
    above=False       # show preview above text
))
```

## Transport Handling

The `to_dict()` serialization is transport-aware at the call site. In `AppCore.send_msg()`:

```python
if way == "bot":
    if kbd is not None:
        data["reply_markup"] = kbd.to_dict() if hasattr(kbd, "to_dict") else kbd
else:  # mt
    if kbd is not None:
        data["kbd"] = kbd  # passed as-is, TL-serialized later
```

For Bot API, keyboards are always converted to dict (JSON). For MTProto, they're passed through to the TL serializer. The `to_dict()` convention bridges both worlds.

## Memory

All keyboard classes use `__slots__` — no `__dict__` overhead. Keyboards are typically short-lived (created, sent, discarded), so this is a micro-optimization that adds up at scale when sending thousands of messages.
