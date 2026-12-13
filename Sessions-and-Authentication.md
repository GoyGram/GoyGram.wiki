# Sessions and Authentication

MTProto stores authorization in `<session_name>.vault` by default. Reuse the same session to avoid signing in again. For interactive login, authorize only in your own terminal; do not send the login code or password to anyone. The optional `goygram[login]` install adds richer prompts and QR rendering.

For a bot over MTProto, supply the BotFather token as well as your API ID and hash. GoyGram uses `auth.importBotAuthorization` when creating its bot session. Keep bot and user sessions separate.

## Loading a session

```python
import os
from goygram import GoyGram, Session

session = Session.load("work.vault")
app = GoyGram(
    api_id=int(os.environ["TELEGRAM_API_ID"]),
    api_hash=os.environ["TELEGRAM_API_HASH"],
    session=session,
)
```

Use `Session(name="work")` or `session_name="work"` when you want GoyGram to create and reuse the named vault. `Session.load(path)` and `session.save(path)` are synchronous; perform filesystem work before starting the event loop or move it off the loop. Only save or export a session once it contains the authorization data you intend to preserve.

## Moving a session or backing it up

Current vault files use the encrypted `GGV3` format. New vaults are not tied to the filename.

By default the encryption key is derived from the machine ID. GoyGram warns on the first qualifying read of each vault path within a process; quiet subsequent reads do not mean the vault was re-encrypted. This means the default vault or exported string should not be assumed portable, and anyone with the file or string plus that machine's ID may decrypt it. For a portable export, set `GOYGRAM_VAULT_KEY` to a valid base64-encoded **32-byte secret** when creating the encrypted export and configure the same secret on the destination. Store this key separately from the vault. Supplying an environment key does not make an old backup portable by itself; load the session on its original host with its original key settings, confirm that it contains the authorization, then configure the new key before exporting from that in-memory session.

`app.session.export_string()` returns an encrypted credential. Restore it with `Session.from_string(value)`; it is in-memory by default when no name is supplied. Do not print, commit, or paste the string or the key. Keep authorization vaults private even when encrypted.

## Convert an older session before upgrading

GoyGram 2.0.0 opens GGV3 vaults, not GGV1 or GGV2. Back up the original, and use GoyGram 0.8.42 in an isolated virtual environment if you need to convert an older GoyGram vault.

For an older encrypted vault, use the original machine and key configuration. If the old setup used a different session name from the filename, pass that exact value as `name=` to `Session.load`. Read the original and write a separate destination:

```python
from pathlib import Path
from goygram import Session

source = Path("account.vault")
destination = Path("account-v3.vault")
if destination.exists():
    raise FileExistsError(destination)

session = Session.load(source)
if not session.auth_key:
    raise ValueError("The session has no authorization data")
session.save(destination)
if Session.load(destination).auth_key != session.auth_key:
    raise RuntimeError("The converted vault did not verify")
```

This creates a new file; it does not delete the source. Verify the converted vault before replacing your deployment's session path. If you use an explicit key, configure that same key on the destination host.

## Import a session from another Telegram client

GoyGram automatically detects a compatible third-party SQLite `<session_name>.session` in the working directory when the corresponding GoyGram vault is absent. Stop the other client, make a backup, and put a **copy** in a separate private working directory. Start GoyGram with the copied file's stem as `session_name`. On success it writes a GGV3 vault and attempts to overwrite and remove the imported SQLite copy and its sidecar files. Keep the original untouched and verify the new vault before relying on it. If the database is unsupported, keep it and sign in again.

Read [Configuration and transports](https://github.com/GoyGram/GoyGram/wiki/Configuration-and-Transports) for session names, proxy settings, and schema caching.

## New in 2.0

The encrypted `.secret` sidecar belongs to the persistent session and is not included in its export string. See [Secret chats](https://github.com/GoyGram/GoyGram/wiki/Secret-Chats) for backup and migration.
