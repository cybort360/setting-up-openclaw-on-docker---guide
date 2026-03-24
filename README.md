# OpenClaw Setup Guide

A comprehensive guide to setting up OpenClaw - your personal AI assistant bot for Telegram, Discord, and WhatsApp.

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Channel Setup](#channel-setup)
- [Cron Jobs](#cron-jobs)
- [Skills & Tools](#skills--tools)
- [Maintenance](#maintenance)
- [Troubleshooting](#troubleshooting)

---

## Overview

OpenClaw is an open-source AI assistant that connects to multiple chat platforms and can run automated tasks via cron jobs. This guide covers setting up OpenClaw with:

- **Telegram** - DM bot with pairing system
- **Discord** - DM bot + channel cron posts
- **WhatsApp** - Personal account linking (optional)
- **Free AI Models** - Using OpenRouter free tier
- **Automated Cron Jobs** - Daily briefings, crypto prices, sports betting analysis, and more

---

## Prerequisites

### Required

- **macOS/Linux/Windows** with Docker Desktop installed
- **Docker Compose** (included with Docker Desktop)
- **Telegram Bot Token** - from [@BotFather](https://t.me/BotFather)
- **Discord Bot Token** - from [Discord Developer Portal](https://discord.com/developers/applications)
- **OpenRouter API Key** - from [OpenRouter](https://openrouter.ai/) (free tier available)

### Optional

- **Brave Search API Key** - for web search capability
- **Google API Key** - for additional services
- **Groq API Key** - for faster inference
- **Tavily API Key** - for web search

---

## Installation

### 1. Create Project Directory

```bash
mkdir ~/openclaw
cd ~/openclaw
```

### 2. Create docker-compose.yml

```yaml
version: '3.8'

services:
  openclaw-gateway:
    image: ghcr.io/openclaw/openclaw:latest
    container_name: openclaw-openclaw-gateway-1
    restart: always
    env_file:
      - .env
    volumes:
      - ./config:/home/node/.openclaw
      - ./workspace:/home/node/.openclaw/workspace
    ports:
      - '3000:3000'

  openclaw-cli:
    image: ghcr.io/openclaw/openclaw:latest
    container_name: openclaw-openclaw-cli-1
    restart: always
    env_file:
      - .env
    volumes:
      - ./config:/home/node/.openclaw
      - ./workspace:/home/node/.openclaw/workspace
    command: ['tail', '-f', '/dev/null']
```

### 3. Create .env File

```bash
# OpenRouter (Required for free models)
OPENROUTER_API_KEY=your_openrouter_api_key

# Telegram Bot
TELEGRAM_BOT_TOKEN=your_telegram_bot_token

# Discord Bot
DISCORD_BOT_TOKEN=your_discord_bot_token

# Optional - Web Search
BRAVE_API_KEY=your_brave_api_key

# Optional - Additional APIs
GOOGLE_API_KEY=your_google_api_key
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key
```

### 4. Create Config Directory

```bash
mkdir -p config workspace
```

### 5. Create openclaw.json Configuration

Create `config/openclaw.json`:

```json
{
  "agents": {
    "defaults": {
      "model": {
        "primary": "openrouter/stepfun/step-3.5-flash:free",
        "fallbacks": [
          "openrouter/arcee-ai/trinity-mini:free",
          "openrouter/openrouter/healer-alpha",
          "openrouter/openrouter/hunter-alpha",
          "openrouter/nvidia/nemotron-3-super-120b-a12b:free"
        ]
      },
      "workspace": "/home/node/.openclaw/workspace",
      "compaction": {
        "reserveTokensFloor": 20000
      }
    }
  },
  "messages": {
    "tts": {
      "auto": "off",
      "provider": "edge",
      "edge": {
        "enabled": true,
        "voice": "en-GB-SoniaNeural",
        "lang": "en-GB"
      }
    }
  },
  "channels": {
    "telegram": {
      "enabled": true,
      "dmPolicy": "pairing",
      "groupPolicy": "disabled",
      "botToken": "YOUR_TELEGRAM_BOT_TOKEN"
    },
    "discord": {
      "enabled": true
    }
  },
  "gateway": {
    "mode": "local",
    "bind": "loopback"
  },
  "skills": {
    "load": {
      "extraDirs": ["/home/node/.openclaw/skills"]
    }
  }
}
```

### 6. Start OpenClaw

```bash
docker-compose up -d
```

### 7. Verify Installation

```bash
# Check containers are running
docker ps

# Check OpenClaw version
docker exec openclaw-openclaw-gateway-1 node dist/index.js --version

# Check channel status
docker exec openclaw-openclaw-gateway-1 node dist/index.js channels status
```

---

## Configuration

### Model Configuration

OpenClaw uses OpenRouter for free AI models. To scan for available working models:

```bash
docker exec openclaw-openclaw-gateway-1 node dist/index.js models scan --yes
```

**Recommended Free Models:**

| Model                                  | Speed   | Quality | Notes         |
| -------------------------------------- | ------- | ------- | ------------- |
| stepfun/step-3.5-flash:free            | Fast    | Good    | Best balance  |
| arcee-ai/trinity-mini:free             | Fastest | Decent  | Fallback      |
| nvidia/nemotron-3-super-120b-a12b:free | Slow    | Best    | Complex tasks |

### Channel Policies

**Telegram Policies:**

- `dmPolicy: "pairing"` - Requires approval for new users
- `dmPolicy: "open"` - Anyone can message
- `groupPolicy: "disabled"` - Bot ignores groups
- `groupPolicy: "open"` - Bot responds in all groups

**Discord Policies:**

- Bot responds to DMs automatically
- For channel posts, use cron jobs with `--announce` flag

---

## Channel Setup

### Telegram Setup

1. Create a bot with [@BotFather](https://t.me/BotFather)
2. Get the bot token
3. Add token to `.env` and `config/openclaw.json`
4. Restart: `docker-compose restart`
5. Message your bot - you'll get a pairing code
6. Approve pairing:

```bash
docker exec openclaw-openclaw-gateway-1 node dist/index.js pairing approve telegram YOUR_PAIRING_CODE
```

### Discord Setup

1. Create application at [Discord Developer Portal](https://discord.com/developers/applications)
2. Go to Bot section, create bot, copy token
3. Enable these Privileged Gateway Intents:
   - Message Content Intent
   - Server Members Intent
4. Generate invite URL with these permissions:
   - Send Messages
   - Read Message History
   - Use Slash Commands
5. Invite bot to your server
6. Add token to `.env`
7. Restart: `docker-compose restart`

### WhatsApp Setup (Optional)

⚠️ **Warning:** WhatsApp may restrict accounts detected as bots. Use at your own risk.

1. Enable WhatsApp in config:

```json
"channels": {
  "whatsapp": {
    "enabled": true,
    "groupPolicy": "disabled"
  }
}
```

2. Restart and link:

```bash
docker-compose restart
docker exec -it openclaw-openclaw-gateway-1 node dist/index.js channels login --channel whatsapp
```

3. Scan QR code with WhatsApp app

---

## Cron Jobs

Cron jobs allow automated posts to Discord channels at scheduled times.

### Cron Command Syntax

```bash
docker exec openclaw-openclaw-gateway-1 node dist/index.js cron add \
  --name "job-name" \
  --cron "0 7 * * *" \
  --tz "Africa/Lagos" \
  --channel discord \
  --to "CHANNEL_ID" \
  --announce \
  --message "Your prompt here"
```

### Cron Schedule Format

```
┌───────────── minute (0-59)
│ ┌───────────── hour (0-23)
│ │ ┌───────────── day of month (1-31)
│ │ │ ┌───────────── month (1-12)
│ │ │ │ ┌───────────── day of week (0-6, Sunday=0)
│ │ │ │ │
* * * * *
```

**Examples:**

- `0 7 * * *` - Daily at 7:00 AM
- `0 */4 * * *` - Every 4 hours
- `0 8,13,19 * * *` - At 8 AM, 1 PM, and 7 PM
- `30 18 * * *` - Daily at 6:30 PM

### Managing Crons

```bash
# List all crons
docker exec openclaw-openclaw-gateway-1 node dist/index.js cron list

# List with full details (JSON)
docker exec openclaw-openclaw-gateway-1 node dist/index.js cron list --json

# Remove a cron
docker exec openclaw-openclaw-gateway-1 node dist/index.js cron remove CRON_ID

# Test a channel (direct message)
docker exec openclaw-openclaw-gateway-1 node dist/index.js message send \
  --channel discord --target "CHANNEL_ID" --message "Test message"
```

### Example Cron Jobs

#### Morning Briefing (7 AM)

```bash
docker exec openclaw-openclaw-gateway-1 node dist/index.js cron add \
  --name "morning-briefing" \
  --cron "0 7 * * *" \
  --tz "Africa/Lagos" \
  --channel discord \
  --to "CHANNEL_ID" \
  --announce \
  --message "Morning briefing: weather in [City] (temperature in C), SOL/BTC/ETH prices, top crypto news, top football news, top world news."
```

#### Crypto Prices (Every 4 Hours)

```bash
docker exec openclaw-openclaw-gateway-1 node dist/index.js cron add \
  --name "crypto-prices" \
  --cron "0 */4 * * *" \
  --tz "Africa/Lagos" \
  --channel discord \
  --to "CHANNEL_ID" \
  --announce \
  --message "Get current prices for SOL, BTC, ETH. Format as a table: | Coin | Price | 24h | with prices like \$90.10 and changes like +1.59% or -2.30%. No extra text, just the table."
```

---

## Skills & Tools

### Available Built-in Tools

- **web_search** - Search the web (requires Brave API)
- **web_fetch** - Fetch webpage content
- **read** - Read files
- **exec** - Execute commands (with approval)

### Checking Skills Status

```bash
docker exec openclaw-openclaw-gateway-1 node dist/index.js doctor --fix
```

### Web Search Limitations

- Some sites block automated scraping (403 errors)
- No browser automation in Docker by default
- Sports/betting sites often block bots
- Solution: Use news sites, public APIs, or manual data input

---

## Maintenance

### Common Commands

```bash
# Start
cd ~/openclaw && docker-compose up -d

# Stop
docker-compose down

# Restart
docker-compose restart

# View logs
docker-compose logs -f

# View recent logs
docker-compose logs --tail 50

# Check status
docker exec openclaw-openclaw-gateway-1 node dist/index.js channels status
docker exec openclaw-openclaw-gateway-1 node dist/index.js cron list
```

### Updating OpenClaw

```bash
cd ~/openclaw

# Backup first
docker exec openclaw-openclaw-gateway-1 node dist/index.js cron list --json > crons-backup.json
cp -r config config-backup
cp .env .env-backup

# Update
docker-compose down
docker-compose pull
docker-compose up -d

# Run doctor
docker exec openclaw-openclaw-gateway-1 node dist/index.js doctor --fix

# Verify
docker exec openclaw-openclaw-gateway-1 node dist/index.js --version
docker exec openclaw-openclaw-gateway-1 node dist/index.js cron list
```

### Auto-Restart After Sleep/Crash

Add `restart: always` to your docker-compose.yml to auto-restart containers.

---

## Troubleshooting

### Common Issues

#### Bot Not Responding

```bash
# Check channel status
docker exec openclaw-openclaw-gateway-1 node dist/index.js channels status

# Check logs
docker-compose logs --tail 100 | grep -i error
```

#### Cron Not Posting

```bash
# Verify cron exists
docker exec openclaw-openclaw-gateway-1 node dist/index.js cron list

# Check delivery channel
docker exec openclaw-openclaw-gateway-1 node dist/index.js cron list --json | grep '"channel"'

# Test direct message
docker exec openclaw-openclaw-gateway-1 node dist/index.js message send \
  --channel discord --target "CHANNEL_ID" --message "Test"
```

#### Rate Limit Errors

Free models have rate limits. Add more fallback models:

```json
"fallbacks": [
  "openrouter/arcee-ai/trinity-mini:free",
  "openrouter/nvidia/nemotron-3-super-120b-a12b:free",
  "openrouter/openrouter/free"
]
```

#### Web Fetch Failed

```
[tools] web_fetch failed: fetch failed
[tools] browser failed: Error: No supported browser found
```

This is normal - some sites block bots. The bot will try alternative sources.

#### WhatsApp Session Logged Out

```bash
docker exec -it openclaw-openclaw-gateway-1 node dist/index.js channels login --channel whatsapp
```

Scan QR code again. Only one WhatsApp Web session can be active.

### Doctor Command

Run diagnostics and auto-fix common issues:

```bash
docker exec openclaw-openclaw-gateway-1 node dist/index.js doctor --fix
```

### Reset Everything

```bash
docker-compose down
rm -rf config/sessions* config/*.json.bak
docker-compose up -d
```

---

## Discord Channel IDs

To get a Discord channel ID:

1. Enable Developer Mode in Discord (Settings → Advanced → Developer Mode)
2. Right-click on channel → Copy ID

---

## Security Notes

⚠️ **Never commit these to public repos:**

- `.env` file
- API keys
- Bot tokens
- `config/openclaw.json` (contains bot token)

Add to `.gitignore`:

```
.env
config/
workspace/
*.bak
crons-backup.json
```

---

## License

OpenClaw is open source. Check the [official repository](https://github.com/openclaw/openclaw) for license details.

---

## Resources

- [OpenClaw Documentation](https://docs.openclaw.ai)
- [OpenClaw GitHub](https://github.com/openclaw/openclaw)
- [OpenRouter](https://openrouter.ai) - Free AI models
- [Discord Developer Portal](https://discord.com/developers/applications)
- [Telegram BotFather](https://t.me/BotFather)
