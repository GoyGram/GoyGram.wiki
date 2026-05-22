# Bot API Code Generator

`tools/gen_botapi.py` generates `goygram/api/types.py` and `goygram/api/methods.py` — typed Python classes for the Telegram Bot API. It can parse the official documentation live or work from a local JSON schema.

## Data Sources

Three-tier fallback:

1. **Online**: parses [core.telegram.org/bots/api](https://core.telegram.org/bots/api) via `HTMLParser`
2. **Local file**: `--in schema.json` — JSON with `{"types": [...], "methods": [...]}`
3. **Built-in FALLBACK**: minimal schema with essential types/methods

```python
def load_schema(src: str | None) -> dict[str, Any]:
    if src:
        raw = Path(src).read_text(encoding="utf-8")
    else:
        try:
            with urllib.request.urlopen(BOT_URL, timeout=20) as r:
                raw = r.read().decode("utf-8", "replace")
        except Exception:
            return FALLBACK  # network unavailable or parse error

    txt = raw.strip()
    if txt.startswith("{"):
        obj = json.loads(txt)
        if "types" in obj and "methods" in obj:
            return obj

    p = BotHtml()
    p.feed(raw)
    if p.types or p.methods:
        return {"types": p.types or FALLBACK["types"],
                "methods": p.methods or FALLBACK["methods"]}
    return FALLBACK
```

## HTML Parser: BotHtml

Extends `HTMLParser` to extract types and methods from the Bot API documentation:

```python
class BotHtml(HTMLParser):
    def handle_starttag(self, tag, attrs):
        if tag == "h4":
            self.in_h4 = True       # capture section title
        elif tag == "table":
            self.in_table = True    # capture parameter table

    def flush(self):
        headers = " ".join(x.lower() for x in self.head)
        if "parameter" in headers:
            # Method parameter table → self.methods.append(...)
            ...
        if "field" in headers:
            # Type field table → self.types.append(...)
            ...
```

Section titles (from `<h4>`) provide the type/method name. Following `<table>` elements contain fields or parameters. The parser distinguishes them by checking column headers for "parameter" or "field".

## Type Conversion: py_t()

Converts Telegram Bot API type notation to Python type annotations:

```python
def py_t(tp: str, opt: bool = False) -> str:
    raw = tp.replace("Integer", "int") \
            .replace("String", "str") \
            .replace("Boolean", "bool") \
            .replace("Float", "float") \
            .replace("True", "bool") \
            .replace("Array of ", "list[")
    raw = raw.replace(" or ", "|") \
             .replace("InputFile", "bytes|str") \
             .replace("Object", "dict[str,Any]")
    raw = raw.replace("'", "")
    if opt and "None" not in raw:
        raw = f"{raw}|None"
    return raw or "Any"
```

Field and parameter names are snake_cased:

```python
def snake(name: str) -> str:
    return re.sub(r"(?<!^)(?=[A-Z])", "_", name).lower()
# "chatId" → "chat_id"
# "messageThreadId" → "message_thread_id"
```

## Generated types.py

Each Telegram type becomes a Python class with `to_dict()`:

```python
class User:
    __slots__ = ('id', 'is_bot', 'first_name', 'username')

    def __init__(self, id: int, is_bot: bool, first_name: str,
                 username: str|None = None) -> None:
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

The `dump()` helper recursively converts nested objects:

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

## Generated methods.py

The `BotAPI` class wraps each API method:

```python
class BotAPI:
    __slots__ = ("net",)

    def __init__(self, net: Any) -> None:
        self.net = net

    async def send_message(self, chat_id: int|str, text: str,
                           parse_mode: str|None = None,
                           reply_parameters: dict[str,Any]|None = None,
                           reply_markup: InlineKeyboardMarkup|ReplyKeyboardMarkup|dict[str,Any]|None = None,
                           message_thread_id: int|None = None) -> Message:
        data: dict[str, Any] = {}
        if chat_id is not None:
            data["chat_id"] = dump(chat_id)
        if text is not None:
            data["text"] = dump(text)
        if parse_mode is not None:
            data["parse_mode"] = dump(parse_mode)
        if reply_parameters is not None:
            data["reply_parameters"] = dump(reply_parameters)
        if reply_markup is not None:
            data["reply_markup"] = dump(reply_markup)
        if message_thread_id is not None:
            data["message_thread_id"] = dump(message_thread_id)
        return await self.net.req("sendMessage", data)
```

A dynamic `__getattr__` provides fallback access to any method not explicitly generated:

```python
def __getattr__(self, name: str) -> Any:
    async def dyn(**kw: Any) -> Any:
        parts = name.split("_")
        meth = parts[0] + "".join(x[:1].upper() + x[1:] for x in parts[1:])
        return await self.call(meth, **kw)
    return dyn
```

This means `bot_api.send_message(...)` resolves to `self.call("sendMessage", ...)` even if `send_message` isn't in the generated output.

## Built-in FALLBACK Schema

Used when network access fails or the HTML structure changes:

```python
FALLBACK = {
    "types": [
        {"name": "User", "fields": [
            {"name": "id", "type": "int"},
            {"name": "is_bot", "type": "bool"},
            {"name": "first_name", "type": "str"},
            {"name": "username", "type": "str", "optional": True}
        ]},
        {"name": "Chat", "fields": [...]},
        {"name": "InlineKeyboardMarkup", "fields": [...]},
        {"name": "ReplyKeyboardMarkup", "fields": [...]},
        {"name": "Message", "fields": [...]},
    ],
    "methods": [
        {"name": "getMe", "returns": "User", "params": []},
        {"name": "sendMessage", "returns": "Message", "params": [...]},
        {"name": "editMessageText", "returns": "Message|bool", "params": [...]},
        {"name": "deleteMessage", "returns": "bool", "params": [...]},
    ],
}
```

## Running

```bash
# Fetch live from core.telegram.org → goygram/api/
python tools/gen_botapi.py

# From a JSON schema file
python tools/gen_botapi.py --in schema.json

# Custom output directory
python tools/gen_botapi.py --out custom/api/

# Generate from a downloaded HTML page
python tools/gen_botapi.py --in page.html
```

## See Also

- [TL Schema Generator](TL-Schema-Generator) — MTProto TL schema code generation
