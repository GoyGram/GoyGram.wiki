# Command System

GoyGram's command system maps text commands (like `/ping` or `.ping`) to handler functions. It's separate from the message hook system — commands have their own dispatch queue.

## Registration

```python
# Prefix-based commands
@app.on_cmd("ping")
async def ping(msg):
    await msg.reply("pong")

# Multiple aliases
@app.on_cmd("start", "help", "info")
async def start_handler(msg):
    await msg.reply("Hello!")

# Dot-prefix (for userbots)
@app.on_cmd(".ping")
async def dot_ping(msg):
    await msg.reply("userbot pong")
```

## How Commands Are Parsed

```python
def on_cmd(self, *name: str):
    cmd = {x.lower() for x in name}  # normalize to lowercase set

    def wrap(fn):
        async def inner(msg):
            txt = (msg.text or "").strip()
            if not txt:
                return None

            head = txt.split(None, 1)[0]          # first word
            base = head.split("@", 1)[0].lower()   # strip @bot suffix
            if base not in cmd:
                return None

            return await fn(msg)

        self.cmd_hook.append(inner)
        return fn
    return wrap
```

### Command Parsing Logic

1. Get message text, strip whitespace
2. Take the first word (split on whitespace)
3. Strip `@username` suffix (so `/ping@MyBot` matches `/ping`)
4. Lowercase the result
5. Check if it's in the registered command set

This means:
- `/Ping` matches `"ping"` (case-insensitive)
- `/ping@MyBotName` matches `"ping"`
- `.ping` matches `".ping"` (the dot is part of the command name)
- `/ping extra arguments` matches (arguments are ignored for matching)

## Command vs Message Dispatch

Commands fire AFTER all message handlers:

```python
# In Disp.one():
if kind == "msg":
    msg = MsgObj(...)
    for fn in self.app.hook:      # ← Message handlers FIRST
        await fn(msg)
    for fn in self.app.cmd_hook:  # ← Command handlers SECOND
        await fn(msg)
```

Both message and command handlers receive the same `MsgObj`. A single message can trigger multiple message handlers AND multiple command handlers.

## No Built-in Prefix Convention

GoyGram doesn't enforce a command prefix. You register whatever text you want:

```python
# These all work:
app.on_cmd("/start")    # traditional bot command
app.on_cmd(".ping")     # userbot dot command
app.on_cmd("!help")     # bang command
app.on_cmd("ping")      # bare word (matches any message starting with "ping")
```

This is both a feature and a footgun. Bare word commands match any message starting with that word — `/starting now` would match `"start"` because the head is `"/starting"`, and `"/starting".split("@")[0].lower()` = `"/starting"`, which is NOT `"start"`.

Wait — let me re-examine. The parser takes `head.split("@", 1)[0].lower()`. For `/starting`, the head is `/starting`, no `@` to split on, so it's `/starting`.lower() = `/starting`. This does NOT match `"start"`. Good — the slash must be part of the command registration.

So to match `/start`, you must register `"/start"`, not `"start"`:

```python
app.on_cmd("/start")   # matches /start, not start
app.on_cmd("start")    # matches "start", not /start
app.on_cmd(".ping")    # matches .ping
```

## Command Dispatch Order

Multiple `on_cmd` calls append to `cmd_hook` in registration order. All matching command handlers fire for a matching command:

```python
app.on_cmd("ping")
async def handler1(msg):
    await msg.reply("handler1")

app.on_cmd("ping")
async def handler2(msg):
    await msg.reply("handler2")

# Both fire when /ping is received
```

There's no "stop propagation" mechanism. If you need only one handler to fire, use a flag or state variable.

## Error Handling

Like message handlers, command handler errors are caught per-handler:

```python
for fn in list(getattr(self.app, "cmd_hook", [])):
    try:
        await fn(msg)
    except Exception as e:
        self.log.error("Handler failure: %r", e)
```

A crashing command handler doesn't affect other command handlers or message handlers.
