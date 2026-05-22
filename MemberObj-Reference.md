# MemberObj Reference

`MemberObj` представляет события изменения статуса участника чата/канала — `chat_member` и `my_chat_member` из Bot API.

## Структура

```python
class MemberObj:
    __slots__ = ("src", "raw", "app", "chat_id", "from_id", "user_id", "old", "new", "kind")

    def __init__(self, src: str, raw: dict[str, Any], app: Any) -> None:
        self.src = src
        self.raw = raw
        self.app = app
        self.chat_id = raw.get("chat_id")
        self.from_id = raw.get("from_id")
        self.user_id = raw.get("user_id")
        self.old = raw.get("old_status")
        self.new = raw.get("new_status")
        self.kind = raw.get("kind", "member")
```

## Поля

| Поле | Источник | Описание |
|------|----------|----------|
| `chat_id` | `chat.id` | ID чата/канала |
| `from_id` | `from.id` | Кто инициировал изменение |
| `user_id` | `new_chat_member.user.id` | Затронутый пользователь |
| `old` | `old_chat_member.status` | Предыдущий статус |
| `new` | `new_chat_member.status` | Новый статус |
| `kind` | — | `"member"` |

## Нормализация из Bot API

В `BotNet.norm()` обновления `chat_member` и `my_chat_member` преобразуются в унифицированный формат:

```python
mem = upd.get("chat_member") or upd.get("my_chat_member")
if isinstance(mem, dict):
    chat = mem.get("chat") or {}
    usr = mem.get("from") or {}
    old = mem.get("old_chat_member") or {}
    new = mem.get("new_chat_member") or {}
    target = new.get("user") or old.get("user") or {}
    return {
        "kind": "member",
        "src": "bot",
        "chat_id": chat.get("id"),
        "from_id": usr.get("id"),
        "user_id": target.get("id"),
        "old_status": old.get("status"),
        "new_status": new.get("status"),
        ...
    }
```

## on_member() хендлер

```python
app = GoyGram(bot_token="...")

@app.on_member
async def handle_member(mem: MemberObj):
    if mem.new == "kicked" and mem.old == "member":
        await app.send_msg(mem.chat_id, f"Пользователь {mem.user_id} удалён")
    elif mem.new == "administrator":
        await app.send_msg(mem.chat_id, f"Новый админ: {mem.user_id}")
```
