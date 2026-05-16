# Handlers and Filters

GoyGram uses a very clean, decorator-based system to listen for events from Telegram. You don't need to write massive `if/else` statements to figure out what the user wants.

Here is how you can catch messages, commands, and button clicks.

## 1. Commands (`@app.on_cmd`)

The easiest way to make a bot interactive is through commands (e.g., `/start`, `/help`). GoyGram handles the `/` prefix automatically.

```python
from goygram import GoyGram

app = GoyGram(bot_token="TOKEN")

# Listens for "/start" or "/help"
@app.on_cmd("start", "help")
async def start_handler(msg):
    await msg.reply("Welcome to GoyGram! Send me a message.")
```
*Note: This works flawlessly for both Bot API and MTProto (Userbots)!*

## 2. Messages and Filters (`@app.on_msg`)

If you want to read normal text messages, you use `@app.on_msg`. To avoid catching *every single message* on the planet, you can use **Filters**.

GoyGram has built-in filters (like `filters.text` to only catch messages with text, or `filters.me` to only catch messages sent by you).

```python
from goygram import GoyGram, filters

app = GoyGram(bot_token="TOKEN")

# Catch ONLY text messages
@app.on_msg(filt=filters.text)
async def handle_text(msg):
    text_received = msg.text
    await msg.reply(f"You said: {text_received}")
```

### Combining Filters
You can easily combine filters using bitwise operators (`&` for AND, `|` for OR, `~` for NOT).

```python
# Listen for text messages sent ONLY by your userbot (ignore other people)
@app.on_msg(filt=filters.text & filters.me)
async def my_own_messages(msg):
    await msg.reply("I sent this!")
```

## 3. Inline Button Callbacks (`@app.on_cb`)

When a user clicks an Inline Keyboard button, Telegram sends a "callback query". You can catch it like this:

```python
@app.on_cb
async def handle_button_click(cb):
    # 'cb.data' contains the payload of the button
    if cb.data == "accept_tos":
        await cb.answer("You accepted the Terms!", alert=True)
```

## 4. The Magic of `msg.reply()`

When you catch a message, GoyGram gives you a `MsgObj` object. It contains everything you need (`msg.text`, `msg.chat_id`, `msg.from_id`). 

But the best part is that it has built-in methods so you don't have to manually pass the `chat_id` back to the client:

```python
@app.on_msg(filt=filters.text)
async def quick_reply(msg):
    # Send a regular reply
    await msg.reply("Nice to meet you!")
    
    # Delete the original message!
    await msg.delete()
```
