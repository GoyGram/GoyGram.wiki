# Callback Query Handling

Callback Query — это события от инлайн-кнопок, которые приходят через Bot API (`update.callback_query`).

## CbObj

```python
class CbObj:
    __slots__ = ("src", "raw", "app", "id", "chat_id", "from_id", "msg_id", "data", "text")

    def __init__(self, src: str, raw: dict[str, Any], app: Any) -> None:
        self.src = src
        self.raw = raw
        self.app = app
        self.id = raw.get("query_id") or raw.get("id")
        self.chat_id = raw.get("chat_id")
        self.from_id = raw.get("from_id")
        self.msg_id = raw.get("msg_id")
        self.data = raw.get("data", "")
        self.text = raw.get("text", "")
```

Поля `data` и `text` извлекаются из callback_query. `data` — это `callback_data`, `text` — текст исходного сообщения (из `message.text` или `message.caption`).

## answer()

Отвечает на callback query через `answerCallbackQuery`:

```python
async def answer(self, text=None, alert=False, url=None, cache_time=0):
    return await self.app.bot.call(
        "answerCallbackQuery",
        callback_query_id=str(self.id),
        text=text,
        show_alert=alert,
        url=url,
        cache_time=cache_time
    )
```

- `text` — всплывающее уведомление (до 200 символов)
- `alert` — показывать как alert вместо toast
- `url` — URL для открытия вместо уведомления
- `cache_time` — кэширование ответа (сек)

## edit()

Редактирует сообщение, к которому привязана кнопка:

```python
async def edit(self, text: str, kbd=None, **kw):
    return await self.app.bot.call(
        "editMessageText",
        chat_id=self.chat_id,
        message_id=int(self.msg_id),
        text=text,
        **{"reply_markup": kbd} if kbd else {},
        **kw
    )
```

## Использование

```python
app = GoyGram(bot_token="...")

@app.on_cb
async def handle_callback(cb: CbObj):
    if cb.data == "accept":
        await cb.answer("Принято!", alert=True)
        await cb.edit("✅ Подтверждено")
```

## src-based транспорт

`CbObj` наследует `src` от транспорта. При вызове `edit()` или `answer()` используется `app.bot` (BotNet), так как callback query работает только через Bot API.
