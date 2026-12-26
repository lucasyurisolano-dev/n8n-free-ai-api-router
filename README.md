# n8n Free AI API Router (Ollama → Gemini Free Tier → OpenRouter `:free`)

Self-hosted **n8n v1.x** workflow that routes every AI request across **three $0/month providers with automatic failover** — so your automations never break on rate limits and never burn paid OpenAI credits.

```mermaid
flowchart LR
  A[POST /webhook/free-ai-router] --> B[1. Local Ollama $0]
  B -- OK --> E[Unified JSON Response]
  B -- Offline / Timeout --> C[2. Google Gemini Free Tier]
  C -- OK --> E
  C -- Rate Limited --> D[3. OpenRouter :free Models]
  D --> E
```

| Option | What You Get | Price | Order / Access |
| :--- | :--- | :--- | :--- |
| **Free MIT Repo** | 1 starter n8n workflow JSON + `docker-compose.yml` | **$0** | Included in this repo |
| **Complete 5-Workflow Pro Pack** | All 5 production n8n JSONs (Email Triage, Lead Scoring, Telegram AI Bot, Obsidian Digest, 3-Tier Free AI Router) + Obsidian Starter Vault + Prompt Pack + Setup Guide | **$19 USD** (Launch Price until Jan 5, 2027) | [Instant Order via PayPal Invoice](https://lucasyurisolano-dev.github.io/n8n-obsidian-daily-digest/#instant-order) |
| **Done-For-You 48h Setup** | Complete 5-Workflow Pack + custom install & wiring of 1 workflow on your self-hosted stack | **$79 USD** (one-time) | [Book 48h Setup](https://lucasyurisolano-dev.github.io/n8n-obsidian-daily-digest/#instant-order) |

> **Zero subscriptions.** Pay via PayPal Invoice. Includes 14-day EU/UK withdrawal notice. Need a non-technical 24h landing page or Zapier/Make migration instead? See [SwiftSetup24 ($49 / $99)](https://lucasyurisolano-dev.github.io/done-for-you-24h/#instant-order).

## Why use this?
- **Zero monthly AI API bills:** prioritizes local **Ollama** first, then falls back to **Gemini Free Tier** and **OpenRouter `:free`**.
- **Single webhook endpoint:** call `POST /webhook/free-ai-router` from any n8n workflow, Telegram bot, email triage flow, or script.
- **Drop-in JSON:** import `n8n-free-ai-api-router.json` directly into self-hosted n8n v1.x in under 2 minutes.

## Quick Start (3 Minutes)

```bash
git clone https://github.com/lucasyurisolano-dev/n8n-free-ai-api-router.git
cd n8n-free-ai-api-router
cp .env.example .env
docker compose up -d
```

1. Open n8n at `http://localhost:5678`.
2. Import **`n8n-free-ai-api-router.json`** (or grab the ready-to-import ZIP from [Releases](https://github.com/lucasyurisolano-dev/n8n-free-ai-api-router/releases/tag/v1.0.0)).
3. Activate the workflow and test the router:

```bash
curl -X POST http://localhost:5678/webhook/free-ai-router \
  -H "Content-Type: application/json" \
  -d '{"prompt":"Summarize self-hosted n8n benefits in 3 bullet points."}'
```

## Want the Full 5-Workflow Automation Stack?
This free router powers the **[New Year 2027 AI + n8n + Obsidian Automation Bundle](https://lucasyurisolano-dev.github.io/n8n-obsidian-daily-digest/#instant-order)**:

- **01 · AI Email Triage** (IMAP → JSON classifier → Telegram urgent alert + draft reply)
- **02 · Lead Capture & AI Scoring** (Webhook → validation → 1–100 score → Notion database)
- **03 · Private Telegram AI Assistant** (Allowlist guard → Free AI Router → clean reply)
- **04 · Obsidian Daily Digest Auto-Filer** (also free in [n8n-obsidian-daily-digest](https://github.com/lucasyurisolano-dev/n8n-obsidian-daily-digest))
- **05 · Free-Tier Multi-Provider AI Router** (this repo)
- **+ Ready-to-use Obsidian Starter Vault** (4 folders, templates, 3 reusable prompts) & 10-min setup guide.

👉 **[Get the full 5-Workflow Bundle — $19 Launch Price (until Jan 5)](https://lucasyurisolano-dev.github.io/n8n-obsidian-daily-digest/#instant-order)** or **[Book 48h Done-For-You Setup — $79](https://lucasyurisolano-dev.github.io/n8n-obsidian-daily-digest/#pricing)**.

## License
MIT License — free for personal and commercial self-hosted use.
