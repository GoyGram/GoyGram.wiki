# PollObj Reference

`PollObj` представляет опросы (polls) из Bot API.

## Структура

```python
class PollObj:
    __slots__ = ("src", "raw", "app", "id", "question", "closed", "kind")

    def __init__(self, src: str, raw: dict[str, Any], app: Any) -> None:
        self.src = src
        self.raw = raw
        self.app = app
        self.id = raw.get("poll_id") or raw.get("id")
        self.question = raw.get("question", "")
        self.closed = bool(raw.get("is_closed", False))
        self.kind = raw.get("kind", "poll")
```

## Поля

| Поле | Источник | Тип |
|------|----------|-----|
| `id` | `poll.id` / `poll_id` | `str`/`int`/`None` |
| `question` | `poll.question` | `str` |
| `closed` | `poll.is_closed` | `bool` |
| `kind` | — | `"poll"` |

## Нормализация из Bot API

`BotNet.norm()` извлекает poll из обновлений:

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

## on_poll() хендлер

```python
app = GoyGram(bot_token="...")

@app.on_poll
async def handle_poll(poll: PollObj):
    if poll.closed:
        await app.send_msg(poll.chat_id,
            f"Опрос «{poll.question}» завершён")
    else:
        await app.send_msg(poll.chat_id,
            f"Новый опрос: {poll.question}")
```

## Диспетчеризация

В `Disp.one()` события с `kind == "poll"` направляются в `poll_hook`:

```python
if kind == "poll":
    poll = PollObj(pkt.get("src", "sys"), data, self.app)
    for fn in list(getattr(self.app, "poll_hook", [])):
        try:
            await fn(poll)
        except Exception as e:
            self.log.error("Handler failure: %r", e)
```
