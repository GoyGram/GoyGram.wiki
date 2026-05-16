# Calling the API

GoyGram is designed to be future-proof. You don't need to wait for us to update the framework when Telegram releases a new feature. GoyGram supports **all** Telegram methods dynamically out of the box!

## 1. Dynamic Method Resolution

You can call *any* method from the official [Telegram Bot API documentation](https://core.telegram.org/bots/api). GoyGram automatically catches the method name and sends the correct request.

You can use standard `camelCase` (like Telegram docs) or Pythonic `snake_case`. GoyGram understands both!

```python
from goygram import GoyGram

app = GoyGram(bot_token="TOKEN")

async def do_stuff():
    # Calling standard Telegram methods:
    chat = await app.getChat(chat_id="@durov")
    
    # Snake_case is automatically converted to camelCase (sendDocument):
    await app.send_document(chat_id=123456, document="[https://example.com/file.pdf](https://example.com/file.pdf)")
```

## 2. Media Shortcuts

For the most common actions, GoyGram provides built-in shortcuts that make sending media even easier (and automatically support keyboards and UI options):

```python
@app.on_cmd("photo")
async def send_pic(msg):
    # Send a photo with a caption
    await app.send_photo(
        chat_id=msg.chat_id,
        photo="[https://example.com/image.jpg](https://example.com/image.jpg)",
        caption="Look at this cool photo!"
    )

@app.on_cmd("group")
async def send_album(msg):
    # Send an album (Media Group)
    album = [
        {"type": "photo", "media": "[https://example.com/1.jpg](https://example.com/1.jpg)"},
        {"type": "photo", "media": "[https://example.com/2.jpg](https://example.com/2.jpg)"}
    ]
    await app.send_media_group(chat_id=msg.chat_id, media=album)
```

## 3. Calling MTProto Methods (Userbots)

If you are running an MTProto Userbot (using API ID / API Hash), you have access to the raw Telegram API. 

To call an MTProto method, simply prefix the method name with `mt_`:

```python
async def fetch_history():
    # Gets the dialogs for the userbot
    dialogs = await app.mt_get_dialogs(limit=50)
    
    # Gets full chat info via MTProto
    chat_info = await app.mt_get_chat_full(chat_id=123456789)
```

## 4. The `via` Parameter (Transport Routing)

GoyGram allows you to run **both** a Bot API token and an MTProto Userbot in the exact same application! 

If you configure both transports, you can explicitly tell GoyGram which connection to use when sending a message using the `via` parameter:

```python
app = GoyGram(
    bot_token="BOT_TOKEN", 
    api_id=123456, 
    api_hash="HASH"
)

async def dual_send():
    # Sends a message using the Bot Token
    await app.send_msg(chat_id=123456, text="Hello from Bot!", via="bot")
    
    # Sends a message using the Userbot account
    await app.send_msg(chat_id=123456, text="Hello from my real account!", via="mt")
```
