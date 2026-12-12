# Bot API Calls

Configure `GoyGram(bot_token=...)` to enable Bot API methods. The ordinary dynamic calls use Telegram's keyword names and return the unwrapped `result` on success:

```python
sent = await app.send_message(chat_id=chat_id, text="Hello")
await app.delete_message(chat_id=chat_id, message_id=sent["message_id"])
```

Official lower camel case also works: `app.sendMessage(...)` calls the same endpoint. When a snake-case name is already a GoyGram convenience helper, the official name is the unambiguous way to call that endpoint. For example, `app.getChat(chat_id=chat_id)` is Bot API only, while `app.get_chat(chat_id, via="api")` is a convenience helper with caching and routing.

## Choosing the transport

`send_message(...)` is a Bot API method. The separate helper `send_msg(chat_id, text, via="api")` accepts a transport override; the direct Bot API method does not. Prefixes such as `"bot:123"` work with the routing helpers, not as Telegram chat IDs in direct calls.

For development, `GoyGram(bot_token=..., dev_validate=True)` validates parameters of known Bot API methods before sending a request. This is separate from editor type checking, and it is off by default.

See the [Telegram Bot API reference](https://core.telegram.org/bots/api) for endpoint parameters and [Configuration and transports](https://github.com/GoyGram/GoyGram/wiki/Configuration-and-Transports) for hybrid routing.
