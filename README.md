# Telegram AI Assistant — Self-Hosted with n8n + Ollama

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Built with n8n](https://img.shields.io/badge/Built%20with-n8n-EA4B71)](https://n8n.io)
[![Powered by Ollama](https://img.shields.io/badge/Powered%20by-Ollama-000000)](https://ollama.ai)

A fully self-hosted personal AI assistant on Telegram. No OpenAI API costs, no data sent to third-party AI providers. Built with n8n, Ollama, and local LLMs.

![n8n workflow canvas](docs/workflow.png)

## What it does

This workflow turns Telegram into a personal AI assistant that can:

- **Answer questions** using a local LLM via Ollama
- **Create Google Calendar events** from natural language (_"meeting tomorrow at 3pm"_)
- **Send emails via Gmail** with AI-generated content
- **Create Google Tasks** with due dates
- **Summarize incoming emails** and push notifications to Telegram automatically
- **Remember conversation context** across messages (30-message sliding window)

Everything runs on your infrastructure. Your data never leaves your network.

---

## Architecture

```
Telegram Message
      │
      ▼
n8n Telegram Trigger
      │
      ▼
AI Agent (n8n LangChain)
      │
      ├── Ollama (local LLM) ←── tool-capable model (see "Supported models")
      ├── Simple Memory (30-message context window)
      │
      └── Tools:
           ├── Google Calendar → create events
           ├── Gmail → send emails
           └── Google Tasks → create tasks

Gmail Trigger (polling every minute)
      │
      ▼
AI Agent (email summarizer)
      │
      ▼
Telegram notification
```

---

## Prerequisites

- [n8n](https://n8n.io) self-hosted, version **1.60+** (Docker recommended)
- [Ollama](https://ollama.ai) **0.3+** running locally or on a server reachable from n8n
- A Telegram Bot Token (via [@BotFather](https://t.me/botfather))
- Google account with OAuth2 credentials (Calendar, Gmail, Tasks APIs enabled)

---

## Supported models

Not every Ollama model supports the tool/function-calling required by the n8n AI Agent. Tested combinations:

| Model | Tag | Notes |
|---|---|---|
| Qwen 2.5 | `qwen2.5:7b` | Default, good balance |
| Qwen 2.5 | `qwen2.5:14b` | Better reasoning, more RAM |
| Llama 3.1 | `llama3.1:8b` | Solid tool-calling |
| Mistral | `mistral:7b` | Lightweight |

Avoid base models without tool-calling support (e.g. plain `llama3:8b` without the `:instruct` variant) — the AI Agent will fail to invoke tools.

---

## Setup

### 1. Install Ollama and pull a model

```bash
ollama pull qwen2.5:7b
```

### 2. Configure n8n credentials

In n8n, create the following credentials:

| Credential | Type | Notes |
|---|---|---|
| Ollama | Ollama API | Point to your Ollama instance URL |
| Telegram | Telegram Bot API | Your bot token from BotFather |
| Gmail | Google OAuth2 | Enable Gmail API in Google Cloud Console |
| Google Calendar | Google OAuth2 | Enable Calendar API |
| Google Tasks | Google OAuth2 | Enable Tasks API |

### 3. Import the workflow

1. Open n8n → Workflows → **Import from File**
2. Upload [workflow.json](workflow.json)
3. Map your credentials to each of these nodes: `Telegram Trigger`, `Send a text message`, `Send a text message in Telegram`, `Gmail Trigger`, `Send a message in Gmail`, `Create an event in Google Calendar`, `Create a task in Google Tasks`, `Ollama Chat Model`.

### 4. Replace the placeholder values

The workflow ships with placeholders. Find and replace them in the nodes below:

| Placeholder | Where | How to obtain it |
|---|---|---|
| `YOUR_TELEGRAM_CHAT_ID` | **both** Telegram nodes: `Send a text message` (main flow) and `Send a text message in Telegram` (email flow) | Send `/start` to your bot, then call `https://api.telegram.org/bot<TOKEN>/getUpdates` and read `chat.id` |
| `your-email@gmail.com` | `Create an event in Google Calendar` (both `value` and `cachedResultName`) | Your Google Calendar address |
| `YOUR_GOOGLE_TASKLIST_ID` | `Create a task in Google Tasks` | [Google Tasks API: tasklists.list](https://developers.google.com/tasks/reference/rest/v1/tasklists/list) |
| `YOUR_SESSION_KEY` | `Simple Memory` | Any string; used to scope conversation memory |

### 5. Activate the workflow

Toggle the workflow to **Active**. Send a message to your Telegram bot to test.

---

## Usage examples

| You say | What happens |
|---|---|
| _"Meeting with Mario tomorrow at 2pm"_ | Creates a Google Calendar event |
| _"Remind me to call the accountant on Friday"_ | Creates a Google Task with due date |
| _"Send an email to mario@example.com about the invoice"_ | Drafts and sends email via Gmail |
| _"What's the capital of France?"_ | Answers using the local LLM |

### Screenshots

| Task creation | Inbox summary |
|---|---|
| ![Task example](docs/examples/task.png) | ![Email notification example](docs/examples/mail.png) |

---

## Email notifications

The `Gmail Trigger` polls your inbox every minute. For each new email, the AI:

1. Reads sender, subject, and body
2. Classifies category and urgency (🔴 urgent / 🟡 normal / 🟢 low)
3. Summarizes the email in 2-3 sentences
4. Sends a formatted Telegram notification highlighting required actions, amounts, or deadlines

---

## Customization

**Change the LLM model:** edit the `Ollama Chat Model` node and pick any tool-capable model.

**Change the assistant personality:** edit the `systemMessage` inside the AI Agent nodes (Italian by default — the assistant is called "Mirtillo"). Translate or rewrite as you prefer.

**Add more tools:** any n8n node exposing the `ai_tool` output can be wired into the AI Agent. n8n ships 400+ integrations.

---

## Troubleshooting

| Symptom | Cause & fix |
|---|---|
| _Ollama not reachable from n8n_ | If both run in Docker, don't use `localhost` — use the container name (e.g. `http://ollama:11434`) or `host.docker.internal` |
| _Agent answers but never calls tools_ | Model doesn't support function-calling. Switch to one listed under **Supported models** |
| _Calendar events off by hours_ | Check that `timezone` is set to `Europe/Rome` (or your zone) in n8n settings **and** in the system message of the AI Agent |
| _Gmail Trigger fires on old emails_ | On first activation n8n may pick up recent history. Use filters in the Gmail Trigger to scope to `unread` only |
| _OAuth credentials expire_ | Re-authorize in n8n → Credentials. Google refresh tokens can be revoked if unused for 6+ months |

---

## Self-hosting stack (recommended)

For a complete local AI infrastructure, combine this workflow with:

- [Ollama](https://ollama.ai) — local LLM inference
- [LiteLLM](https://github.com/BerriAI/litellm) — OpenAI-compatible proxy in front of Ollama
- [Open WebUI](https://github.com/open-webui/open-webui) — ChatGPT-like interface
- [n8n](https://n8n.io) — workflow automation

---

## Privacy & Security

- All LLM inference runs **locally** via Ollama. No prompt data is sent to external AI providers.
- Google API calls are made directly from your n8n instance — Google is the only third party involved, and only for the actions you explicitly request.
- Telegram messages transit through Telegram's servers (as with any bot).

> ⚠️ **Before publishing your own fork:** the n8n workflow export embeds your `chatId`, email, tasklist ID, and instance metadata. Always replace these with placeholders — as this repo does — before pushing to a public repository.

---

## License

[MIT](LICENSE) — free to use, modify, and distribute.

---

## Author

Built by [@bertorico](https://github.com/bertorico).

Contributions and issues welcome.
