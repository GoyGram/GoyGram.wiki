# Upgrade to GoyGram 2.0.0

GoyGram 2.0.0 requires CPython 3.13 or newer. Start with [Installation](https://github.com/GoyGram/GoyGram/wiki/Installation) for a new project.

## From 1.x to 2.0

1. Install a wheel that includes the Rust extension, or build it from source. There is no Python-only MTProto engine. Bot API still uses aiohttp.
2. Review [proxy settings](https://github.com/GoyGram/GoyGram/wiki/Native-Networking). The constructor takes `proxy=`; fake-TLS MTProxy secrets (`ee`) are not supported.
3. Use `chunk_text(text, size)`: the unused third argument was removed. HTML conversion is native and keeps Telegram UTF-16 offsets.
4. Back up your vault before migration. If you have secret-chat state, move the encrypted `.secret` sidecar and keep the same session name and key; session-string export does not include it.

## Before upgrading from 0.8.x

1. **Check your vault format.** 1.0.0 opens GGV3, not GGV1 or GGV2. Keep the original file. In a separate environment running **0.8.42**, open it with the original key or on the original host, save it to a new file, and verify that file before switching. Follow the [vault conversion steps](https://github.com/GoyGram/GoyGram/wiki/Sessions-and-Authentication#convert-an-older-session-before-upgrading). Compatible third-party SQLite `.session` import is still supported; import from a copy.
2. **Update custom FSM storage.** An async backend must implement atomic `merge_state(key, state, data, ttl)`. The built-in SQLite backend already does. Flows keep working with current namespaced records, but 1.0.0 does not automatically migrate old unnamespaced records. See [Storage and interactive flows](https://github.com/GoyGram/GoyGram/wiki/Storage-and-Interactive-Flows).
3. **Replace removed beta APIs.** Import generated types from `goygram.telegram`, not the old classes in `goygram.api.types`. Replace old `goygram.tl` imports with the documented client or [TL helpers](https://github.com/GoyGram/GoyGram/wiki/Bytes-and-TL) for the operation you need. Use `iter_participants` for MTProto member iteration. The convenience `send_dice` wrapper is gone; Telegram's underlying Bot API `sendDice` endpoint is still available through the [direct Bot API call](https://github.com/GoyGram/GoyGram/wiki/Bot-API-Calls).
4. **Move generic formatting utilities into your app if needed.** The library no longer provides `human_size`, `human_duration`, `progress_bar`, `code_block`, `plural_ru`, or `json_dumps`. `chunk_text` and `parse_entities_html` stay. See the [formatting guide](https://github.com/GoyGram/GoyGram/wiki/Sugar-API).

## Install and verify

Run this in the virtual environment that starts the application:

```bash
python -m pip install --upgrade goygram==2.0.0
python -c "from importlib.metadata import version; print(version('goygram'))"
```

Run your tests and try the paths your application uses: auth with a copy of the converted vault, sending and receiving updates, and persisting and reading state. For webhook deployments, shutting down one instance keeps the Telegram registration by default; only enable `webhook_delete_on_close` when you intend to delete it.

## How to read future versions

GoyGram uses [EffVer](https://effver.org/): **Macro** means plan a migration, **Meso** means expect a small change, and **Micro** means no code or configuration changes are expected. Check the [versioning policy](https://github.com/GoyGram/GoyGram/blob/v2.0.0/VERSIONING.md), [changelog](https://github.com/GoyGram/GoyGram/blob/main/CHANGELOG.md), or [2.0.0 release notes](https://github.com/GoyGram/GoyGram/releases/tag/v2.0.0).
