# n8n Production Blueprints

Battle-tested, copy-ready n8n workflow templates engineered for B2B automation, lead qualification, AI agents, and operational reliability.

Every template in this repository is built to run on both **n8n Cloud** and **self-hosted n8n** using native core and LangChain nodes—without fragile community-node dependencies, hardcoded secrets, or broken JSON schemas.

Live interactive demos and architecture tools: [ai-fullstack-portfolio-ten.vercel.app](https://ai-fullstack-portfolio-ten.vercel.app)

---

## Included Workflows

| # | Template | Business Problem Solved | Core Nodes | File |
|---|---|---|---|---|
| 01 | **Inbound AI Lead Qualifier & Router** | Cleans messy webhook data, scores buyer intent with an AI Agent, and routes hot leads instantly while returning a structured API response. | Webhook, Code, AI Agent, OpenAI Chat Model, IF, Telegram, Respond to Webhook | [01-ai-lead-qualification-crm-router.json](workflows/01-ai-lead-qualification-crm-router.json) |
| 02 | **B2B Website Lead Enrichment & Outreach Drafter** | Fetches a prospect's website, strips HTML cleanly, extracts public contact emails and social links, and drafts a tailored outreach brief. | Manual Trigger, Set, HTTP Request, Code, AI Agent, OpenAI Chat Model | [02-website-to-b2b-lead-enrichment-pipeline.json](workflows/02-website-to-b2b-lead-enrichment-pipeline.json) |
| 03 | **Stateful Telegram AI Support & Handoff Bot** | Answers incoming Telegram user questions with sliding-window conversation memory and escalates high-intent or urgent requests to an admin channel. | Telegram Trigger, Code, IF, AI Agent, OpenAI Chat Model, Window Buffer Memory, Telegram | [03-telegram-ai-support-and-lead-bot.json](workflows/03-telegram-ai-support-and-lead-bot.json) |
| 04 | **Competitor Watchdog & Daily Digest** | Polls competitor RSS/Atom feeds on a daily schedule, filters articles from the last 24 hours, summarizes product shifts, and sends a morning brief. | Schedule Trigger, Code, HTTP Request, IF, AI Agent, OpenAI Chat Model, Telegram | [04-competitor-watchdog-and-daily-digest.json](workflows/04-competitor-watchdog-and-daily-digest.json) |
| 05 | **Global Workflow Error Guardian** | Catches failed executions across your n8n instance, classifies outage severity, dispatches instant Telegram ops alerts, and posts to a central log webhook. | Error Trigger, Code, IF, Telegram, HTTP Request | [05-webhook-error-guardian-and-retry-router.json](workflows/05-webhook-error-guardian-and-retry-router.json) |

---

## Quick Start (Import in 30 Seconds)

1. Download or copy the raw JSON of any file inside [`workflows/`](workflows/).
2. Open your **n8n** workspace and create a new workflow.
3. Click the **three-dot menu (`...`)** in the top-right corner and select **Import from File** (or press `Ctrl+V` / `Cmd+V` with the JSON copied).
4. Read the yellow **Overview Sticky Note** in the top-left corner of the canvas for node-specific setup steps.
5. Attach your own n8n credentials (OpenAI API, Telegram Bot API, etc.) and run a test execution.

---

## Environment Variables Used

None of these templates contain API keys or private IDs. Where environment-level IDs are referenced, they use n8n `$env` expressions so you can swap staging and production safely:

| Variable | Used In | Description |
|---|---|---|
| `SALES_TELEGRAM_CHAT_ID` | `01`, `04` | Target Telegram chat, group, or channel ID for lead/digest notifications |
| `ADMIN_TELEGRAM_CHAT_ID` | `03` | Human escalation channel ID for support handoffs |
| `OPS_TELEGRAM_CHAT_ID` | `05` | Operations channel ID for workflow failure alerts |
| `ERROR_LOG_WEBHOOK_URL` | `05` | Optional external endpoint (Supabase, Notion proxy, Slack, or custom logger) |

> **Self-hosted note:** Make sure `N8N_BLOCK_ENV_ACCESS_IN_NODE` is not blocking `$env` access if you prefer environment variables, or simply replace the `$env.*` expression with your literal chat ID string inside the node parameters.

---

## Architecture Standards

Every workflow in this repo follows the **n8n Creator Template Checklist**:
- Top-left overview Sticky Note (`### How it works`, `### Setup`, `### Customization`).
- Grouped section Sticky Notes separating ingestion, AI reasoning, and action stages.
- Defensive Code nodes with explicit fallbacks for malformed webhook payloads or non-JSON LLM responses.
- Strict separation between logic and credentials (`pinData` clean, zero embedded secrets).

---

## Custom Automation & Rescue Sprints

Maintained by **Ali Mahmoud** — AI & Full-Stack Automation Engineer.

If you need a custom n8n pipeline, CRM integration, AI agent with tool calling, or want to connect an existing Next.js / Lovable / Bolt app to reliable backend automation:
- **Live Interactive Demos & Security Tools:** [https://ai-fullstack-portfolio-ten.vercel.app](https://ai-fullstack-portfolio-ten.vercel.app)
- **GitHub:** [https://github.com/Ali-mahmoud830](https://github.com/Ali-mahmoud830)
