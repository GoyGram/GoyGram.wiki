# Transport Interfaces

GoyGram абстрагирует два транспорта через унифицированные интерфейсы: **BotNet** (Bot API) и **MTNet** (MTProto).

## BotNet

Bot API транспорт — long polling через HTTP.

```python
class BotNet:
    async def send_msg(self, chat_id, text, reply_to=None, kbd=None, topic_id=None, ...):
        data = {"chat_id": chat_id, "text": text, ...}
        if reply_to:
            data["reply_parameters"] = {"message_id": reply_to}
        if kbd:
            data["reply_markup"] = kbd.to_dict() if hasattr(kbd, "to_dict") else kbd
        return await self.req("sendMessage", data)

    async def del_msg(self, chat_id, msg_id) -> bool:
        res = await self.req("deleteMessage", {"chat_id": chat_id, "message_id": msg_id})
        return bool(res)
```

Методы: `send_msg()`, `del_msg()`, `call()`, `spin()`, `req()`.

## MTNet

MTProto транспорт — TCP соединение с шифрованием AES-IGE.

```python
class MTNet:
    async def send_msg(self, chat_id, text, **kw):
        payload = {"chat_id": chat_id, "text": text}
        payload.update({k: v for k, v in kw.items() if v is not None})
        return await self.call('send_msg', **payload)

    async def del_msg(self, chat_id, msg_id):
        return await self.call('del_msg', chat_id=chat_id, msg_id=msg_id)
```

Методы: `send_msg()`, `del_msg()`, `call()`, `spin()`, `send()`, `_rpc_call()`.

## GoyGram.send_msg — унифицированная отправка

`AppCore.send_msg()` маршрутизирует сообщение через `via()`:

```python
async def send_msg(self, chat_id, text, reply_to=None, kbd=None, via=None, **kw):
    way = self.via(chat_id, via)  # "bot" или "mt"
    dst = self.raw_chat(chat_id)  # извлечение чистого ID
    if way == "bot":
        return await self.bot.send_msg(dst, text, ...)
    return await self.mt.send_msg(dst, text, ...)
```

## via()

Определяет транспорт по префиксу chat_id или явному параметру:

```python
def via(self, chat_id, via=None):
    if via in {"bot", "mt"}:
        return via
    if isinstance(chat_id, str):
        if chat_id.startswith("bot:"): return "bot"
        if chat_id.startswith("mt:"):  return "mt"
    if self.bot is not None: return "bot"
    if self.mt is not None:  return "mt"
    raise RuntimeError("no transport configured")
```

Префиксы chat_id: `bot:123456789` → Bot API, `mt:123456789` → MTProto.

## Transport-agnostic reply

`MsgObj.reply()` и `CbObj.edit()` автоматически используют правильный транспорт через `src`:

```python
# MsgObj.reply()
async def reply(self, txt, kbd=None, via=None, **kw):
    return await self.app.send_msg(self.chat_id, txt,
                                   reply_to=self.id, kbd=kbd,
                                   via=self.src, **kw)
```

`self.src` сохраняется при создании объекта из транспорта (`"bot"` или `"mt"`), и reply автоматически идёт через тот же канал.
