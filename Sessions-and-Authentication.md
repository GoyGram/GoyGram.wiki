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

Current vault files use the encrypted `GGV3` format. Old compatible vaults can still be read. New vaults are not tied to the filename.

By default the encryption key is derived from the machine ID. This means the default vault or exported string should not be assumed portable, and anyone with the file or string plus that machine's ID may decrypt it. For a portable export, set `GOYGRAM_VAULT_KEY` to a valid base64-encoded **32-byte secret** when creating the encrypted export and configure the same secret on the destination. Store this key separately from the vault. Supplying an environment key does not make an old backup portable by itself; load the session on its original host with its original key settings, confirm that it contains the authorization, then configure the new key before exporting from that in-memory session.

`app.session.export_string()` returns an encrypted credential. Restore it with `Session.from_string(value)`; it is in-memory by default when no name is supplied. Do not print, commit, or paste the string or the key. Keep authorization vaults private even when encrypted.

Read [Configuration and transports](https://github.com/GoyGram/GoyGram/wiki/Configuration-and-Transports) for session names, proxy settings, and schema caching.
