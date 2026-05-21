# Developer Tooling

Built-in introspection tools for exploring GoyGram's API surface.

## `app.help()` / `print_methods(app)`

Prints a developer overview to console:

```
=== GoyGram Developer Help ===
• Dynamic methods:
  - app.sendDocument(...), app.getChat(...), app.getUpdates(...)
  - app.mt_<method>(...) for MTProto actions, e.g. app.mt_get_dialogs(...)
• Built-in shortcuts:
  - send_msg(chat_id, text, reply_to=None, ...)
  - send_photo(chat_id, photo, caption=None, ...)
  - edit_text(chat_id, msg_id, text, ...)
  - del_msg(chat_id, msg_id, ...)
  - answer_cb(cb_id, text=None, ...)
  - help()
• Filters:
  - text: Message has text
  - me: Event from current account/bot
  - Combine with &, |, ~ (Filter operators)
```

## `dir(app)`

Shows all available methods, including dynamic entries:

```python
>>> dir(app)
['answer_cb', 'ban_chat_member', 'close', 'create_topic', 
 'del_msg', 'delete_webhook', 'edit_text', 'get_chat',
 'get_admins', 'get_webhook_info', 'help', 'html', 'md',
 'mt_get_dialogs', 'mt_get_me', 'on_cb', 'on_cmd', 'on_member',
 'on_msg', 'on_poll', 'run', 'send_doc', 'send_msg',
 'send_photo', 'set_webhook', 'stop', ...]
```

The `__dir__` augmentation adds common dynamic methods:

```python
def __dir__(self):
    base = set(super().__dir__())
    base.update({"help", "sendDocument", "getChat",
                  "getUpdates", "mt_get_dialogs"})
    return sorted(base)
```

## Inspecting the Core

```python
# Access internal components
app.core           # AppCore instance
app.core.bus       # Event bus (asyncio.Queue)
app.core.bot       # BotNet instance (if configured)
app.core.mt        # MTNet instance (if configured)
app.core.self_id   # Current account's user ID
app.core.api_id    # API ID

# Check transport status
print(app.core.bot is not None)  # Bot API enabled?
print(app.core.mt is not None)   # MTProto enabled?
```

## Runtime Inspection

```python
# List registered handlers
print(len(app.core.hook))      # message handlers
print(len(app.core.cmd_hook))  # command handlers
print(len(app.core.cb_hook))   # callback handlers

# Check handler function names
for fn in app.core.cmd_hook:
    print(fn.__name__)
```

## Signature Inspection

```python
import inspect

# See method signatures
sig = inspect.signature(app.send_msg)
print(sig)  # (chat_id, text, reply_to=None, kbd=None, ...)
```
