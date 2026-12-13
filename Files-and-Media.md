# Files and Media

Use GoyGram's helpers to choose a transport and prepare uploads:

```python
from pathlib import Path

await app.send_doc(chat_id, Path("report.pdf"), caption="Report", via="api")
await app.send_photo(chat_id, Path("preview.jpg"), via="mtproto")
```

A `Path` means a local file. For a Bot API file that Telegram already knows, pass its `file_id` or a URL where Telegram supports URLs for the chosen method:

```python
await app.send_doc(chat_id, file_id, caption="Stored report", via="api")
await app.sendDocument(chat_id=chat_id, document=file_id)
```

The second call is the direct Bot API endpoint. It uses Telegram's `document=` argument and no `via=`. If you're working with bytes instead of a local path, pass a real filename with the upload helper:

```python
await app.send_media(chat_id, report_bytes, "document", file_name="report.pdf", via="api")
```

## Downloading

Pass the source message and an explicit destination to download its media. The required destination can be a temporary file when the result is not meant to be kept.

```python
await app.download_media(msg, "attachment.bin")
```

For a Bot API `file_id`, `await app.download_file(file_id)` returns bytes; `await app.download_file(file_id, "attachment.bin")` writes a file. On MTProto, expired file references can be refreshed when GoyGram has sufficient information about the source message and retries the download.

## Forwarding and copying

Use a helper when the same code can send over both transports:

```python
await app.forward_msg(msg.chat_id, msg.id, to=destination_chat, via="api")
await app.copy_msg(msg.chat_id, msg.id, to=destination_chat, via="api")
```

See [Sugar API helpers](https://github.com/GoyGram/GoyGram/wiki/Sugar-API) for albums and other media types, and [MTProto calls](https://github.com/GoyGram/GoyGram/wiki/MTProto-Calls) if you need a raw media constructor.

## New in 2.0

For parallel transfers see [Native networking](https://github.com/GoyGram/GoyGram/wiki/Native-Networking). Encrypted files in a secret chat use the separate [secret-chat API](https://github.com/GoyGram/GoyGram/wiki/Secret-Chats).
