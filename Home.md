# GoyGram

GoyGram is an asynchronous Python library for Telegram bots and MTProto userbots. It exposes one application object, a shared event model, composable filters, the Bot API, and raw MTProto calls.

Current documented release: **0.7.15**. The package requires Python 3.11 or newer.

## Choose a transport

- **Bot API** — pass `bot_token`; use Telegram Bot API methods and receive bot updates by long polling.
- **MTProto** — pass `api_id` and `api_hash`; authenticate a Telegram user account and receive MTProto updates.
- **Both** — configure both transports when an application genuinely needs them. Prefix a chat ID with `bot:` or `mt:` to select a transport for helpers that accept a chat ID.

## Start here

- [[Installation]]
- [[Quick Start — MTProto Userbot]]
- [[Quick Start — Bot API]]
- [[Handlers and Updates]]
- [[Filters]]

## Reference

- [[GoyGram Client Reference]]
- [[Event Objects]]
- [[Bot API Calls]]
- [[MTProto Calls]]
- [[Sessions and Authentication]]
- [[Keyboards, Formatting, and State]]
- [[Architecture and Runtime Behavior]]
- [[Errors, Logging, and Troubleshooting]]
