# Bot API Code Generator

Утилита `tools/gen_botapi.py` генерирует `goygram/api/types.py` и `goygram/api/methods.py` — типизированные Python-классы для Bot API.

## Источники данных

1. **Онлайн**: парсинг [core.telegram.org/bots/api](https://core.telegram.org/bots/api) через `HTMLParser`
2. **Локальный файл**: `--in schema.json` (JSON с ключами `types` и `methods`)
3. **Fallback**: встроенная `FALLBACK` схема с базовыми типами

## Парсер: BotHtml

Класс `BotHtml(HTMLParser)` ищет секции с заголовками `<h4>` (названия типов/методов) и следующими за ними `<table>` (поля/параметры):

```python
class BotHtml(HTMLParser):
    def handle_starttag(self, tag, attrs):
        if tag == "h4":
            self.in_h4 = True       # начинаем сбор названия
        elif tag == "table":
            self.in_table = True    # начинаем сбор таблицы

    def flush(self):
        # Различаем таблицы параметров и таблицы полей по заголовкам:
        if "parameter" in headers:
            # Это метод → self.methods.append(...)
        if "field" in headers:
            # Это тип → self.types.append(...)
```

## Преобразование типов

Функция `py_t()` конвертирует Telegram-нотацию в Python-аннотации:

```python
def py_t(tp: str, opt: bool = False) -> str:
    raw = tp.replace("Integer", "int").replace("String", "str") \
            .replace("Boolean", "bool").replace("Float", "float") \
            .replace("Array of ", "list[")
    raw = raw.replace(" or ", "|").replace("InputFile", "bytes|str") \
             .replace("Object", "dict[str,Any]")
    if opt and "None" not in raw:
        raw = f"{raw}|None"
    return raw or "Any"
```

Имена полей конвертируются в snake_case:

```python
def snake(name: str) -> str:
    return re.sub(r"(?<!^)(?=[A-Z])", "_", name).lower()
```

## Генерация types.py

```python
def gen_types(spec) -> str:
    for tp in spec["types"]:
        name = tp["name"]
        fields = tp.get("fields", [])
        # Генерирует:
        # class {name}:
        #     __slots__ = (...)
        #     def __init__(self, ...): ...
        #     def to_dict(self) -> dict[str, Any]: ...
```

## Генерация methods.py

```python
def gen_methods(spec) -> str:
    out = [..., "class BotAPI:", ...]
    for m in spec["methods"]:
        py_name = snake(m["name"])
        # Генерирует:
        # async def send_message(self, chat_id, text, ...) -> Message:
        #     data = {}
        #     if chat_id is not None: data["chat_id"] = dump(chat_id)
        #     ...
        #     return await self.net.req("sendMessage", data)
```

Плюс динамический `__getattr__`:

```python
def __getattr__(self, name: str) -> Any:
    async def dyn(**kw: Any) -> Any:
        parts = name.split("_")
        meth = parts[0] + "".join(x[:1].upper() + x[1:] for x in parts[1:])
        return await self.call(meth, **kw)
    return dyn
```

## FALLBACK схема

Используется если:
- Сеть недоступна
- Структура страницы изменилась и парсер не смог извлечь данные
- Произошла любая другая ошибка загрузки

Содержит минимальный набор: `User`, `Chat`, `InlineKeyboardButton`, `InlineKeyboardMarkup`, `KeyboardButton`, `ReplyKeyboardMarkup`, `Message` + методы `getMe`, `sendMessage`, `editMessageText`, `deleteMessage`.

## Запуск

```bash
python tools/gen_botapi.py                     # из core.telegram.org
python tools/gen_botapi.py --in schema.json    # из JSON
python tools/gen_botapi.py --out custom/api/   # свой выходной путь
```
