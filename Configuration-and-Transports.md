# Configuration and Transports

## Start with one transport

- Supply `bot_token` for a normal Bot API bot.
- Supply `api_id` and `api_hash` for MTProto. Keep the same `session_name` across restarts, or pass a `Session` explicitly.
- Supply both sets of credentials to keep both outgoing APIs available. Without an existing user session, the token authorizes the bot over MTProto too.

See the [Bot API quick start](https://github.com/GoyGram/GoyGram/wiki/Quick-Start-Bot-API) and [MTProto quick start](https://github.com/GoyGram/GoyGram/wiki/Quick-Start-MTProto-Userbot) for runnable examples.

## Bot API

- `bot_timeout` controls long polling. Leave `bot_base` at its default unless you use a compatible Bot API endpoint.
- `bot_trust_env=True` lets the HTTP client honor proxy and credential environment settings. Set it to `False` only when direct connections are intentional.
- `bot_offset_path` overrides the per-token offset file under `~/.goygram/offsets/`.
- `dev_validate=True` checks known Bot API method arguments locally. It is off by default.

Set `webhook_url` for webhook mode. Use `webhook_host`, `webhook_port`, `webhook_path`, and `webhook_secret_token` to configure the listener and secret. `webhook_max_body` limits the body size. `webhook_drop_pending_updates` defaults to `False`. Shutdown leaves the registration intact unless `webhook_delete_on_close=True`. Switching the same token to polling clears the webhook but preserves pending updates.

## MTProto

Without an explicit `mt_host` and `mt_port`, GoyGram discovers a Telegram data center and has a fallback endpoint. `proxy` is for the MTProto connection. `device_model`, `system_version`, `app_version`, `system_lang_code`, `lang_pack`, and `lang_code` configure the client identity.

The MTProto client loads the current TL schema during construction. An empty cache can require network access. Start once online or provision `api.tl`, `mtproto.tl`, and `schema.layer` under `~/.goygram/cache/`, then set `offline_schema=True` to skip refresh for this client. This is not an offline Telegram mode, does not turn off data-center discovery, and does not stop another online client in the same process from refreshing the shared schema.

MTProto persists update cursors under `~/.goygram/cursors/` and requests missing updates when it can recover a gap. See [Sessions and authentication](https://github.com/GoyGram/GoyGram/wiki/Sessions-and-Authentication) before moving a vault to another host.

## Sending over one API, receiving over another

`default_transport` controls outgoing **helpers** when you do not override the route. `"auto"` selects Bot API if configured and MTProto otherwise. Direct method names are not switched by that setting:

```python
await app.send_message(chat_id=123456, text="Bot API")
await app.send_msg("me", "MTProto", via="mtproto")
```

Helpers accept `via="api"` or `via="mtproto"`, and also support `bot:` / `mt:` chat prefixes. An explicit `via=` wins. Use a task-local block when you need several calls on one route:

```python
async with app.using("mtproto"):
    await app.send_msg("me", "Inside this block, helpers prefer MTProto")
```

`app.use_api()`, `app.use_mt()`, and `app.switch(...)` change the default directly; they are not context managers. `app.via(chat_id)` returns `"bot"` or `"mt"` for that helper route.

For **update intake**, `intake="auto"` uses the only configured transport when there is one. In a hybrid client it uses MTProto updates for a bot session and both sources for a user session with a separate Bot API token. `intake="dual"` enables both and suppresses recognized duplicate events; it does not guarantee cross-transport ordering. Choose a Bot API-only client (no MTProto credentials or endpoint) if you want Bot API-only intake.

## Dispatcher

`dispatch_workers=1` keeps handler processing serial by default. For a service that needs concurrent processing, choose the worker count deliberately and set `dispatch_max_pending` to bound queued work. Keep blocking operations off the event loop.

## New in 2.0

Proxy support, URI formats, route selection and file transfer tuning: [Native MTProto networking](https://github.com/GoyGram/GoyGram/wiki/Native-Networking).
