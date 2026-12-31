# n8n Production Blueprints

Battle-tested, copy-ready n8n workflow templates engineered for B2B automation, lead qualification, WhatsApp & Telegram AI assistants, e-commerce recovery, vector RAG ingestion, and operational reliability.

Every template in this repository is built to run on both **n8n Cloud** and **self-hosted n8n** using native core and LangChain nodes—without fragile community-node dependencies, hardcoded secrets, or broken JSON schemas.

Live interactive demos and security/ROI tools: [ai-fullstack-portfolio-ten.vercel.app](https://ai-fullstack-portfolio-ten.vercel.app)

---

## Included Workflows (9 Production Blueprints)

| # | Template | Business Problem Solved | Core Nodes | File |
|---|---|---|---|---|
| 01 | **Inbound AI Lead Qualifier & Router** | Cleans messy webhook data, scores buyer intent (`1`–`100`) with an AI Agent, and routes hot leads instantly while returning a structured API response. | Webhook, Code, AI Agent, OpenAI, IF, Telegram, Respond to Webhook | [01-ai-lead-qualification-crm-router.json](workflows/01-ai-lead-qualification-crm-router.json) |
| 02 | **B2B Website Lead Enrichment & Outreach Drafter** | Fetches a prospect's homepage, strips HTML cleanly, extracts public contact emails and social links, and drafts a tailored outreach brief. | Manual Trigger, Set, HTTP Request, Code, AI Agent, OpenAI | [02-website-to-b2b-lead-enrichment-pipeline.json](workflows/02-website-to-b2b-lead-enrichment-pipeline.json) |
| 03 | **Stateful Telegram AI Support & Handoff Bot** | Answers incoming Telegram user questions with sliding-window conversation memory (`chatId`) and escalates urgent or human-requested threads. | Telegram Trigger, Code, IF, AI Agent, OpenAI, Window Buffer Memory, Telegram | [03-telegram-ai-support-and-lead-bot.json](workflows/03-telegram-ai-support-and-lead-bot.json) |
| 04 | **Competitor Watchdog & Daily Digest** | Polls competitor RSS/Atom feeds daily, filters articles from the last 24 hours in pure JS, summarizes product shifts, and sends a morning brief. | Schedule Trigger, Code, HTTP Request, IF, AI Agent, OpenAI, Telegram | [04-competitor-watchdog-and-daily-digest.json](workflows/04-competitor-watchdog-and-daily-digest.json) |
| 05 | **Global Workflow Error Guardian** | Catches failed executions across your n8n instance, classifies outage severity, dispatches instant Telegram ops alerts, and posts to an audit log webhook. | Error Trigger, Code, IF, Telegram, HTTP Request | [05-webhook-error-guardian-and-retry-router.json](workflows/05-webhook-error-guardian-and-retry-router.json) |
| 06 | **WhatsApp Cloud API AI Booking & Qualifier** | Parses Meta Cloud API webhooks, maintains per-number session memory, replies via Graph API, and alerts sales when booking intent appears. | Webhook, Code, IF, AI Agent, OpenAI, Window Buffer Memory, HTTP Request, Telegram | [06-whatsapp-cloud-ai-qualifier.json](workflows/06-whatsapp-cloud-ai-qualifier.json) |
| 07 | **E-Commerce VIP Order & Cart Recovery** | Normalizes Shopify/WooCommerce order events, alerts fulfillment on VIP (`>= $150`) orders, and drafts recovery messages for abandoned carts. | Webhook, Code, IF, Telegram, AI Agent, OpenAI, Respond to Webhook | [07-ecommerce-order-ai-recovery.json](workflows/07-ecommerce-order-ai-recovery.json) |
| 08 | **Supabase pgvector RAG Document Pipeline** | Splits long Markdown/text documents into overlapping 900-char chunks, generates OpenAI `text-embedding-3-small` vectors, and upserts to Supabase REST. | Webhook, Code, HTTP Request (OpenAI + Supabase), Respond to Webhook | [08-rag-knowledge-chunking-pipeline.json](workflows/08-rag-knowledge-chunking-pipeline.json) |
| 09 | **Automated Freelance Job Radar & Pitch Bot** | Polls the n8n Community Jobs JSON API hourly, deduplicates seen listings, scores skill fit via AI, and dispatches a Telegram alert with a ready pitch. | Schedule Trigger, HTTP Request, Code, AI Agent, OpenAI, IF, Telegram | [09-freelance-job-radar-and-telegram-pitcher.json](workflows/09-freelance-job-radar-and-telegram-pitcher.json) |

---

## Standard Pipeline Architecture

Every workflow separates deterministic JavaScript normalization from probabilistic AI reasoning and external delivery:

```mermaid
flowchart LR
    T[Trigger: Webhook / Schedule / Bot / Error] --> N[Code Node: Clean & Validate Payload]
    N --> G{Guardrail / Filter}
    G -->|Valid| A[AI Agent or Embeddings API]
    A --> M[(Memory / Vector / CRM)]
    A --> D[Telegram / Meta Graph / Webhook Response]
    G -->|Skip / Low Priority| S[Safe Nurture or Silent Exit]
    D -. On Failure .-> E[05 Global Error Guardian]
```

---

## Quick Start (Import in 30 Seconds)

1. Download or copy the raw JSON of any workflow inside [`workflows/`](workflows/).
2. Open your **n8n** workspace and create a new workflow.
3. Click the **three-dot menu (`...`)** in the top-right corner and select **Import from File** (or paste directly into the canvas).
4. Read the yellow **Overview Sticky Note** in the top-left corner for required credentials and variables.
5. Test webhook-based flows immediately using the sample curl commands in [`samples/`](samples/README.md).

---

## Environment Variables Used

None of these templates contain API keys or private IDs. Where environment-level configuration is referenced, `$env` expressions are used:

| Variable | Used In | Description |
|---|---|---|
| `SALES_TELEGRAM_CHAT_ID` | `01`, `04`, `06`, `07`, `09` | Target Telegram chat, group, or channel ID for lead, VIP order, job radar, or digest notifications |
| `ADMIN_TELEGRAM_CHAT_ID` | `03` | Human escalation channel ID for Telegram support handoffs |
| `OPS_TELEGRAM_CHAT_ID` | `05` | Engineering/ops channel ID for global failure alerts |
| `ERROR_LOG_WEBHOOK_URL` | `05` | Optional external endpoint (Supabase, Notion proxy, Slack, or custom logger) |
| `WHATSAPP_PHONE_NUMBER_ID` | `06` | Meta Business Cloud API Phone Number ID |
| `WHATSAPP_ACCESS_TOKEN` | `06` | Meta Graph API Bearer token |
| `OPENAI_API_KEY` | `08` | OpenAI API Bearer key for `text-embedding-3-small` |
| `SUPABASE_URL` | `08` | Supabase project base URL (`https://your-ref.supabase.co`) |
| `SUPABASE_SERVICE_ROLE_KEY` | `08` | Supabase service role key for `pgvector` REST ingestion |

> **Self-hosted note:** Verify that `N8N_BLOCK_ENV_ACCESS_IN_NODE` is not restricting `$env` access on your instance, or replace `$env.*` expressions directly inside the node settings with n8n custom variables or credentials.

---

## Architecture & Creator Standards

Every workflow in this repo passes automated validation against the **n8n Creator Template Checklist**:
- Top-left overview Sticky Note (`100`–`300` words with `### How it works`, `### Setup`, and `### Customization`).
- Labeled section Sticky Notes separating intake, AI processing, and delivery stages.
- Defensive Code nodes with explicit fallbacks for malformed payloads or non-JSON LLM responses.
- Clean `pinData` and zero embedded secrets or community-node lock-in.

---

## Custom Automation & Rescue Sprints

Maintained by **Ali Mahmoud** — AI & Full-Stack Automation Engineer.

If you need a custom n8n pipeline, CRM integration, WhatsApp/Telegram bot, RAG system, or want to fix and deploy an existing Next.js / Lovable / Bolt / Cursor codebase:
- **Live Interactive Demos & Security Scanner:** [https://ai-fullstack-portfolio-ten.vercel.app](https://ai-fullstack-portfolio-ten.vercel.app)
- **GitHub:** [https://github.com/Ali-mahmoud830](https://github.com/Ali-mahmoud830)
