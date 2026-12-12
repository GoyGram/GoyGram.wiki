---
title: Upgrading GoyGram
---

# Upgrading GoyGram

Use CPython 3.13 or newer. Upgrade the environment that starts the actual application, then run its tests before changing the production pin:

```bash
python -m pip install --upgrade goygram
```

## Upgrade checklist

1. Use the typed Python names such as `send_message` for Bot API and `mt_users_get_full_user` for MTProto, or their supported camelCase aliases. If a name is computed at runtime, use the official wire name with `bot_req` or `mt_req`. A convenience helper such as `get_chat` is not the same as the exact `getChat` endpoint. See [Method names and typing](https://github.com/GoyGram/GoyGram/wiki/Method-Names-and-Typing).
2. Update any code that passes already-rendered HTML into a formatter. Regular strings are escaped; use `html.raw` only for markup you already trust. Use `html.join` to combine formatted pieces.
3. Check webhook shutdown. Registration is preserved by default; deletion on shutdown requires `webhook_delete_on_close=True`. Starting polling clears the webhook.
4. Keep your state backend open while the client runs, and use the async FSM API with persistent storage. A custom store implements atomic state merge. See [Storage and interactive flows](https://github.com/GoyGram/GoyGram/wiki/Storage-and-Interactive-Flows).
5. Reuse the correct MTProto session and keep your vault key separate. Test raw TL calls against the target Telegram layer and the account's permissions.

Prefer the public client, event objects and documented storage interface over private transport state. If an import breaks, consult [Project modules and public API](https://github.com/GoyGram/GoyGram/wiki/Project-Modules-and-Public-API) before choosing a replacement.
