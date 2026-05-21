# Error Handling

GoyGram's error handling philosophy is pragmatic: raise exceptions for transport failures, swallow handler errors to keep the dispatcher alive.

## Transport Errors

### Bot API

```python
async def req(self, m, data=None):
    async with self.sess.post(f"{self.base}/{m}", **body) as r:
        raw = await r.json(content_type=None)

    if r.status >= 400:
        raise RuntimeError(f"botapi {m} http {r.status}: {raw}")

    if not raw.get("ok"):
        raise RuntimeError(f"botapi {m} fail: {raw}")

    return raw["result"]
```

All Bot API errors raise `RuntimeError`. The raw response is included in the message.

Special case: HTTP 409 on `getUpdates` (webhook conflict):
```python
if r.status == 409 and m == "getUpdates":
    await self.req("deleteWebhook", {"drop_pending_updates": False})
    return []  # silently retry
```

### MTProto

```python
# RPC errors
if cid == 0x2144ca19:  # rpc_error
    ec = r.i32()
    em = r.tl_bytes().decode("utf-8", errors="ignore")
    return {"ok": False, "error_code": ec, "error": em}

# Connection errors
if not raw:
    self._log_socket_close()
    raise ConnectionError('mt socket closed')
```

MTProto errors are returned as `{"ok": False, ...}` dicts — not raised. This allows the caller to inspect and handle specific error codes (like `PHONE_MIGRATE_X`).

Connection errors do raise `ConnectionError`, which kills the spin loop and fails all pending futures.

## Handler Errors

The dispatcher wraps every handler call in try/except:

```python
for fn in list(self.app.hook):
    try:
        await fn(msg)
    except Exception as e:
        self.log.error("Handler failure: %r", e)
        await self.bus.push("sys", {
            "kind": "err", "src": "disp", "text": repr(e)
        })
```

**One handler's failure never kills the dispatcher or blocks other handlers.** This is deliberate — in production, you don't want a single buggy handler to take down the entire bot.

## Auth Errors

During interactive login:

```python
if "PHONE_CODE_INVALID" in err or "CODE_INVALID" in err:
    # Prompt for code again — don't abort
    continue

if "SESSION_PASSWORD_NEEDED" in err:
    # Trigger 2FA flow — don't abort
    ...
```

Auth errors are handled inline — the flow continues rather than crashing. This is necessary because the terminal UI can't recover from an exception without restarting the entire process.

## Startup Errors

```python
# DC resolution failure → fallback
try:
    dc_map = get_dynamic_dc_config()
    selected = pick_dc_endpoint(dc_map, preferred_dc=2)
except Exception as e:
    resolved_host, resolved_port = "149.154.167.50", 443

# Vault decryption failure → fallback to interactive auth
try:
    data = _read_vault(vault, session_name)
except Exception as e:
    # Start interactive login flow
    return await _mt_auth_flow(...)
```

Startup errors are resolved by fallback paths — static DC IPs, interactive auth.

## Signal Handling

In `AppCore.run()`:

```python
def _instant_exit(signum, frame):
    print("\nProcess interrupted by user. Exiting...")
    os._exit(0)

signal.signal(signal.SIGINT, _instant_exit)
signal.signal(signal.SIGTERM, _instant_exit)
```

`os._exit(0)` does an immediate process exit — no cleanup, no finally blocks, no `atexit` handlers. This is fast but brutal. The `finally` block in `run()` still runs for graceful shutdown (via `stop_ev`), but SIGINT/SIGTERM bypass it entirely.

## Exception Hierarchy

There is no typed exception hierarchy. Everything is `RuntimeError`, `ConnectionError`, or `ValueError`. No `GoyGramError`, no `BotAPIError`, no `MTProtoError`.

If you need to distinguish error types, check the string message or status code:

```python
try:
    await app.send_msg(chat_id, text)
except RuntimeError as e:
    if "403" in str(e):
        # forbidden
    elif "400" in str(e):
        # bad request
```
