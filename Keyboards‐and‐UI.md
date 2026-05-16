# Keyboards and UI

Sending plain text is boring. Interactive bots need buttons! GoyGram makes creating keyboards incredibly simple and elegant using "method chaining".

You don't need to write massive dictionaries or arrays. Just use our built-in UI builders.

## 1. Inline Keyboards (`InlineKbd`)

Inline keyboards are the buttons attached directly underneath a message. 

```python
from goygram import GoyGram, InlineKbd, Btn

app = GoyGram(bot_token="TOKEN")

@app.on_cmd("menu")
async def show_menu(msg):
    # 1. Create a new keyboard
    kbd = InlineKbd()
    
    # 2. Add buttons (you can chain methods!)
    kbd.add_row(
        Btn("🍎 Apple", data="apple"), 
        Btn("🍌 Banana", data="banana")
    )
    kbd.add_row(
        Btn("🌐 Visit our Website", url="[https://github.com](https://github.com)")
    )

    # 3. Send it!
    await msg.reply("Choose a fruit:", kbd=kbd)
```

**How to handle the clicks?**
When a user clicks "🍎 Apple", Telegram sends a callback with `data="apple"`. You catch it using `@app.on_cb` (as explained in the Handlers page):

```python
@app.on_cb
async def button_click(cb):
    if cb.data == "apple":
        await cb.answer("You selected Apple!", alert=True)
```

## 2. Reply Keyboards (`ReplyKbd`)

Reply keyboards replace the user's default phone keyboard with large custom buttons (great for menus like "Contact Support" or "Settings").

```python
from goygram import ReplyKbd, Btn

@app.on_cmd("start")
async def start_menu(msg):
    # resize=True makes the buttons fit the screen perfectly
    # once=True hides the keyboard after one click
    kbd = ReplyKbd(resize=True, once=False)
    
    kbd.add_row(Btn("👤 Profile"), Btn("⚙️ Settings"))
    kbd.add_row(Btn("📞 Support"))

    await msg.reply("Welcome to the main menu!", kbd=kbd)
```

## 3. Removing Keyboards (`ReplyGone`)

If you want to hide a Reply Keyboard that you previously sent to the user, just pass `ReplyGone()`:

```python
from goygram import ReplyGone

@app.on_cmd("close")
async def close_menu(msg):
    await msg.reply("Menu closed.", kbd=ReplyGone())
```

## 4. Link Previews (`LinkOpts`)

When you send a message with a URL, Telegram automatically generates a preview. Sometimes you want to disable it, or make the image larger. GoyGram handles this with `LinkOpts`:

```python
from goygram import LinkOpts

@app.on_cmd("news")
async def send_news(msg):
    # Disable link preview entirely
    opts = LinkOpts(disabled=True)
    
    # Or make the preview image large!
    # opts = LinkOpts(large=True, above=True)

    await msg.reply(
        "Check out this cool link: [https://github.com](https://github.com)", 
        link_options=opts
    )
```

### Pro Tip 💡
All UI elements work seamlessly across **both** Bot API (tokens) and MTProto (Userbots)! You don't need to change your keyboard code if you switch transports.
