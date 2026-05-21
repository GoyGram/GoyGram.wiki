# Filter System

GoyGram's filter system provides boolean-composable message filters. It's deliberately simple — one dataclass, two built-in filters, and Python's bitwise operators for composition.

## The Filter Class

```python
@dataclass(frozen=True)
class Filter:
    fn: Callable[[object], bool]

    def __call__(self, event: object) -> bool:
        return bool(self.fn(event))

    def __and__(self, other: "Filter") -> "Filter":
        return Filter(lambda e: self(e) and other(e))

    def __or__(self, other: "Filter") -> "Filter":
        return Filter(lambda e: self(e) or other(e))

    def __invert__(self) -> "Filter":
        return Filter(lambda e: not self(e))
```

Key properties:
- **`frozen=True`**: Filters are immutable. Composition creates new Filter objects.
- **`fn`**: A callable receiving the event object (usually `MsgObj`) and returning `bool`
- **Bitwise operators**: `&` (and), `|` (or), `~` (not)

## Built-in Filters

### `text`

```python
text = Filter(lambda e: bool(getattr(e, "text", None)))
```

True if the message has any text content (truthy `text` attribute).

### `me`

```python
me = Filter(lambda e: bool(
    getattr(e, "is_me", False) or
    getattr(e, "from_id", None) == getattr(getattr(e, "app", None), "self_id", object())
))
```

True if the message is from the current account. Uses a two-tier check:
1. If `is_me` is True (set by the transport during normalization)
2. Falls back to comparing `from_id` against `app.self_id`

## Composition Examples

```python
from goygram import filters

# Messages with text that are NOT from me
smart_filter = filters.text & ~filters.me

# Messages with text OR from me
another = filters.text | filters.me

# Only messages from me
only_me = filters.me

# Empty messages (no text)
no_text = ~filters.text
```

## Using Filters

Filters are passed to `on_msg()`:

```python
@app.on_msg(filt=filters.text)
async def text_handler(msg):
    await msg.reply("Got text!")

@app.on_msg(filt=filters.text & ~filters.me)
async def not_me_handler(msg):
    await msg.reply("Message from someone else!")

@app.on_msg(filt=filters.text | filters.me)
async def text_or_me(msg):
    await msg.reply("Either text or from me!")
```

## Filter Evaluation

When `filt` is provided to `on_msg`, the handler is wrapped:

```python
def on_msg(self, fn=None, filt=None):
    def wrap(inner):
        if filt is None:
            self.hook.append(inner)  # no filter — always fires
            return inner

        async def guarded(msg):
            if filt(msg):            # evaluate filter on event
                return await inner(msg)
            return None              # filter failed — skip handler

        self.hook.append(guarded)
        return inner
```

## Custom Filters

Any callable returning `bool` works:

```python
# By chat ID
only_group = Filter(lambda e: getattr(e, "chat_id", 0) < 0)

# By text content
starts_with_slash = Filter(lambda e: getattr(e, "text", "").startswith("/"))

# Combined
my_commands = starts_with_slash & filters.me
```

## Performance Characteristics

- Filter evaluation is **synchronous** — no async, no I/O
- Each composed filter creates a closure (lambda) — negligible overhead
- Filters are evaluated for EVERY incoming message in EVERY registered handler
- No short-circuiting across handlers — if 10 handlers have the same filter, it's evaluated 10 times
- No caching of filter results — each handler's filter runs independently

## Filtering vs Command System

Filters and commands are independent dispatch paths:

```
Message arrives
    ↓
hook (on_msg handlers with filters) → all matched handlers fire
    ↓
cmd_hook (on_cmd handlers) → all matching command handlers fire
```

A message can trigger both a filter-based handler AND a command handler. There's no mutual exclusion — if you need commands to suppress message handlers, implement that logic in the handlers themselves.
