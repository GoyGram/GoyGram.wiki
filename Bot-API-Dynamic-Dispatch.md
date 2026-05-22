# Bot API Dynamic Dispatch

GoyGram использует динамическую диспетчеризацию методов Bot API через `__getattr__`, превращая `snake_case` в `CamelCase` на лету.

## Как это работает

В `AppCore` определён метод `__getattr__`, который перехватывает обращения к несуществующим атрибутам:

```python
def __getattr__(self, name: str) -> Any:
    if self.api is not None and hasattr(self.api, name):
        return getattr(self.api, name)
    if (self.bot is not None and not name.startswith("mt_")) or \
       (self.mt is not None and name.startswith("mt_")):
        return self._dynamic_method(name)
    raise AttributeError(name)
```

## Преобразование имён

`_bot_method_name` конвертирует snake_case → CamelCase:

```python
def _bot_method_name(self, name: str) -> str:
    if "_" in name:
        parts = name.split("_")
        return parts[0] + "".join(x[:1].upper() + x[1:] for x in parts[1:])
    return name
```

Примеры:
- `send_message` → `sendMessage`
- `get_chat_administrators` → `getChatAdministrators`
- `delete_webhook` → `deleteWebhook`

## Dynamic method generation

`_dynamic_method` создаёт асинхронную функцию на лету:

```python
def _dynamic_method(self, name: str):
    async def call(**kw: Any) -> Any:
        if name.startswith("mt_"):
            return await self.mt_req(name[3:], **kw)
        return await self.bot_req(self._bot_method_name(name), **kw)
    return call
```

## Примеры использования

```python
app = GoyGram(bot_token="...")

# Все эти вызовы работают через динамическую диспетчеризацию:
await app.send_message(chat_id=123, text="Привет")
await app.get_chat(chat_id=123)
await app.get_chat_administrators(chat_id=123)
await app.set_my_commands(commands=[...])
await app.send_document(chat_id=123, document=open("file.pdf", "rb"))
await app.delete_webhook(drop_pending_updates=True)
```

## BotAPI.__getattr__

Второй уровень — `BotAPI.__getattr__` в `api/methods.py`:

```python
class BotAPI:
    def __getattr__(self, name: str) -> Any:
        async def dyn(**kw: Any) -> Any:
            parts = name.split("_")
            meth = parts[0] + "".join(x[:1].upper() + x[1:] for x in parts[1:])
            return await self.call(meth, **kw)
        return dyn
```

Это позволяет любые snake_case-методы прозрачно проксировать в Bot API.

## MTProto аналогия

Для MTProto методов используется префикс `mt_`:

```python
await app.mt_get_dialogs(limit=50)
await app.mt_get_history(chat_id=123, limit=100)
await app.mt_send_reaction(chat_id=123, msg_id=456, reaction="👍")
```

Префикс `mt_` отрезается, и метод отправляется через `mt_req`.
