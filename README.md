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

## Stop `429` & `USAGE_LIMIT_REACHED` Failures Overnight

| Option | What's Included | Delivery | Price (USD) |
|---|---|---|---|
| **Open-Source Router (This Repo)** | Core MIT 3-tier fallback template (`Ollama` → `Gemini Free Tier` → `OpenRouter :free`) | Clone now | **$0** |
| **Pro Pack (5-Workflow Bundle)** | Full 5-workflow production bundle (3-Tier AI Router + Multi-RSS Daily Digest + Idempotent Obsidian Writer + Retry/Error Alerting + 1-command Docker Compose) *(launch price through Jan 5, 2027)* | Instant digital delivery | **$19** |
| **Done-For-You 24h Custom Stack** | Ready-to-import n8n failover & digest workflows tailored to your providers and channels + 5-minute connection guide (**zero passwords or API keys ever shared**) | Within 24–48h | **$79** |

- **Free Docker & Workflow Generator:** [Stack Generator](https://lucasyurisolano-dev.github.io/n8n-obsidian-daily-digest/#stack-generator)
- **Order Pro Pack ($19) or Done-For-You Setup ($79) via PayPal USD Invoice:** [Request Instant Order](https://lucasyurisolano-dev.github.io/n8n-obsidian-daily-digest/#instant-order) *(PayPal USD invoice sent automatically; 14-day EU/UK withdrawal terms apply; zero passwords ever requested).*
- **Need a non-technical 24h landing page or Make/Zapier automation instead?** [SwiftSetup24 ($49 / $99)](https://lucasyurisolano-dev.github.io/done-for-you-24h/#instant-order)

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
