# Client – Full Reference

The `GoyGram` class (and its internal `AppCore`) provides the complete public API. This page documents every method, property, and hook available.

## Constructor

```python
GoyGram(
    bot_token: str | None = None,        # Bot API token
    mt_host: str | None = None,          # MTProto host override
    mt_port: int | None = None,          # MTProto port override
    mt_key: bytes | None = None,         # Pre-existing MTProto key
    mt_iv: bytes | None = None,          # Pre-existing MTProto IV
    bot_timeout: int = 25,               # getUpdates timeout
    bot_base: str = "https://api.telegram.org",  # Bot API base URL
    bus_max: int = 0,                    # Event queue max size (0=unlimited)
    api_id: int | str | None = None,     # MTProto API ID
    api_hash: str | None = None,         # MTProto API hash
    session_name: str = "default",       # Vault file name
    proxy: str | None = None,            # SOCKS5/HTTP proxy URL
    app_name: str | None = None,         # App name for MTProto
    app_version: str | None = None,      # App version for MTProto
    system_version: str | None = None,   # OS version for MTProto
    system_lang_code: str = "en",        # System language
    lang_pack: str = "",                 # Language pack
    lang_code: str = "en",               # User language
)
```

## Handler Decorators

### `on_msg(fn=None, filt=None)`

Register a message handler. If `filt` is provided, only matching messages trigger the handler.

```python
@app.on_msg()
async def all_msgs(msg): ...

@app.on_msg(filt=filters.text)
async def text_only(msg): ...

@app.on_msg(filt=filters.text & ~filters.me)
async def text_not_me(msg): ...
```

### `on_cb(fn)`

Register a callback query handler.

```python
@app.on_cb()
async def callback_handler(cb):
    await cb.answer("Got it!")
    await cb.edit("Updated text")
```

### `on_cmd(*names)`

Register a command handler. Matches the first word of the message (case-insensitive).

```python
@app.on_cmd("/start")
async def start(msg): ...

@app.on_cmd(".ping", ".pong")
async def ping(msg): ...
```

### `on_poll(fn)`

Register a poll event handler.

```python
@app.on_poll()
async def poll_handler(poll):
    print(f"Poll '{poll.question}' closed={poll.closed}")
```

### `on_member(fn)`

Register a chat member update handler (joins, leaves, promotions, bans).

```python
@app.on_member()
async def member_handler(member):
    print(f"User {member.user_id} went from {member.old} to {member.new}")
```

## Core Messaging Methods

### `send_msg(chat_id, text, ...)`

Send a message. Automatically routes via the correct transport.

```python
await app.send_msg(chat_id, "Hello")
await app.send_msg(chat_id, "Reply", reply_to=msg_id)
await app.send_msg(chat_id, "With keyboard", kbd=my_kbd)
await app.send_msg(chat_id, "In topic", topic_id=thread_id)
await app.send_msg("bot:123456", "Force bot transport", via="bot")
await app.send_msg("mt:123456", "Force mt transport", via="mt")
```

### `send_photo(chat_id, photo, caption=None, kbd=None, via=None)`

Send a photo. Photo can be a URL, file path, or bytes.

### `send_doc(chat_id, document, caption=None, kbd=None, via=None)`

Send a document. Document can be a URL, file path, bytes, or `(filename, data)` tuple.

### `send_media_group(chat_id, media, via=None)`

Send a media group (album).

### `edit_text(chat_id, msg_id, text, kbd=None, via=None)`

Edit a message. Bot API only.

### `del_msg(chat_id, msg_id, via=None)`

Delete a message. Works on both transports.

### `answer_cb(cb_id, text=None, alert=False, url=None, cache_time=0)`

Answer a callback query. Shows a popup or toast.

## Chat Management Methods

- `get_chat(chat_id)` — Get chat info (Bot API)
- `get_admins(chat_id, via=None)` — Get chat administrators
- `get_owner(chat_id, via=None)` — Get chat creator/owner
- `get_chat_full(chat_id, via=None)` — Get full chat info
- `ban_chat_member(chat_id, user_id)` — Ban a member
- `unban_chat_member(chat_id, user_id)` — Unban a member
- `promote_chat_member(chat_id, user_id)` — Promote to admin
- `leave_chat(chat_id)` — Leave a chat

## Forum Topic Methods

Full forum topic management, both transports:
- `create_topic(chat_id, name, icon_color=None)`
- `edit_topic(chat_id, topic_id, name=None, icon_custom_emoji_id=None)`
- `close_topic(chat_id, topic_id)` / `reopen_topic(chat_id, topic_id)`
- `delete_topic(chat_id, topic_id)`
- `unpin_all_topic_msgs(chat_id, topic_id)`
- `edit_general_topic(chat_id, name)` / `close_general_topic(chat_id)` / `reopen_general_topic(chat_id)`
- `hide_general_topic(chat_id)` / `unhide_general_topic(chat_id)`

## Webhook Methods

- `set_webhook(url, **kw)` — Set webhook URL
- `delete_webhook(drop_pending_updates=False)` — Delete webhook
- `get_webhook_info()` — Get webhook status

## Formatting Helpers

```python
app.html("<b>bold</b> <i>italic</i>")  # → {"text": "...", "parse_mode": "HTML"}
app.md("**bold** *italic*")            # → {"text": "...", "parse_mode": "MarkdownV2"}
```

## Transport Methods

### `bot_req(method, **kw)`

Direct Bot API call. CamelCase method name.

```python
await app.bot_req("sendMessage", chat_id=..., text=...)
```

### `mt_req(action, **kw)`

Direct MTProto call. Snake_case action name.

```python
await app.mt_req("get_dialogs", limit=50)
```

## Static Wrapper Methods

These are generated at import time on both `AppCore` and `GoyGram`:

**Bot API wrappers** (36 methods): `ban_chat_member`, `unban_chat_member`, `restrict_chat_member`, `promote_chat_member`, `set_chat_administrator_custom_title`, `ban_chat_sender_chat`, `unban_chat_sender_chat`, `set_chat_permissions`, `export_chat_invite_link`, `create_chat_invite_link`, `edit_chat_invite_link`, `revoke_chat_invite_link`, `approve_chat_join_request`, `decline_chat_join_request`, `set_chat_photo`, `delete_chat_photo`, `set_chat_title`, `set_chat_description`, `pin_chat_message`, `unpin_chat_message`, `unpin_all_chat_messages`, `leave_chat`, `get_chat`, `get_chat_member`, `set_chat_sticker_set`, `delete_chat_sticker_set`, `get_forum_topic_icon_stickers`, `answer_inline_query`, `answer_web_app_query`, `set_my_commands`, `delete_my_commands`, `get_my_commands`, `send_poll`, `stop_poll`, `send_dice`, `send_venue`, `send_contact`, `send_location`

**MTProto wrappers** (35 methods, prefixed `mt_`): `get_me`, `resolve_peer`, `get_dialogs`, `get_history`, `get_messages`, `send_reaction`, `forward_messages`, `copy_messages`, `pin_message`, `unpin_message`, `read_history`, `delete_history`, `get_participants`, `get_full_user`, `get_full_chat`, `get_full_channel`, `join_channel`, `leave_channel`, `edit_admin`, `invite_to_channel`, `kick_participant`, `ban_participant`, `unban_participant`, `mute_participant`, `unmute_participant`, `create_group`, `create_channel`, `edit_title`, `edit_about`, `set_photo`, `delete_photo`, `get_pinned_message`, `search_messages`, `search_global`, `send_typing`, `upload_file`, `download_file`, `save_draft`, `clear_draft`, `mark_read`, `mark_unread`

## Lifecycle Methods

### `run()`

Start the application. Blocks until stopped.

```python
asyncio.run(app.run())
```

### `stop()`

Signal shutdown. Sets `stop_ev`.

```python
app.stop()
```

### `close()`

Gracefully shut down all transports and the dispatcher.

## Introspection

### `help()`

Print a developer overview to console.

```python
app.help()
```

### `dir(app)`

Shows available methods including dynamic entries.

### Properties

- `app.core` — Access the underlying `AppCore`
- `app.core.self_id` — Current account's user ID
- `app.core.api_id` — API ID
- `app.core.stop_ev` — `asyncio.Event` for shutdown signaling
