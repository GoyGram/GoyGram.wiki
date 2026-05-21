# Dispatcher & Handler Pipeline

The dispatcher (`goygram/core/disp.py`) is the event router. It consumes raw dicts from the bus, wraps them in typed event objects, and fires registered handlers in order.

## Dispatcher Implementation

```python
class Disp:
    def __init__(self, app, bus):
        self.app = app       # AppCore reference
        self.bus = bus       # Bus reference
        self.stop_ev = asyncio.Event()
```

### The Main Loop: `consume()`

```python
async def consume(self):
    while not self.stop_ev.is_set():
        pkt = await self.bus.fetch()
        await self.one(pkt)
```

Infinite loop: fetch from bus → dispatch. Runs as an asyncio task (`asyncio.create_task(self.disp.consume(), name="disp")`).

### The Router: `one()`

This is where the event kind determines the handler path:

```python
async def one(self, pkt):
    data = pkt.get("data")
    if not isinstance(data, dict):
        return

    kind = data.get("kind")

    if kind == "msg":
        msg = MsgObj(pkt.get("src", "sys"), data, self.app)
        for fn in self.app.hook:     # on_msg handlers
            await fn(msg)
        for fn in self.app.cmd_hook: # on_cmd handlers
            await fn(msg)
        return

    if kind == "poll":
        poll = PollObj(...)
        for fn in self.app.poll_hook:
            await fn(poll)
        return

    if kind == "cb":
        cb = CbObj(...)
        for fn in self.app.cb_hook:
            await fn(cb)
        return

    if kind == "member":
        mem = MemberObj(...)
        for fn in self.app.member_hook:
            await fn(mem)
        return
```

**Key behavior:**
1. Message handlers (`hook`) fire FIRST, then command handlers (`cmd_hook`).
2. Both fire for every message — commands don't suppress regular handlers.
3. Unknown `kind` values are silently dropped.
4. Each handler is wrapped in try/except; failures log the error and push an error event to the bus, but **don't stop other handlers**.

## Event Object Construction

Each event type gets its own typed wrapper:

| Event Kind | Object Class | Source File |
|-----------|-------------|-------------|
| `"msg"` | `MsgObj` | `goygram/types/msg.py` |
| `"cb"` | `CbObj` | `goygram/types/cb.py` |
| `"poll"` | `PollObj` | `goygram/types/poll.py` |
| `"member"` | `MemberObj` | `goygram/types/member.py` |

All objects receive `(src, raw, app)` — the source string, the normalized dict, and a reference to `AppCore` for reply/action methods.

### MsgObj Fields

```python
class MsgObj:
    __slots__ = ("src", "raw", "app", "id", "chat_id", "from_id", "text", "is_me")

    def __init__(self, src, raw, app):
        self.src = src            # "bot" or "mt"
        self.raw = raw            # original normalized dict
        self.app = app            # AppCore reference
        self.id = raw.get("msg_id")
        self.chat_id = raw.get("chat_id")
        self.from_id = raw.get("from_id")
        self.text = str(raw.get("text", ""))
        self.is_me = bool(raw.get("is_me", False))
```

`__slots__` is used for memory efficiency — these objects are created for every single message and discarded after handler execution.

### Handler Registration Order

Handlers fire in **registration order**. The `hook`, `cmd_hook`, `cb_hook`, `poll_hook`, and `member_hook` lists maintain insertion order:

```python
self.hook.append(inner)        # on_msg
self.cmd_hook.append(inner)    # on_cmd
self.cb_hook.append(fn)        # on_cb
self.poll_hook.append(fn)      # on_poll
self.member_hook.append(fn)    # on_member
```

There's no priority system, no middleware pipeline, no handler groups. Just ordered lists. If you need ordering guarantees, register handlers in the right order.

### Error Resilience

Each handler call is individually wrapped:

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

This means one crashing handler never kills the dispatcher or blocks other handlers. The `list()` copy prevents mutation-during-iteration issues if handlers modify the hook list.

## Lifecycle

```python
# Startup (in AppCore.run())
tasks.append(asyncio.create_task(self.disp.consume(), name="disp"))

# Shutdown (in AppCore.close())
await self.disp.close()
```

`close()` sets `stop_ev`, causing `consume()` to exit its while loop. The task is then cancelled and awaited.
