# 🎮 Gaming Quiz Discord Bot

A professional Discord bot featuring:
- ✅ **Slash Commands** - Modern Discord slash command interface
- 📬 **DM System** - Send private messages to users from the bot
- 🎯 **Bilingual Quiz Game** - Gaming trivia in Arabic and English
- 🏆 **Leaderboard** - Track top quiz players
- 📊 **Statistics** - DM history and quiz stats

## 🌟 Features

### 🎮 Quiz System
- Bilingual support (English & Arabic)
- 15+ gaming questions per language
- 10 questions per game
- Score tracking and leaderboard
- Personal statistics (high score, games played)

### 📬 DM System (Admin Only)
- Send direct messages to any user
- Send custom embeds with colors
- Mass DM to all server members
- DM history tracking
- Statistics and analytics

### 🔧 Utility Commands
- Server information
- User information
- Bot statistics
- Ping checker
- Help system

## 📋 Requirements

- Python 3.8 or higher
- discord.py 2.3.2+
- A Discord bot token

## 🚀 Quick Setup (5 Minutes)

### 1. Create Discord Bot

1. Go to [Discord Developer Portal](https://discord.com/developers/applications)
2. Click "New Application" → Give it a name
3. Go to "Bot" tab → Click "Add Bot"
4. Click "Reset Token" and copy your bot token
5. **Enable these Privileged Gateway Intents:**
   - ✅ **Message Content Intent**
   - ✅ **Server Members Intent**
   - ✅ **Presence Intent**

### 2. Install Dependencies

```bash
# Install Python dependencies
pip install -r requirements.txt

# Or use virtual environment (recommended)
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Configure Bot

Create a `.env` file:
```bash
cp .env.example .env
```

Edit `.env` and add your token:
```env
DISCORD_TOKEN=your_actual_bot_token_here
```

**Important: Add Your Discord ID for !sync Command**

To use the `!sync` command, you need to add your Discord User ID:

1. Enable Developer Mode in Discord:
   - Settings → Advanced → Enable "Developer Mode"
2. Right-click your username → Copy User ID
3. Open `main.py` and find this line:
```python
owner_ids=self.load_config().get('owner_ids', [])
```
4. Replace it with:
```python
owner_ids=[YOUR_DISCORD_ID_HERE]  # Example: owner_ids=[123456789012345678]
```

Or create a `config.json` file:
```json
{
    "owner_ids": [123456789012345678]
}
```

### 4. Invite Bot to Your Server

1. Go to "OAuth2" → "URL Generator" in Developer Portal
2. Select scopes:
   - ✅ `bot`
   - ✅ `applications.commands`
3. Select bot permissions:
   - ✅ Send Messages
   - ✅ Embed Links
   - ✅ Attach Files
   - ✅ Read Message History
   - ✅ Add Reactions
   - ✅ Use Slash Commands
4. Copy the generated URL and open in browser
5. Select your server and authorize

### 5. Run the Bot

```bash
python main.py
```

You should see:
```
✓ Loaded cogs.quiz
✓ Loaded cogs.dm_system
✓ Loaded cogs.general
Synced 15 slash commands globally
Logged in as YourBot (ID: ...)
Bot is ready!
```

### 6. Test the Bot

In your Discord server, type:
```
/help
```

The bot should respond with a list of all commands!

## 📚 Command List

### 🎮 Quiz Commands

| Command | Description | Usage |
|---------|-------------|-------|
| `/quiz` | Start a gaming quiz | `/quiz English` or `/quiz Arabic` |
| `/answer` | Answer the current question | `/answer 1` (options: 1-4) |
| `/quizstop` | Stop your current quiz | `/quizstop` |
| `/leaderboard` | View top players | `/leaderboard` |

#### Quiz Example Flow:
```
1. User: /quiz English
   Bot: Shows question 1/10 with 4 options

2. User: /answer 2
   Bot: Shows if correct/wrong + next question

3. After 10 questions → Final score and leaderboard update
```

### 📬 DM Commands (Admin Only)

| Command | Description | Usage |
|---------|-------------|-------|
| `/dm` | Send DM to a user | `/dm @user Hello there!` |
| `/dmembed` | Send custom embed DM | `/dmembed @user "Title" "Description" blue` |
| `/dmall` | Mass DM all members | `/dmall Important announcement!` |
| `/dmhistory` | View DM history | `/dmhistory 20` |
| `/dmstats` | View DM statistics | `/dmstats` |

#### DM Colors:
- `red`, `blue`, `green`, `gold`, `purple`, `orange`

### 🔧 Utility Commands

| Command | Description | Usage |
|---------|-------------|-------|
| `/help` | Show all commands | `/help` |
| `/ping` | Check bot latency | `/ping` |
| `/info` | Bot information | `/info` |
| `/serverinfo` | Server information | `/serverinfo` |
| `/userinfo` | User information | `/userinfo @user` |
| `/avatar` | Get user avatar | `/avatar @user` |
| `/invite` | Get bot invite link | `/invite` |

## 🎯 Quiz Game Details

### How It Works:
1. Choose language (English or Arabic)
2. Answer 10 random questions
3. Earn 10 points per correct answer
4. View your final score and stats
5. Compete on the leaderboard!

### Question Topics:
- Popular games (Minecraft, Fortnite, etc.)
- Game characters and series
- Gaming history
- Game companies
- Gaming platforms

### Adding Custom Questions:

Edit `data/questions.json`:

```json
{
  "english": [
    {
      "question": "Your question here?",
      "options": ["Option 1", "Option 2", "Option 3", "Option 4"],
      "correct": 0
    }
  ],
  "arabic": [
    {
      "question": "سؤالك هنا؟",
      "options": ["خيار 1", "خيار 2", "خيار 3", "خيار 4"],
      "correct": 1
    }
  ]
}
```

**Note:** `correct` is the index (0-3) of the correct option.

## 📁 File Structure

```
discord_bot/
├── main.py                 # Bot entry point
├── requirements.txt        # Dependencies
├── .env                    # Bot token (DO NOT COMMIT)
├── .env.example           # Example env file
├── bot.log                # Runtime logs
├── README.md              # This file
├── cogs/                  # Command modules
│   ├── quiz.py           # Quiz game system
│   ├── dm_system.py      # DM functionality
│   └── general.py        # Utility commands
└── data/                  # Bot data (auto-created)
    ├── questions.json    # Quiz questions
    ├── leaderboard.json  # Quiz scores
    └── dm_history.json   # DM logs
```

## 🔒 Security & Permissions

### Required Bot Permissions:
- **Send Messages** - To respond to commands
- **Embed Links** - For rich embeds
- **Read Message History** - For context
- **Use Slash Commands** - For slash command interface

### Admin-Only Commands:
All DM commands require **Administrator** permission:
- `/dm`
- `/dmembed`
- `/dmall`
- `/dmhistory`
- `/dmstats`

### Important Security Notes:
1. **Never share your bot token**
2. Keep `.env` file private (it's in .gitignore)
3. Be careful with `/dmall` - it messages all members!
4. DM history is logged for accountability

## 📊 Data Storage

All data is stored as JSON files in the `data/` directory:

### `questions.json`
Stores quiz questions for both languages.

### `leaderboard.json`
```json
{
  "user_id": {
    "username": "User#1234",
    "total_score": 150,
    "games_played": 5,
    "high_score": 80
  }
}
```

### `dm_history.json`
Logs all DMs sent through the bot:
```json
[
  {
    "timestamp": "2024-01-01T12:00:00",
    "sender_name": "Admin#1234",
    "recipient_name": "User#5678",
    "message": "Message content",
    "type": "normal"
  }
]
```

## 🌐 Language Support

### Current Languages:
- 🇬🇧 English
- 🇸🇦 Arabic

### Adding More Languages:

1. Edit `data/questions.json`
2. Add a new language key:
```json
{
  "english": [...],
  "arabic": [...],
  "spanish": [...]
}
```

3. Update `cogs/quiz.py`:
   - Add language to the `Literal` type in `/quiz` command
   - Update language code mapping

## 🚀 Production Deployment

### Using systemd (Linux)

1. Create service file `/etc/systemd/system/quizbot.service`:
```ini
[Unit]
Description=Gaming Quiz Discord Bot
After=network.target

[Service]
Type=simple
User=your_user
WorkingDirectory=/path/to/discord_bot
ExecStart=/path/to/venv/bin/python main.py
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

2. Enable and start:
```bash
sudo systemctl enable quizbot
sudo systemctl start quizbot
sudo systemctl status quizbot
```

### Using PM2 (Recommended)

```bash
# Install PM2
npm install -g pm2

# Start bot
pm2 start main.py --name quiz-bot --interpreter python3

# Save and auto-restart
pm2 save
pm2 startup
```

### Using Docker

Create `Dockerfile`:
```dockerfile
FROM python:3.11-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .
CMD ["python", "main.py"]
```

Build and run:
```bash
docker build -t quiz-bot .
docker run -d --name quiz-bot --env-file .env quiz-bot
```

## 🔍 Troubleshooting

### Slash Commands Not Appearing? ⚠️

This is the most common issue! Here's how to fix it:

**Solution 1: Use !sync Command (Fastest)**
```
!sync
```
Type this in Discord (you must be the bot owner). Commands will appear immediately!

**Solution 2: Re-invite Bot with Correct Permissions**

1. Make sure your invite URL includes `applications.commands` scope
2. Kick the bot from your server
3. Use this URL (replace YOUR_CLIENT_ID):
```
https://discord.com/api/oauth2/authorize?client_id=YOUR_CLIENT_ID&permissions=277025508416&scope=bot%20applications.commands
```
4. Re-invite and restart bot

**Solution 3: Check Developer Portal**

1. Go to Discord Developer Portal → Your Bot → Bot tab
2. Enable these under "Privileged Gateway Intents":
   - ✅ Message Content Intent
   - ✅ Server Members Intent
   - ✅ Presence Intent
3. Save changes and restart bot

**Solution 4: Wait or Restart Discord**
- Commands may take 5 minutes to appear
- Try restarting Discord app
- Leave and rejoin the server

**📖 For detailed Arabic guide, see `SLASH_COMMANDS_FIX_AR.md`**

### Bot not responding to slash commands?
1. Make sure slash commands are synced (check bot logs)
2. Wait up to 1 hour for global commands to sync
3. Try kicking and re-inviting the bot
4. Verify `applications.commands` scope is enabled

### "Intents are required" error?
1. Go to Discord Developer Portal
2. Bot → Privileged Gateway Intents
3. Enable: Message Content, Server Members, Presence

### Can't send DMs to users?
- User may have DMs disabled
- User may have blocked the bot
- User privacy settings may block DMs from server members

### Quiz not starting?
1. Check `data/questions.json` exists
2. Verify questions are properly formatted
3. Check bot logs for errors

### Commands showing "Application did not respond"?
1. Check bot is online
2. Verify token in `.env` is correct
3. Check bot has proper permissions
4. Review `bot.log` for errors

## 📈 Monitoring

### View Logs:
```bash
tail -f bot.log
```

### Check Bot Status:
```bash
# With systemd
sudo systemctl status quizbot

# With PM2
pm2 status
pm2 logs quiz-bot
```

## 🛠️ Customization

### Change Quiz Settings:

In `cogs/quiz.py`, modify the `QuizGame` class:
```python
self.max_questions = 10  # Change number of questions
# Points per correct answer is always 10
```

### Customize Embed Colors:

In any cog file, change:
```python
discord.Color.blue()  # Available: red, green, gold, purple, orange
```

### Add Custom Commands:

Create a new file in `cogs/` directory:
```python
import discord
from discord import app_commands
from discord.ext import commands

class MyCog(commands.Cog):
    def __init__(self, bot):
        self.bot = bot
    
    @app_commands.command(name="mycommand", description="My custom command")
    async def my_command(self, interaction: discord.Interaction):
        await interaction.response.send_message("Hello!")

async def setup(bot):
    await bot.add_cog(MyCog(bot))
```

Then add it to `main.py` cogs list.

## 🤝 Contributing

To add features:
1. Create new cog in `cogs/` directory
2. Use slash commands (`@app_commands.command`)
3. Follow existing code style
4. Test thoroughly before deployment

## ⚠️ Important Notes

- **Rate Limits**: Be careful with `/dmall` - Discord has rate limits
- **Privacy**: DMs are logged - inform users about this
- **Backups**: Regularly backup the `data/` directory
- **Updates**: Run `pip install -U discord.py` periodically

## 📝 Changelog

### Version 1.0.0
- ✅ Slash command interface
- ✅ Bilingual quiz game (English/Arabic)
- ✅ DM system with history
- ✅ Leaderboard system
- ✅ Comprehensive help system

## 📞 Support

For issues:
1. Check this README
2. Review `bot.log` file
3. Verify bot permissions
4. Check Discord Developer Portal

## 📄 License

This bot is provided for educational and personal use.

## 🎯 Future Features

- [ ] More quiz categories
- [ ] Timed questions
- [ ] Multiplayer quiz mode
- [ ] Quiz tournaments
- [ ] More languages (Spanish, French, etc.)
- [ ] Custom quiz creation
- [ ] Quiz difficulty levels
- [ ] Monthly leaderboard reset
- [ ] Achievements system
- [ ] Quiz statistics graphs

---

**Enjoy your Gaming Quiz Bot! 🎮🎉**

Made with ❤️ using discord.py
