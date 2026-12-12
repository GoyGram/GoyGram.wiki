# Bot API calls

Configure `GoyGram(bot_token=...)` to use Telegram's HTTP Bot API. A generated method uses the endpoint's keyword names and returns the API's unwrapped `result`:

```python
sent = await app.send_message(chat_id=chat_id, text="Hello")
await app.delete_message(chat_id=chat_id, message_id=sent["message_id"])
```

The Telegram endpoint `sendMessage` is available as either `send_message` or `sendMessage` in Python. Both have generated typing. Its returned value is a normal dictionary, not a model object; use `result["message_id"]` rather than attribute access. Other endpoints can return a list or a scalar.

## Pick a normal method, a helper or an exact endpoint

- `app.send_message(chat_id=..., text=...)` is a direct Bot API method.
- `app.send_msg(chat, "Hi", via="api")` is a transport-aware helper. Options such as `via=` and chat prefixes such as `"bot:123"` are helper features, not Telegram parameter values.
- `app.bot_req("sendMessage", chat_id=..., text=...)` resolves a runtime endpoint name. Use it for names not yet in your stub snapshot or to bypass a helper name collision, such as `get_chat` versus the exact `getChat` endpoint.

The typed shortcuts are grouped by Bot API category in the generated stubs. The raw `bot_req` method stays general; see [Method names and typing](https://github.com/GoyGram/GoyGram/wiki/Method-Names-and-Typing).

## Requests and errors

Use `GoyGram(bot_token=..., dev_validate=True)` during development if you want GoyGram to check parameters of known Bot API methods before HTTP. It is off by default and does not reject unknown endpoints merely because the local schema hasn't seen them. It does not replace the server's validation.

Handle failures according to what your application can do about them. `BotAPIBadRequestError` means the request needs correction; `BotAPIUnauthorizedError` means the credentials need attention. `BotAPIForbiddenError` and `BotAPINotFoundError` distinguish those HTTP/API outcomes without matching error text. The Bot API error base is `BotAPIError`. Rate limiting uses `FloodWaitError` with its `seconds` value. Avoid printing the entire request or token.

For endpoint fields and capabilities, use [Telegram's Bot API reference](https://core.telegram.org/bots/api). For polling, webhooks and proxy configuration, see [Configuration and transports](https://github.com/GoyGram/GoyGram/wiki/Configuration-and-Transports).
