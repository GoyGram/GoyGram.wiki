# MTProto Calls

Prefer a documented helper for common work:

```python
await app.send_msg("me", "Hello from Saved Messages", via="mtproto")

async for message in app.iter_history("me", limit=10, via="mtproto"):
    print(message.get("id"))
```

The helper above uses the signed-in user account. If you need exactly what Telegram defines, use the dynamic MTProto method with its `mt_` prefix and current TL argument names:

```python
reply = await app.mt_messages_get_history(
    peer={"_": "inputPeerSelf"},
    offset_id=0,
    offset_date=0,
    add_offset=0,
    limit=10,
    max_id=0,
    min_id=0,
    hash=0,
)
```

Both `mt_messages_get_history` and the runtime alias `mt_messages_getHistory` are typed. The generated stubs group methods by TL namespace. Use `mt_req("namespace.method", **fields)` if the TL method name is computed at runtime or absent from your stubs. The raw call has a general signature. See [Method names and typing](https://github.com/GoyGram/GoyGram/wiki/Method-Names-and-Typing).

## Constructors and results

A TL object is a dictionary with an `_` constructor name, such as `{"_": "inputPeerSelf"}`. `messages.*` methods with a `peer` argument can also resolve an ordinary username or chat ID in many cases. Don’t invent access hashes; use a peer known to the account. Direct `mt_...` calls are always MTProto and don’t accept a transport override.

MTProto replies can contain an `ok` / `result` envelope around ordinary dictionaries or lists. Use the returned constructor key to distinguish result variants. The active schema can add fields between versions, so only rely on the fields you actually need.

## Files and recovery

Use [Files and Media](https://github.com/GoyGram/GoyGram/wiki/Files-and-Media) for ordinary uploads and downloads. Deliberate low-level RPC batching is available through `app.core.mt.send_container(calls)` when you are maintaining a transport-level integration.

MTProto persists update cursors and requests differences after update gaps. `app.run()` owns the reader and dispatcher; do not start a competing receive loop. `retry=` bounds retry attempts for supported operations, including flood-wait retries.

## Takeout sessions

Pass `takeout_id` to run a call inside a takeout session, and close the session even when work fails. `takeout_id` is a GoyGram runtime option, not a field in Telegram’s generated method typing:

```python
takeout = await app.start_takeout(files=True)
takeout_id = takeout["result"]["id"]
try:
    privacy = await app.mt_account_get_privacy(
        takeout_id=takeout_id,
        key={"_": "inputPrivacyKeyStatusTimestamp"},
    )
finally:
    await app.finish_takeout(takeout_id, success=False)
```

This example closes an exploratory takeout without marking it successful; use `success=True` only after your intended export completes.

## New in 2.0

For actual voice or video calls, use the media API documented in [Voice, video and live streams](https://github.com/GoyGram/GoyGram/wiki/Voice-Video-and-Live-Streams). This page describes MTProto RPC methods.
