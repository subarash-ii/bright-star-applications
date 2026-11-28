<div align="center">

# Bright Star Applications

**A Telegram bot that collects and reviews membership applications for the Bright Star guild — a Honkai: Star Rail community.**

[![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)](https://www.python.org)
[![Telegram](https://img.shields.io/badge/Telegram-26A5E2?logo=telegram&logoColor=white)](https://core.telegram.org/bots)
[![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)](https://www.sqlite.org)
[![License: MIT](https://img.shields.io/badge/License%3A%20MIT-green)](./LICENSE)

[About](#about) · [Installation](#-installation) · [Configuration](#-configuration) · [Usage](#-usage) · [License](#license)

</div>

---

## About

Bright Star Applications is a Telegram bot built for the Bright Star guild — a Honkai: Star Rail community. New members fill out a short guided form directly in the bot's private chat, and every application is delivered to the guild's admins, who can accept, reject or block the applicant with a single tap.

Under the hood it pairs [aiogram 3](https://docs.aiogram.dev) (Bot API polling) with a [Pyrogram](https://docs.pyrogram.org) MTProto client, which allows admins to manage the blacklist by `@username` — even for users who have never interacted with the bot.

## 📋 Requirements

- Python **3.11+**
- A bot token from [@BotFather](https://t.me/BotFather)
- An API ID and API hash from [my.telegram.org](https://my.telegram.org) — required because the bot also runs a Pyrogram MTProto session to resolve usernames

## 📦 Installation

Clone the repository and create a virtual environment:

```bash
git clone https://github.com/subarash-ii/bright-star-applications.git
cd bright-star-applications
python -m venv .venv
```

Activate the environment (`source .venv/bin/activate` on Linux/macOS, `.venv\Scripts\activate` on Windows) and install dependencies:

```bash
pip install -r requirements.txt
```

## ⚙️ Configuration

Create a `.env` file in the project root. All four variables below are required — the bot refuses to start without them.

```env
TOKEN=123456:ABC-your-bot-token
API_ID=12345
API_HASH=abcdef0123456789abcdef0123456789
ADMINS=111111111,222222222
```

| Variable | Description |
|---|---|
| `TOKEN` | Bot token from [@BotFather](https://t.me/BotFather) |
| `API_ID` | Numeric API ID from [my.telegram.org](https://my.telegram.org), used by the Pyrogram client |
| `API_HASH` | API hash from [my.telegram.org](https://my.telegram.org), used by the Pyrogram client |
| `ADMINS` | Comma-separated numeric Telegram user IDs of the application reviewers |

> [!TIP]
> Your numeric Telegram ID can be obtained from bots such as [@userinfobot](https://t.me/userinfobot).

## 🚀 Usage

Start the bot:

```bash
python main.py
```

### Commands

| Command | Access | Description |
|---|---|---|
| `/start` | Everyone | Welcome message with a button that starts the application form |
| `/blacklist` | Admin | Show the current blacklist |
| `/block <username>` | Admin | Add a user to the blacklist |
| `/unblock <username>` | Admin | Remove a user from the blacklist |

### Application flow

1. A user sends `/start` and presses the **form button**.
2. The bot walks them through the form: username → role → birthday (`DD.MM.YYYY`).
3. The user reviews a preview and presses **Send** (or **Redo** / **Cancel**).
4. The application appears in every admin's chat with **Accept**, **Reject** and **Block** buttons.
5. Once an admin decides, all copies of the application are updated with the final status and the applicant is notified.

> [!NOTE]
> On the first run the bot creates its runtime files next to the sources: `app.session` (Pyrogram session), `database.db` (SQLite), `applications_data.json` (pending admin message IDs) and `bot.log` (logs).

## 📁 Project structure

```
bright-star-applications/
├── main.py                  # Entry point: wires routers, starts aiogram polling + Pyrogram
├── config.py                # Loads .env (TOKEN, API_ID, API_HASH, ADMINS)
├── pyrogram_app.py          # Pyrogram MTProto client (resolves usernames to IDs)
├── storage.py               # JSON persistence of admin message IDs
├── util.py                  # Helpers (date validation, username lookup)
├── handlers/
│   ├── form.py              # FSM form: username → role → birthday → confirmation
│   ├── send_admins.py       # Delivers applications to all admins with decision buttons
│   ├── decision.py          # Handles Accept / Reject / Block callbacks
│   └── commands/
│       ├── start.py         # /start and the form entry point
│       ├── blacklist.py     # /blacklist
│       ├── block.py         # /block
│       └── unblock.py       # /unblock
├── filters/
│   └── application.py       # Callback filter for admin decisions
├── enums/                   # Callback data, actions, application statuses
└── db/                      # SQLite (aiosqlite): blacklist + active applications
```

## License

Distributed under the [MIT](./LICENSE) license.
