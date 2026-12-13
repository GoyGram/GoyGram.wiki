# Project modules and public API

Start with `from goygram import GoyGram, Session, StopPropagation` when you need a client, an MTProto session or a way to stop an update's handler chain. Import an optional helper only when your application uses it.

| Component | Responsibility | Start here |
| --- | --- | --- |
| `GoyGram` and `goygram.client` | Client configuration, lifecycle, handlers and helpers; routes between Bot API and MTProto when asked. | [Writing code](https://github.com/GoyGram/GoyGram/wiki/Writing-Code), [client reference](https://github.com/GoyGram/GoyGram/wiki/GoyGram-Client-Reference) |
| `goygram.filters` | Composable update predicates, commands and attribute-path expressions with `F`. | [Filters](https://github.com/GoyGram/GoyGram/wiki/Filters) |
| `goygram.types.obj` | Event object over the incoming payload; normalized fields and conveniences such as `reply`. | [Event objects](https://github.com/GoyGram/GoyGram/wiki/Event-Objects) |
| `goygram.types.kbd` | Builds reply or inline keyboards and adapts supported markup to the transport. Prefer `app.ikb()` or `app.rkb()` to reach it. | [Keyboards](https://github.com/GoyGram/GoyGram/wiki/Keyboards-Formatting-and-State) |
| `goygram.sugar` | Telegram formatting, HTML/Markdown entities, and text splitting. | [Sugar API](https://github.com/GoyGram/GoyGram/wiki/Sugar-API) |
| `goygram.rich` | Rich Telegram message builder; separate from ordinary HTML entities and reply markup. | [Rich API](https://github.com/GoyGram/GoyGram/wiki/Rich-API) |
| `goygram.core.fsm` | Conversation state by chat and user; defines the `AsyncStorage` contract. Use `app.fsm` for your client's state. | [Storage and flows](https://github.com/GoyGram/GoyGram/wiki/Storage-and-Interactive-Flows) |
| `goygram.storage` | SQLite implementation of persistent async state. The application owns its storage lifecycle. | [Storage and flows](https://github.com/GoyGram/GoyGram/wiki/Storage-and-Interactive-Flows) |
| `goygram.ui` | Optional screens, widgets and interactive windows over a state backend; part of the same package. | [Storage and flows](https://github.com/GoyGram/GoyGram/wiki/Storage-and-Interactive-Flows) |
| `goygram.session` | `Session` data, vault I/O and encrypted import/export. | [Sessions and authentication](https://github.com/GoyGram/GoyGram/wiki/Sessions-and-Authentication) |
| `goygram.errors` | Distinguishes Bot API errors, MTProto RPC errors, connection failures and flow control. | [Errors and logging](https://github.com/GoyGram/GoyGram/wiki/Errors-Logging-and-Troubleshooting) |
| `goygram.telegram` and `client.pyi` | Schema-derived types for known endpoints and constructors, with snake-case names and supported camelCase aliases. Runtime replies are still ordinary Python values. | [Method names and typing](https://github.com/GoyGram/GoyGram/wiki/Method-Names-and-Typing) |

## Below the client

- The Bot API transport talks HTTPS, supports polling/webhooks, encodes uploads, and unwraps Telegram's API envelope.
- The MTProto transport manages the connection, auth state, cursors, RPCs and routing to data centers. Its TL schema is used to encode constructors and decode result variants.
- The internal dispatcher runs the configured middleware and handlers over the update bus. Your supported extension points are decorators, filters and middleware, not direct access to queue internals.
- The compiled extension handles TL/crypto and selected parsers or hot paths. Use client APIs unless you intentionally maintain a native integration.
- The schema manager resolves cached or bundled TL and, when enabled, refreshes it. `offline_schema=True` disables that client's refresh, not its actual Telegram connection.

Package paths appearing in implementation files are not automatically stable API. Reading `app.core` can be useful when debugging; writing internal fields, subclassing transports and depending on generated file layout tie your application to an implementation detail.

For the division of work between these pieces, read [Architecture and runtime behavior](https://github.com/GoyGram/GoyGram/wiki/Architecture-and-Runtime-Behavior) and [Configuration and transports](https://github.com/GoyGram/GoyGram/wiki/Configuration-and-Transports).

## Source map for contributors

The following names describe the main-branch source layout. They are not extra public imports and need not match the files in an older installed wheel.

| Source area | Where to look |
| --- | --- |
| `goygram.client` and `_client_core.py` | Public constructor and façade; shared runtime state, initialization and lifecycle. |
| `_client_parts/chats.py` and `moderation.py` | Chat, peer and invite operations; membership and admin actions. |
| `_client_parts/conversations.py` | Waiting for an answer, prompts and conversation state helpers. |
| `_client_parts/messages.py` and `message_content.py` | Sending, editing and deleting messages, and building the corresponding payloads. |
| `_client_parts/polls.py` and `stories.py` | Poll actions and story operations. |
| `_client_parts/history.py` | Dialog/history queries, iterators and search. |
| `goygram.security` and `_security/vault.py` | Session helpers and encrypted vault persistence. |
| `_security/login_cli.py`, `login_rpc.py`, `login_qr.py` and `login_mt.py` | Terminal interaction and prompt helpers, authentication RPCs, QR sign-in and MTProto login coordination. |
| `goygram.filters` | Public predicates and attribute-path filters; parser and composition internals. |

## New in 2.0

The public client exposes [secret chats](https://github.com/GoyGram/GoyGram/wiki/Secret-Chats) and [voice/video/media sessions](https://github.com/GoyGram/GoyGram/wiki/Voice-Video-and-Live-Streams). `goygram.secret` and `goygram.calls` implement their managers; `goygram.ext` exposes native internals, not the normal application entry point.
