# Claude Connectors – Summary

## What Are Connectors?
Give Claude access to your **real tools & data** — so it can read, act, and collaborate using your actual information instead of starting from scratch.

---

## Powered By MCP (Model Context Protocol)
> Think of MCP like **USB-C for AI** — a universal standard for connecting Claude to any app through one consistent interface.

---

## Two Types of Connectors

| Type | How It Works | Examples |
|---|---|---|
| **Web Connectors** | Cloud services via browser | Gmail, Google Drive, Notion, Slack, Asana, Stripe |
| **Desktop Extensions** | Runs locally via Claude Desktop App | Local files, Figma, browser automation |

---

## Key Capabilities
Claude can **read, search, create, update, and execute tasks** across connected apps — depending on permissions granted.

---

## Setup (Web Connector – 4 Steps)
1. Go to `claude.ai/directory` → find connector
2. Click **Connect** → Authenticate with your credentials
3. **Grant permissions** (review carefully)
4. Test → *"Can you access my [tool name]?"*

> Desktop Extensions → Requires **Claude Desktop App** → Settings > Extensions > Install

---

## Practical Use Cases

| Category | Example Prompt |
|---|---|
| **Project Mgmt** (Asana, Jira) | "What are my highest priority tasks due this week?" |
| **Communication** (Slack, Gmail) | "Find the email thread about the vendor contract" |
| **Docs** (Notion, Drive) | "Summarize last week's product review meeting notes" |
| **Business** (Stripe, Salesforce) | "Show me revenue trends for the past quarter" |

---

## Security – Key Points
- ✅ **Scoped access** — Claude only gets permissions you explicitly grant
- ✅ **Claude sees what you see** — no access beyond your own data
- ✅ **Revocable anytime** — disconnect via Claude settings or the third-party app
- ⚠️ Only install connectors from **trusted sources**

---

## Connectors vs Skills vs Projects

| | Projects | Skills | Connectors |
|---|---|---|---|
| **Role** | Store knowledge | Execute processes | Access live data & tools |
| **Think of it as** | *What you know* | *How you work* | *Where your data lives* |