# Method names and typing

A GoyGram client exposes three kinds of calls. Choose by the behavior you need, not by which spelling is shortest.

| Call style | Example | What it does |
| --- | --- | --- |
| Convenience helper | `await app.send_msg(chat, "Hi", via="mtproto")` | Picks or overrides a configured transport and adapts the payload for it. |
| Bot API method | `await app.send_message(chat_id=chat, text="Hi")` | Calls one Bot API endpoint with its Telegram fields. |
| MTProto method | `await app.mt_users_get_full_user(id={"_": "inputUserSelf"})` | Calls one TL function through the MTProto session. |

## Names to use in new code

Write generated method names in snake case. Bot API `sendMessage` becomes `send_message`. MTProto `users.getFullUser` becomes `mt_users_get_full_user`: add `mt_`, keep the namespace, and put an underscore between words. Do not change the keyword names published by Telegram or the TL constructor name inside a dictionary.

The generated stubs describe known argument names, types and replies for editors and static checkers. They are not runtime wrappers. Calling a known method still follows dynamic dispatch, and the supported shapes on the server can move ahead of the stubs in an installed package. Annotations do not turn replies into model instances.

### Name collisions

Some snake-case names already belong to a convenience helper. That helper keeps its own behavior. For example, `app.get_me()` returns the helper's account lookup; `app.get_chat(chat, via="api")` is a helper with routing and caching. If you specifically need the Bot API endpoint, select it explicitly:

```python
identity = await app.bot_req("getMe")
chat_info = await app.bot_req("getChat", chat_id=chat_id)
```

### Dynamic names

Use `bot_req(name, **fields)` or `mt_req(name, **fields)` when the method name comes from configuration or is newer than your stubs. Pass the official Bot API name or dotted TL name:

```python
name = "users.getFullUser"
reply = await app.mt_req(name, id={"_": "inputUserSelf"})
```

## Results and validation

Bot API methods return the unwrapped `result` (a dictionary, list, scalar or boolean as defined by that endpoint). MTProto returns an envelope; inspect `reply["result"]` and, for a constructor dictionary, its `"_"` discriminator. Avoid relying on fields a union variant does not guarantee.

Editor type checks do not validate a running request. `dev_validate=True` is a separate opt-in Bot API parameter check for known methods. The server still validates requests, permissions, and account capabilities. Read [Bot API calls](https://github.com/GoyGram/GoyGram/wiki/Bot-API-Calls) and [MTProto calls](https://github.com/GoyGram/GoyGram/wiki/MTProto-Calls) for the portions each transport owns.
