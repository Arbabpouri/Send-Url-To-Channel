🌐 **English** · [فارسی](README.fa.md)

# Send-Url-To-Channel

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Telethon](https://img.shields.io/badge/Telethon-1.28.5-2CA5E0?logo=telegram&logoColor=white)](https://docs.telethon.dev/)

A lightweight Telegram bot built with Python and Telethon that allows authorized admins to compose a message, attach an inline URL button (e.g., a proxy connection link), preview it, and broadcast it to multiple Telegram channels.

## Features

- **Admin-Only Access**: Restricts all bot commands and private chat interactions to user IDs defined in `Configs.ADMINS`.
- **Two-Step Broadcast Flow (`/send`)**: Guides the admin through sending the target message and providing a URL for the inline button.
- **URL Validation**: Checks that the submitted URL starts with `http` / `https` and catches Telegram `ButtonUrlInvalidError` before broadcasting.
- **Preview & Multi-Channel Delivery**: Sends a preview with the inline button to the admin's chat, then posts the message to every channel ID in `Configs.CHANNELS`.
- **Delivery Status Report**: Replies with a summary listing which channel IDs succeeded and which failed.
- **Cancellation Support (`/cancel`)**: Lets the admin abort an in-progress `/send` flow at any step.
- **Centralized Persian Strings**: All bot prompts and status messages are stored in `strings.py` (`Strings` class) for easy customization.

## Tech Stack

- **Language**: Python 3.10+
- **Telegram Client**: [Telethon](https://github.com/LonamiWebs/Telethon) (`1.28.5`)
- **Dependencies**: Listed in `requarments.txt` (`pyaes`, `pyasn1`, `pyromod`, `PySocks`, `rsa`, `Telethon`)

## Project Structure

```text
Send-Url-To-Channel/
├── main.py           # Bot entrypoint, Telethon client setup, and message/command handlers
├── config.py         # Configs class with API credentials, bot token, admins, and channels
├── strings.py        # Strings class with Persian UI messages and status formatter
├── requarments.txt   # Python dependencies
├── README.md         # English documentation
└── README.fa.md      # Persian documentation
```

## Getting Started

### Prerequisites

- Python 3.10 or higher
- A Telegram `API_ID` and `API_HASH` from [my.telegram.org](https://my.telegram.org/)
- A Telegram Bot Token from [@BotFather](https://t.me/BotFather)
- The bot added as an administrator with posting permissions in each target channel

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Arbabpouri/Send-Url-To-Channel.git
   cd Send-Url-To-Channel
   ```

2. Install the required packages:

   ```bash
   pip install -r requarments.txt
   ```

## Configuration

Open `config.py` and update the `Configs` class with your own values:

| Key | Type | Description |
| --- | --- | --- |
| `SESSION_NAME` | `str` | Telethon session file name (default: `"bot"`) |
| `API_ID` | `int` | Telegram API ID from my.telegram.org |
| `API_HASH` | `str` | Telegram API Hash from my.telegram.org |
| `BOT_TOKEN` | `str` | Bot token obtained from `@BotFather` |
| `BOT_USERNAME` | `str` | Bot username without `@` |
| `ADMINS` | `set[int]` | Set of authorized admin Telegram user IDs |
| `CHANNELS` | `set[int]` | Set of target Telegram channel IDs (`PeerChannel` IDs) |

To change the button label or bot messages, edit the `Strings` class in `strings.py` (for example, `Strings.CONNECT` sets the inline button text).

## Usage

Start the bot:

```bash
python main.py
```

Once `Bot is online : )` appears in the terminal, message the bot in a private chat from an admin account:

- `/start` — Displays the welcome message.
- `/send` — Starts the broadcast flow:
  1. Send the message you want to publish to your channels.
  2. Send a valid `http://` or `https://` URL for the inline button.
  3. The bot sends you a preview, forwards the post to all configured channels, and reports the delivery status.
- `/cancel` — Cancels the current `/send` operation.
