# Bot API Types

Типы генерируются утилитой `tools/gen_botapi.py` и сохраняются в `goygram/api/types.py`.

## Генерация

Утилита парсит [core.telegram.org/bots/api](https://core.telegram.org/bots/api) через `HTMLParser` (класс `BotHtml`), извлекает таблицы типов и методов, и генерирует Python-классы с `__slots__` и `to_dict()`.

```bash
python tools/gen_botapi.py  # генерирует api/types.py и api/methods.py
python tools/gen_botapi.py --in schema.json  # из локального файла
```

## Доступные типы

Из fallback-схемы (используется при недоступности сети):

- **User** — `id`, `is_bot`, `first_name`, `username`
- **Chat** — `id`, `type`, `title`, `username`
- **InlineKeyboardButton** — `text`, `callback_data`, `url`
- **InlineKeyboardMarkup** — `inline_keyboard` (список кнопок)
- **KeyboardButton** — `text`
- **ReplyKeyboardMarkup** — `keyboard`, `resize_keyboard`, `one_time_keyboard`
- **Message** — `message_id`, `date`, `chat`, `text`

## Структура класса

Каждый тип — dataclass-like с `__slots__`:

```python
class User:
    __slots__ = ('id', 'is_bot', 'first_name', 'username')

    def __init__(self, id: int, is_bot: bool, first_name: str, username: str | None = None) -> None:
        self.id = id
        self.is_bot = is_bot
        self.first_name = first_name
        self.username = username

    def to_dict(self) -> dict[str, Any]:
        return {
            "id": dump(self.id),
            "is_bot": dump(self.is_bot),
            "first_name": dump(self.first_name),
            "username": dump(self.username),
        }
```

## Сериализация

`to_dict()` вызывается через универсальную функцию `dump()`, которая рекурсивно обходит вложенные структуры. Используется при отправке запросов к Bot API — все параметры прогоняются через `dump()` перед JSON-сериализацией.

## Fallback-схема

Если парсер не может достать актуальные типы с сайта (нет сети, изменилась структура), используется вшитая `FALLBACK` схема в `tools/gen_botapi.py`, содержащая минимальный набор типов и методов для базового функционирования.
