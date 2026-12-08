# Telegram Automation Assistant (n8n)

An event-driven Telegram bot built with **n8n**, connected to public REST APIs and a **PostgreSQL** database running in **Docker**. The bot answers commands in real time, logs every interaction, sends a scheduled daily digest, and reports workflow failures back to Telegram.

![Main workflow](screenshots/main-workflow.png)

## Features

- **Real-time commands** via Telegram webhooks, exposed over HTTPS with Cloudflare Tunnel
  - `/vreme` – current weather in Cluj-Napoca (Open-Meteo API)
  - `/curs` – EUR exchange rate to RON and USD (Frankfurter API)
  - any other message – replies with the list of available commands
- **Message logging** – every incoming message is stored in PostgreSQL (chat id, user, command, text, timestamp)
- **Daily digest** – a scheduled workflow sends the weather forecast and the exchange rate every morning at 08:00 (Europe/Bucharest)
- **Error handling** – a dedicated error workflow sends a Telegram alert with the failed workflow, node and error message

## Architecture

```
Main workflow
Telegram Trigger → Postgres (insert) → Switch ─┬─ /vreme → HTTP Request (Open-Meteo)  → Telegram reply
                                               ├─ /curs  → HTTP Request (Frankfurter) → Telegram reply
                                               └─ other  → Telegram reply (help message)

Daily Digest workflow
Schedule Trigger (08:00) → HTTP Request (weather) → HTTP Request (exchange rate) → Telegram message

Error Handler workflow
Error Trigger → Telegram alert
```

## Tech stack

| Component | Technology |
|---|---|
| Workflow automation | n8n 2.x (self-hosted, Node.js) |
| Messaging | Telegram Bot API |
| Public HTTPS endpoint | Cloudflare Tunnel |
| Database | PostgreSQL 16 in Docker |
| External APIs | Open-Meteo, Frankfurter |

## Repository structure

```
workflows/
  Telegram Assistant - Main.json
  Telegram Assistant - Daily Digest.json
  Telegram Assistant - Error Handler.json
screenshots/
README.md
```

## Setup

### 1. Start PostgreSQL

```bash
docker run -d --name pg -e POSTGRES_PASSWORD=<your_password> -p 5432:5432 postgres:16
docker exec -it pg psql -U postgres
```

```sql
CREATE TABLE messages (
  id SERIAL PRIMARY KEY,
  chat_id BIGINT,
  username TEXT,
  command TEXT,
  message_text TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);
```

### 2. Expose n8n over HTTPS

```bash
cloudflared tunnel --url http://127.0.0.1:5678
```

### 3. Start n8n with the tunnel URL

```bash
npm install -g n8n@2
N8N_WEBHOOK_URL="https://<your-tunnel>.trycloudflare.com/" n8n start
```

### 4. Import the workflows

1. In n8n, create credentials for **Telegram API** (token from @BotFather) and **Postgres**.
2. Import the three JSON files from `workflows/` (Workflows → Import from File).
3. Replace `YOUR_CHAT_ID` in the Daily Digest and Error Handler workflows with your Telegram chat id.
4. Set *Telegram Assistant - Error Handler* as the **Error workflow** in the settings of the other two workflows.
5. Publish all three workflows.

## Screenshots

| Bot conversation | Daily digest | Error alert |
|---|---|---|
| ![Bot](screenshots/bot-commands.png) | ![Digest](screenshots/daily-digest.png) | ![Error](screenshots/error-alert.png) |

## What I learned

- Building event-driven workflows with webhooks and routing logic in n8n
- Exposing a local service securely over HTTPS for third-party webhooks
- Integrating REST APIs and mapping JSON responses with n8n expressions
- Persisting data in PostgreSQL running in Docker
- Designing scheduled jobs and centralized error handling for automations
