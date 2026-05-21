# Transport Selection Logic

When you call `app.send_msg(chat_id, text)`, GoyGram needs to decide which transport to use. This decision happens in `AppCore.via()` and is influenced by chat ID prefixes, explicit `via` parameter, and available transports.

## The `via()` Method

```python
def via(self, chat_id: int | str, via: str | None = None) -> str:
    # 1. Explicit override
    if via in {"bot", "mt"}:
        if via == "bot" and self.bot is None:
            raise RuntimeError("bot net is not configured")
        if via == "mt" and self.mt is None:
            raise RuntimeError("mt net is not configured")
        return via

    # 2. Chat ID prefix inference
    if isinstance(chat_id, str) and chat_id.startswith("bot:"):
        if self.bot is None:
            raise RuntimeError("bot net is not configured")
        return "bot"

    if isinstance(chat_id, str) and chat_id.startswith("mt:"):
        if self.mt is None:
            raise RuntimeError("mt net is not configured")
        return "mt"

    # 3. Default: first available
    if self.bot is not None:
        return "bot"
    if self.mt is not None:
        return "mt"

    raise RuntimeError("no transport configured")
```

## Decision Priority

1. **Explicit `via=` parameter** — takes absolute precedence
2. **Chat ID prefix** (`"bot:"` or `"mt:"`) — explicit per-message routing
3. **Default fallback** — Bot API first, then MTProto

## Chat ID Prefix Stripping

The `raw_chat()` method strips prefixes before sending to the transport:

```python
def raw_chat(self, chat_id: int | str) -> int | str:
    if isinstance(chat_id, str) and ":" in chat_id:
        pfx, raw = chat_id.split(":", 1)
        if pfx in {"bot", "mt"}:
            if raw.lstrip("-").isdigit():
                return int(raw)
            return raw
    return chat_id
```

So `"bot:123456789"` becomes `123456789` when actually sent to the Bot API.

## Transport-Aware Message Sending

The full `send_msg` flow:

```python
async def send_msg(self, chat_id, text, reply_to=None, kbd=None,
                   topic_id=None, media=None, link_options=None,
                   link_preview_options=None, via=None, **kw):
    # Step 1: Determine transport
    way = self.via(chat_id, via)  # "bot" or "mt"

    # Step 2: Strip prefix
    dst = self.raw_chat(chat_id)

    # Step 3: Normalize parameters per transport
    opts = link_preview_options or link_options

    if way == "bot":
        # Use BotAPI wrapper if available, else raw bot_req
        data = dict(kw)
        if reply_to is not None:
            data["reply_parameters"] = {"message_id": reply_to}
        if kbd is not None:
            data["reply_markup"] = kbd.to_dict() if hasattr(kbd, "to_dict") else kbd
        if topic_id is not None:
            data["message_thread_id"] = topic_id
        if media is not None:
            data["media"] = media
        if opts is not None:
            data["link_preview_options"] = opts.to_dict() if hasattr(opts, "to_dict") else opts
        # ... route to bot
    else:
        # MTProto path
        data = dict(kw)
        if reply_to is not None:
            data["reply_to"] = reply_to
        if kbd is not None:
            data["kbd"] = kbd
        # ... route to mt
```

## Parameter Naming Differences

Bot API and MTProto use different parameter names for the same concepts:

| Concept | Bot API | MTProto |
|---------|---------|---------|
| Reply target | `reply_parameters` / `{"message_id": ...}` | `reply_to` |
| Keyboard | `reply_markup` | `kbd` |
| Topic | `message_thread_id` | `topic_id` |
| Link preview | `link_preview_options` | `link_options` |

The `AppCore.send_msg` normalizes these — you pass the same `kbd` object and it's wrapped in the right field name per transport.

## Transport Selection in Replies

When a handler replies to a message, the `MsgObj.reply()` method uses the message's source:

```python
async def reply(self, txt, kbd=None, topic_id=None, link_options=None, **kw):
    return await self.app.send_msg(
        self.chat_id, txt,
        reply_to=self.id,
        kbd=kbd, topic_id=topic_id,
        via=self.src,    # ← uses the event source as transport
        link_options=link_options, **kw
    )
```

So if a message came via Bot API, the reply goes back via Bot API. If via MTProto, reply via MTProto. This is **automatic** — you don't control it, and in most cases you shouldn't need to.
