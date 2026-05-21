# Architecture Overview

GoyGram is built on a **split-brain architecture**: a high-level Python API that feels ergonomic and pythonic, backed by a Rust extension module that handles every cryptographic operation at native speed. The two halves communicate through a clean boundary — Python owns the orchestration, Rust owns the math.

## The Five-Layer Stack

```
┌─────────────────────────────────────────────┐
│             GoyGram (Public API)             │  ← User-facing class
├─────────────────────────────────────────────┤
│        AppCore (Internal Engine)             │  ← Orchestration, config, hooks
├──────────────────┬──────────────────────────┤
│   BotNet (HTTP)  │   MTNet (TCP/MTProto)    │  ← Transport layer
├──────────────────┴──────────────────────────┤
│          Bus → Disp (Event Pipeline)         │  ← Async queue + dispatcher
├─────────────────────────────────────────────┤
│  goygram.ext (Rust .so) — AES-IGE/AES-GCM   │  ← Native crypto
└─────────────────────────────────────────────┘
```

### Layer 1: Public API (`GoyGram` class)

The `GoyGram` class in `client.py` is the only thing users import. It's a **facade** — it delegates everything to `AppCore`, but exposes a clean, well-typed surface with:

- Handler decorators (`on_msg`, `on_cb`, `on_cmd`, `on_poll`, `on_member`)
- Convenience methods (`send_msg`, `send_photo`, `send_doc`, `edit_text`, `del_msg`, `answer_cb`)
- Formatting helpers (`html()`, `md()`)
- Dynamic method dispatch for Bot API and MTProto calls
- All generated wrapper methods from `_BOT_WRAP` and `_MT_WRAP` lists

```python
# GoyGram.__getattr__ delegates to AppCore
def __getattr__(self, name: str) -> Any:
    return getattr(self.core, name)
```

### Layer 2: AppCore (Internal Engine)

`AppCore` is instantiated inside `GoyGram.__init__` with an `AppCfg` config object. It owns:

- **`bus`** — An `asyncio.Queue` (from `core/bus.py`) that receives normalized event dicts from all transports
- **`disp`** — The `Disp` class (from `core/disp.py`) that consumes events and routes them to registered handlers
- **`bot`** — Optional `BotNet` instance for Bot API
- **`mt`** — Optional `MTNet` instance for MTProto
- **`api`** — Optional `BotAPI` instance (typed Bot API wrapper)
- **Hook lists** — `hook` (message handlers), `cb_hook`, `cmd_hook`, `poll_hook`, `member_hook`

### Layer 3: Transport Layer

Two independent network transports, both feeding into the same `Bus`:

| Transport | Class | Protocol | Auth | Update Mechanism |
|-----------|-------|----------|------|-----------------|
| Bot API   | `BotNet` (vendor/botapi.py) | HTTPS via aiohttp | Bot token | Long-polling `getUpdates` |
| MTProto   | `MTNet` (vendor/mtproto.py) | Raw TCP socket | API ID/Hash + DH | Persistent connection, reads encrypted packets |

Both implement a `send_msg` and `del_msg` interface so the dispatcher can reply uniformly.

### Layer 4: Event Pipeline (Bus + Disp)

The **Bus** (`core/bus.py`) is the simplest possible async message queue:

```python
class Bus:
    def __init__(self, maxsize: int = 0):
        self.q: asyncio.Queue[dict[str, Any]] = asyncio.Queue(maxsize=maxsize)
```

Events are pushed as `{"src": "bot"|"mt", "data": {...}}` dicts. `maxsize=0` means unlimited (default).

The **Dispatcher** (`core/disp.py`) runs `consume()` in an asyncio task that continuously fetches from the bus and calls `one()`, which pattern-matches on `data["kind"]` (`"msg"`, `"cb"`, `"poll"`, `"member"`) and creates the appropriate typed event object before iterating through registered handlers.

### Layer 5: Rust Extension (`goygram.ext`)

The Rust native library (compiled via `maturin` + PyO3) exposes 8 functions:

| Function | Purpose |
|----------|---------|
| `aes_ige_enc` | AES-256-IGE encrypt with PKCS7 padding |
| `aes_ige_dec` | AES-256-IGE decrypt + unpad |
| `aes_ige_enc_raw` | AES-256-IGE encrypt without padding (raw) |
| `aes_ige_dec_raw` | AES-256-IGE decrypt without padding (raw) |
| `aes_gcm_encrypt` | AES-256-GCM encrypt (authenticated) |
| `aes_gcm_decrypt` | AES-256-GCM decrypt (authenticated) |
| `cut` | Frame splitter (same logic as Python version) |
| `pack` | Length-prefix packer |

The IGE functions are the **critical path** for MTProto — every encrypted packet on the wire passes through AES-IGE. The GCM functions are used for vault encryption. Both are implemented with pure Rust's `aes` and `aes-gcm` crates, optimized with `lto = true` and `opt-level = 3`.

### Why This Architecture Exists

1. **Python for ergonomics**: Decorator-based handlers, pydantic config models, async/await flows, Rich-powered TUI. Writing the orchestrator in Rust would add complexity with no benefit.

2. **Rust for speed**: AES-256-IGE in Python would be orders of magnitude slower. Every MTProto packet (thousands per session) goes through IGE encrypt/decrypt. Pushing this to native code makes the difference between a toy and a production framework.

3. **Clean boundary**: The Rust module has zero knowledge of Telegram, MTProto, or HTTP. It's a pure crypto library. If you swap the crypto backend, nothing above changes.

4. **Single event bus**: Both transports push into the same queue. The dispatcher doesn't care where an event came from — it just creates the right typed object and fires handlers. This is what makes dual-transport seamless.
