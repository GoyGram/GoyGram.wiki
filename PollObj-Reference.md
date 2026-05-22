# PollObj Reference

`PollObj` represents Telegram poll objects from the Bot API. It wraps raw poll data and exposes a clean interface for poll-related event handlers.

## Structure

```python
class PollObj:
    __slots__ = ("src", "raw", "app", "id", "question", "closed", "kind")

    def __init__(self, src: str, raw: dict[str, Any], app: Any) -> None:
        self.src = src                      # "bot" or "sys"
        self.raw = raw                      # original poll dict
        self.app = app                      # reference to the GoyGram app
        self.id = raw.get("poll_id") or raw.get("id")
        self.question = raw.get("question", "")
        self.closed = bool(raw.get("is_closed", False))
        self.kind = raw.get("kind", "poll")
```

## Fields

| Field | Source | Type | Description |
|-------|--------|------|-------------|
| `src` | — | `str` | Origin: `"bot"` for Bot API, `"sys"` for internal events |
| `raw` | — | `dict` | Full raw poll dictionary |
| `app` | — | `GoyGram` | Reference to the application instance |
| `id` | `poll.id` / `poll_id` | `str`/`int`/`None` | Poll unique identifier |
| `question` | `poll.question` | `str` | Poll question text |
| `closed` | `poll.is_closed` | `bool` | Whether the poll is closed |
| `kind` | — | `str` | Always `"poll"` |

## Normalization from Bot API

`BotNet.norm()` extracts poll data from incoming updates:

```python
poll = upd.get("poll")
if isinstance(poll, dict):
    return {
        "kind": "poll",
        "src": "bot",
        "poll_id": poll.get("id"),
        "question": poll.get("question", ""),
        "is_closed": bool(poll.get("is_closed", False)),
        ...
    }
```

The normalized dict is later converted to a `PollObj` by the dispatcher.

## on_poll() handler

Register a handler for poll events:

```python
from goygram import GoyGram

app = GoyGram(bot_token="YOUR_BOT_TOKEN")

@app.on_poll
async def handle_poll(poll: PollObj):
    if poll.closed:
        await app.send_msg(poll.chat_id,
            f"Poll «{poll.question}» has closed")
    else:
        await app.send_msg(poll.chat_id,
            f"New poll: {poll.question}")
```

## Dispatching

In `Dispatch.one()`, events with `kind == "poll"` are routed to `poll_hook`:

```python
# From goygram/core/dispatch.py
if kind == "poll":
    poll = PollObj(pkt.get("src", "sys"), data, self.app)
    for fn in list(getattr(self.app, "poll_hook", [])):
        try:
            await fn(poll)
        except Exception as e:
            self.log.error("Handler failure: %r", e)
```

The dispatcher creates a `PollObj` from the event data and calls all registered poll handlers in sequence. Errors in individual handlers are logged but do not prevent other handlers from executing.
