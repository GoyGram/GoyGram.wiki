# Sugar API

`goygram.sugar` provides formatting and small convenience helpers. It is independent of how you sign in or which Telegram transport sends the message.

## Build Telegram HTML

The HTML helpers escape ordinary text and attribute values. Their own results remain composable as markup:

```python
from goygram.sugar import html

body = html.join(
    html.b("Order <1>"),
    html.i(html.link("Read the docs", "https://goygram.github.io/")),
    html.quote("An optional detail", expandable=True),
    sep="\n",
)
await app.send_msg(chat_id, body, parse_mode="HTML")
```

Use `b`/`bold`, `i`/`italic`, `u`, `s`/`strike`, `code`, `pre`, `link`, `mention`, `spoiler`, `quote` and `emoji`. Use `html.text` (also `html.escape`) to escape plain text outside another formatter. Use `html.raw` only for markup you already trust. A normal string created with `+` or an f-string does not keep the helper's trusted marker; nest directly or use `html.join` if a later helper should preserve the markup.

`html.link` won't emit an anchor with an unsupported explicit scheme. The escaping and formatter are not a general web sanitizer; never pass untrusted markup to `html.raw`.

## Convert text and entities

`html_to_entities` and `md_to_entities` return `(plain_text, entities)` for classic messages. Entity offsets and lengths use UTF-16 units. The Markdown converter recognizes inline bold, italic, underline, strike, spoiler, code, fenced code, and links. It preserves escaped or unmatched delimiters as text and handles balanced parentheses in link destinations. It is not a general CommonMark processor.

```python
from goygram.sugar import html_to_entities, md_to_entities, parse_entities_html

plain, entities = html_to_entities("<b>Hi</b> 👋")
rendered = parse_entities_html(plain, entities)
other_plain, other_entities = md_to_entities("[API](https://example.org/a(b))")
```

For Bot API `parse_mode="MarkdownV2"`, use `md_escape` for interpolated plain text where Markdown syntax should not be active. See [Rich messages](https://github.com/GoyGram/GoyGram/wiki/Rich-API) for Telegram's separate rich-message format.

## Other helpers

| Helper | Use |
| --- | --- |
| `split_html_text(markup, limit)` | Splits Telegram HTML by visible UTF-16 units and keeps applicable tags balanced across parts. |
| `chunk_text(text, size)` | Splits plain text by Python character count and preserves whitespace. |
| `b64e(data)`, `b64d(value)` | Standard Base64, with or without padding. Base64 is not encryption. |
| `rand_id()` | A helper for a random identifier. |

For common media helpers, see [Files and media](https://github.com/GoyGram/GoyGram/wiki/Files-and-Media). They are client methods rather than formatting functions.

## New in 2.0

In 2.0 the HTML-to-entities parser is native. `chunk_text(text, size)` takes two arguments; use `split_html_text` for markup-aware splitting.

```python
from goygram.sugar import html_to_entities

text, entities = html_to_entities("👋 <b>OK</b>")
assert text == "👋 OK"
assert entities[0]["offset"] == 3
assert entities[0]["length"] == 2
```
