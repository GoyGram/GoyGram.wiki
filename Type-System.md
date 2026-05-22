# Type System

GoyGram использует Python `__slots__` для zero-overhead хранения полей во всех ключевых объектах. Это исключает `__dict__` и экономит память при массовой обработке событий.

## Основные объекты

### MsgObj

Представляет входящее сообщение из любого транспорта (Bot API / MTProto).

```python
class MsgObj:
    __slots__ = ("src", "raw", "app", "id", "chat_id", "from_id", "text", "is_me")
```

Поля:
- `src` — источник: `"bot"` или `"mt"`
- `raw` — сырой словарь от транспорта
- `app` — ссылка на экземпляр `AppCore`
- `id` / `msg_id` — ID сообщения
- `chat_id`, `from_id` — идентификаторы чата и отправителя
- `text` — текст сообщения (строка)
- `is_me` — флаг собственного сообщения

Методы: `reply()`, `delete()`, `net()`.

### CbObj

Callback Query от инлайн-кнопок.

```python
class CbObj:
    __slots__ = ("src", "raw", "app", "id", "chat_id", "from_id", "msg_id", "data", "text")
```

Методы: `answer()` (вызывает `answerCallbackQuery`), `edit()` (редактирует сообщение).

### PollObj

Опросы.

```python
class PollObj:
    __slots__ = ("src", "raw", "app", "id", "question", "closed", "kind")
```

- `id` — poll_id
- `question` — текст вопроса
- `closed` — `is_closed`
- `kind` — `"poll"`

### MemberObj

Изменения статуса участника.

```python
class MemberObj:
    __slots__ = ("src", "raw", "app", "chat_id", "from_id", "user_id", "old", "new", "kind")
```

- `old` — `old_status`
- `new` — `new_status`
- `kind` — `"member"` (chat_member / my_chat_member)

## Типизированные Bot API типы

Все Bot API типы генерируются из `tools/gen_botapi.py` и хранятся в `goygram/api/types.py`. Каждый тип использует `__slots__` и включает метод `to_dict()` для сериализации:

```python
class User:
    __slots__ = ('id', 'is_bot', 'first_name', 'username')

    def to_dict(self) -> dict[str, Any]:
        return {
            "id": dump(self.id),
            "is_bot": dump(self.is_bot),
            "first_name": dump(self.first_name),
            "username": dump(self.username),
        }
```

Доступные типы: `User`, `Chat`, `InlineKeyboardButton`, `InlineKeyboardMarkup`, `KeyboardButton`, `ReplyKeyboardMarkup`, `Message`.

## dump()

Универсальная функция сериализации, рекурсивно обходит объекты и вызывает `.to_dict()`:

```python
def dump(v: Any) -> Any:
    if hasattr(v, "to_dict"):
        return v.to_dict()
    if isinstance(v, list):
        return [dump(x) for x in v]
    if isinstance(v, dict):
        return {k: dump(x) for k, x in v.items() if x is not None}
    return v
```
