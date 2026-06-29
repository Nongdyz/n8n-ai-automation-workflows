# n8n AI Automation — Workflow Showcase

Production-style **n8n** workflows for AI automation, chatbots, and lead systems.
Each file is a complete, importable workflow (`Import from File` in n8n) with clear node names and inline mapping — ready to adapt to your stack.

> Built by an AI Automation & Workflow developer. Available for freelance/contract work — **DM for a free 15-min scope call.**
>
> 🌐 **Portfolio:** https://portfolio-zeta-two-brunkjj8am.vercel.app

---

## 📂 Workflows

### 1. [Lead Capture → AI Qualify → CRM + Slack](./01-lead-capture-ai-qualify.json)
Webhook receives a lead → GPT scores it **0–100** and returns strict JSON (`score`, `tier`, `reason`, `suggested_reply`) → hot leads (≥70) trigger an instant Slack alert **and** are logged to Google Sheets → form gets a clean JSON response.
**Use case:** stop losing hot inbound leads; sales pings within seconds.
**Stack:** Webhook · OpenAI (JSON mode) · IF · Google Sheets · Slack

### 2. [WhatsApp/Telegram AI Support Bot → FAQ + Human Escalation](./02-whatsapp-ai-support-bot.json)
Messaging trigger → an **AI Agent** answers strictly from your knowledge base (vector store) → if the answer is unknown or the customer wants a human, it auto-escalates to your support team and replies politely.
**Use case:** deflect 24/7 repetitive questions, escalate only what matters.
**Stack:** Telegram/WhatsApp · LangChain AI Agent · Vector Store (RAG) · IF

### 3. [RSS/News → AI Summarize → Auto-Post to Social](./03-content-scrape-summarize-post.json)
Runs every 6h → pulls a feed → takes top items → GPT rewrites each into an on-brand social post (hook + bullets + hashtags, ≤280 chars) → auto-posts to X and LinkedIn.
**Use case:** hands-off content engine that keeps your channels alive.
**Stack:** Schedule · RSS · OpenAI · X (Twitter) · LinkedIn

---

## 🛠️ Services
- AI agents & chatbots (RAG, structured outputs, guardrails)
- Lead-gen & CRM automation (n8n / Make / Zapier)
- API integrations & web scraping (Python)
- Workflow audits & debugging

## 📐 How I work
Scope call → fixed quote → build on a copy → demo → handover with docs. Clean, reliable, documented workflows — not spaghetti.

## 📬 Contact
Open an issue here or reach out via the link in my profile.
