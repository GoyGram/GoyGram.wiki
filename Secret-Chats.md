# Secret chats

Secret chats in GoyGram 2.0 use **an MTProto user session**, not a bot token. They are separate from regular Telegram chats: a secret-chat ID is not a user ID, and secret messages have random IDs rather than ordinary message IDs.

## Request, accept and verify

Start the client with `await app.run()` and register its handlers before startup. Call `await app.start_secret_chat(user)` from your application after startup. It returns a dictionary with `chat_id`; the other participant must accept before you can send. On the receiving side, only accept when your application has explicit approval from the user.

```python
async def request_secret_chat(app, user):
    pending = await app.start_secret_chat(user)
    return pending["chat_id"]


async def accept_approved_request(app, secret_chat_id):
    return await app.accept_secret_chat(secret_chat_id)
```

Use `@app.on_secret_request` to show an incoming request to the operator; `event.chat_id` identifies the request and `event.get("peer_id")` identifies its sender. On the initiating side, `@app.on_secret_update` with `event.get("action") == "ready"` signals completion. Read the current state with `app.get_secret_chat(chat_id)` or list local chats with `app.secret_chats()`. Once ready, exchange and compare the fingerprint over a separate trusted channel before sending sensitive content. `app.secret_fingerprint(chat_id)` returns `key_fingerprint`, `bytes`, `sha1_hex` and `sha256_hex`.

## Send and receive

```python
from pathlib import Path


async def share_report(app, chat_id):
    await app.send_secret(chat_id, "<b>Report ready</b>", parse_mode="HTML")
    await app.send_secret_file(chat_id, Path("report.pdf"), caption="Quarterly report")
```

- `send_secret(chat_id, text, *, parse_mode, entities, media, ttl, reply_to_random_id, silent, via_bot_name, grouped_id)`: sends text or a supplied secret-media object. Optional parameters can be omitted. For a reply, use the incoming secret message's `random_id`, not its sender's ID.
- `send_secret_file(chat_id, source, *, caption, parse_mode, media_type, mime_type, file_name, thumb, thumb_w, thumb_h, w, h, duration, ttl, reply_to_random_id, silent, part_size, progress)`: accepts a local path or bytes-like content and returns the upload/send result. Pass a path for chunked disk input.
- `download_secret_file(file_info, key, iv, size, destination=None, *, limit=524288, progress=None)`: pass the encrypted-file descriptor, content key, IV and original byte length from the received message's media metadata. It returns decrypted bytes when no destination is given, or a `Path` when writing to disk. Treat keys and decrypted data as sensitive.
- `@app.on_secret_message` is separate from `@app.on_msg`. Use `event.get("text")`, `event.get("random_id")` and the event's raw fields as needed. Do not log the full payload.


```python
async def save_secret_attachment(app, event, destination):
    file_info = event.get("file")
    media = event.get("media")
    if not file_info or not media or not {"key", "iv", "size"} <= media.keys():
        return None
    return await app.download_secret_file(
        file_info, media["key"], media["iv"], media["size"], destination
    )
```

## Read receipts, deletion and retention

| API | Effect |
| --- | --- |
| `await app.set_secret_ttl(chat_id, seconds)` | Sends a chat TTL change in seconds; it does not erase your own logs or backups. |
| `await app.read_secret(chat_id, max_date, random_ids=[...])` | Marks history read through a Unix timestamp; optional random IDs send message-level acknowledgments. |
| `await app.send_secret_typing(chat_id, typing=True)` | Sets or clears the typing indicator. |
| `await app.delete_secret_messages(chat_id, random_ids)` | Sends a delete action for the supplied secret message IDs. |
| `await app.flush_secret_history(chat_id)` | Sends a clear-history action. |
| `await app.discard_secret_chat(chat_id, delete_history=False)` | Ends this secret chat; explicitly choose whether to request history removal. |

Register `@app.on_secret_read` for receipts and `@app.on_secret_screenshot` for screenshot notifications received from the other client. `@app.on_secret_update` receives changes such as TTL, typing, deletion and closure. Notifications are not a guarantee of screenshot prevention or deletion on another device.

Persistent sessions keep encrypted secret-chat state in a separate `.secret` file. Back it up with the vault, preserve the session name and vault key, and shut down the app cleanly before taking the backup. Exporting a session string does not include that file. See [Sessions and authentication](https://github.com/GoyGram/GoyGram/wiki/Sessions-and-Authentication).
