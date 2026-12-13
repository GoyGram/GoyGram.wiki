# Method names and typing

A GoyGram client exposes three kinds of calls. Choose by the behavior you need, not by which spelling is shortest.

| Call style | Example | What it does |
| --- | --- | --- |
| Convenience helper | `await app.send_msg(chat, "Hi", via="mtproto")` | Picks or overrides a configured transport and adapts the payload for it. |
| Bot API method | `await app.send_message(chat_id=chat, text="Hi")` | Calls one Bot API endpoint with its Telegram fields. |
| MTProto method | `await app.mt_users_get_full_user(id={"_": "inputUserSelf"})` | Calls one TL function through the MTProto session. |

## Two typed spellings

Use either the Python snake-case spelling or a camelCase alias supported by the runtime. For Bot API, `app.send_message` and `app.sendMessage` both call `sendMessage`. For MTProto, `app.mt_users_get_full_user` and `app.mt_users_getFullUser` both call `users.getFullUser`. They describe the same arguments and result in the editor. Keep the keyword names published by Telegram and the TL constructor name inside a dictionary unchanged.

The generated stubs group MTProto methods by TL namespace and Bot API methods by category. They describe known argument names, types and replies for editors and static checkers. They are not runtime wrappers. Calling a known method still follows dynamic dispatch, and the supported shapes on the server can move ahead of the stubs in an installed package. Annotations do not turn replies into model instances.

### Name collisions

Some snake-case names already belong to a convenience helper. That helper keeps its own behavior. For example, `app.get_me()` returns the helper's account lookup; `app.get_chat(chat, via="api")` is a helper with routing and caching. If you specifically need the Bot API endpoint, select it explicitly:

```python
identity = await app.bot_req("getMe")
chat_info = await app.bot_req("getChat", chat_id=chat_id)
```

### Dynamic names

Use `bot_req(name, **fields)` or `mt_req(name, **fields)` when the method name comes from configuration or is newer than your stubs. These escape hatches have general signatures, not one overload per endpoint. Pass the official Bot API name or dotted TL name:

```python
name = "users.getFullUser"
reply = await app.mt_req(name, id={"_": "inputUserSelf"})
```

## Results and validation

Bot API methods return the unwrapped `result` (a dictionary, list, scalar or boolean as defined by that endpoint). MTProto returns an envelope; inspect `reply["result"]` and, for a constructor dictionary, its `"_"` discriminator. Avoid relying on fields a union variant does not guarantee.

Editor type checks do not validate a running request. `dev_validate=True` is a separate opt-in Bot API parameter check for known methods. The server still validates requests, permissions, and account capabilities. Read [Bot API calls](https://github.com/GoyGram/GoyGram/wiki/Bot-API-Calls) and [MTProto calls](https://github.com/GoyGram/GoyGram/wiki/MTProto-Calls) for the portions each transport owns.

## Regenerate stubs and descriptions

Stub generation is a developer command, not part of importing or running the client. To refresh detailed MTProto method descriptions into a separate output directory:

```bash
python -m goygram.stubgen --out ./typing-snapshot --fetch-docs
```

GoyGram 2.0.0 ships with generated stubs. Run this command only if you want to refresh them or generate your own snapshot.

By default, an online generation run uses `official-method-docs.json` from [fedorabakumets/mtproto-swagger](https://github.com/fedorabakumets/mtproto-swagger), a third-party snapshot compiled from Telegram's official documentation. With `--fetch-docs`, the generator also requests missing [method](https://core.telegram.org/methods) and [constructor](https://core.telegram.org/constructors) descriptions directly from Telegram, within a per-run budget. Coverage is best effort: unavailable descriptions do not stop type generation. The default cache file is `~/.goygram/cache/mtproto-method-docs-v1.json`; `--docs-cache` changes its containing directory.

Bot API descriptions come from the [Bot API spec JSON](https://github.com/PaulSonOfLars/telegram-bot-api-spec), not from a separate scrape by GoyGram. Use `--offline` for a no-network regeneration: pass a local `--bot-api-json`, and pass both `--api-tl` and `--mtproto-tl` or make both TL inputs available in the schema cache before running. Descriptions already in the local cache can still be included.

In the 2.0.0 wheel, the new call and secret-chat decorators are declared on the client; several operation wrappers are resolved at runtime and are not listed as concrete methods in `client.pyi`. The examples in the new guides use the supported runtime names.
