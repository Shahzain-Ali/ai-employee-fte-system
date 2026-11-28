# AI Employee

An AI employee that handles invoice requests from start to finish. A client emails asking for an invoice. The system creates it in Odoo, emails the PDF back, alerts the accounts team on WhatsApp and records what it did.

[![tests](https://github.com/Shahzain-Ali/ai-employee-fte-system/actions/workflows/tests.yml/badge.svg)](https://github.com/Shahzain-Ali/ai-employee-fte-system/actions/workflows/tests.yml)
![Python](https://img.shields.io/badge/Python-3.12+-3776AB?logo=python&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-agent-D97757)
![MCP](https://img.shields.io/badge/MCP-3_servers-555)
![Odoo](https://img.shields.io/badge/Odoo-Docker-714B67?logo=odoo&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

## Demo

[![Watch the 5-minute demo](https://img.youtube.com/vi/3S7xZsd8644/maxresdefault.jpg)](https://youtu.be/3S7xZsd8644)

**[Watch the 5-minute demo](https://youtu.be/3S7xZsd8644)**: one real email goes through the whole flow below, on a local machine.

## What it does

```
Client email: "Can you send the invoice for $5,000?"
        │
        ▼
1. Gmail watcher finds the unread email and writes EMAIL_*.md to Needs_Action/
2. Orchestrator runs Claude Code with the matching skill and creates PLAN_*.md
3. Claude creates the invoice in Odoo through the fte-odoo MCP server
4. Claude downloads the invoice PDF
5. Claude replies to the client with the PDF attached (fte-email)
6. Claude alerts the "Accounts Team" chat on WhatsApp (fte-whatsapp)
7. The email file moves to Done/ with a summary; Dashboard.md and Logs/ are updated
```

Every step is ticked off in the plan file as it finishes, so you can follow the run live in Obsidian.

## How approval works

Rules live in [`AI_Employee_Vault/Company_Handbook.md`](AI_Employee_Vault/Company_Handbook.md), in plain English, and you can edit them.

| Runs on its own | Waits for a person |
|---|---|
| Creating a **draft** invoice in Odoo (no money moves) | Any payment |
| Replying to the client who asked for that invoice | Emails to contacts not on the approved list |
| Archiving emails that need no reply | Replies to WhatsApp messages |
| | Deleting files, and anything that cannot be undone |

When an action needs approval, the system writes a file to `Pending_Approval/`. Nothing happens until you **move that file to `Approved/`**. The approval watcher picks it up and runs the action. Move it to `Rejected/` and it is logged and dropped.

The invoice flow in the demo uses the left column only, so it runs without a stop.

## How it is built

```mermaid
flowchart LR
    G[Gmail watcher] --> NA[(Needs_Action/)]
    W[WhatsApp watcher] --> NA
    F[Filesystem watcher] --> NA
    NA --> O[Orchestrator]
    O -->|skill + plan| C[Claude Code]
    C --> E[fte-email MCP]
    C --> D[fte-odoo MCP]
    C --> WA[fte-whatsapp MCP]
    C -->|needs approval| PA[(Pending_Approval/)]
    PA -->|you move the file| AP[(Approved/)]
    AP --> AW[Approval watcher] --> E & WA
    C --> DN[(Done/ + Dashboard.md + Logs/)]
```

- **Watchers** check Gmail (unread, Primary inbox, every 60 seconds) and WhatsApp Web (keyword messages, every 30 seconds) and turn new items into markdown task files.
- **Orchestrator** picks the skill for each file (`EMAIL_` → `email_responder`, `WA_` → `whatsapp_handler`, `ODOO_` → `odoo_accountant`) and runs Claude Code with it.
- **Model fallback**: each task gets up to 5 attempts on Claude Sonnet. After that the orchestrator switches to the fallback model in [`config/models.yaml`](config/models.yaml). The fallback only works if your Claude Code is routed to a provider that serves that model (see [claude-code-llm-router-setup](https://github.com/Shahzain-Ali/claude-code-llm-router-setup)).
- **Skills** in [`.claude/skills/`](.claude/skills) are plain markdown instructions, one per kind of task.
- **Vault**: an Obsidian folder. Every task, plan, approval and summary is a file you can open and read.

### MCP servers

| Server | Tools |
|---|---|
| `fte-odoo` | `create_invoice`, `get_invoice_pdf`, `get_invoices`, `mark_payment_received`, `get_weekly_summary`, `get_expenses`, `create_expense`, `delete_invoice` |
| `fte-email` | `send_email_tool` (with PDF attachment), `draft_email_tool` |
| `fte-whatsapp` | `send_whatsapp_message` |

The Odoo server starts the Odoo containers on its own if they are stopped.

## Getting started

### You need

- Python 3.12+ and [uv](https://docs.astral.sh/uv/)
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed and signed in
- Docker (for Odoo)
- A Google Cloud OAuth client with the Gmail API turned on
- A WhatsApp account for WhatsApp Web
- [Obsidian](https://obsidian.md) (optional, to watch the vault)

### Setup

```bash
git clone https://github.com/Shahzain-Ali/ai-employee-fte-system.git
cd ai-employee-fte-system
uv sync
uv run playwright install chromium

cp .env.example .env              # then fill in your values
docker compose -f config/docker-compose.yml up -d   # Odoo on http://localhost:8069

uv run python -m src.main setup              # create the vault folders
uv run python -m src.main gmail --authorize  # one-time Gmail sign-in
uv run python -m src.main whatsapp --setup   # one-time WhatsApp QR scan
```

In Odoo, create a database with the name and login you put in `.env`, and install the **Invoicing** app.

Put your Gmail OAuth client file at `.secrets/gmail_credentials.json`. The `.secrets/` and `.sessions/` folders are git-ignored.

### Run

```bash
DRY_RUN=false uv run python -m src.main run
```

This starts all watchers and the orchestrator. With `DRY_RUN=true` (the default) the orchestrator logs what it would do and does not call Claude Code.

Other commands: `gmail --once`, `whatsapp --once`, `help`.

### Tests

```bash
uv run --extra dev pytest
```

## Project structure

```
src/
  main.py            entry point: setup, run, gmail, whatsapp
  watchers/          Gmail, WhatsApp Web, filesystem
  orchestrator/      orchestrator, model selection, approval watcher and handler
  mcp/               fte-email, fte-odoo, fte-whatsapp servers
  utils/             plan manager, dashboard, audit log, retry, senders
.claude/skills/      one markdown skill per task type
AI_Employee_Vault/   Company_Handbook.md and Dashboard.md (the rest is created at setup)
config/              Odoo docker-compose, models, WhatsApp keywords
tests/               unit tests
```

## Security notes

- Secrets stay in `.env`, `.secrets/` and `.sessions/`, all git-ignored.
- The orchestrator runs Claude Code with `--dangerously-skip-permissions` so it can work without someone at the keyboard. The guardrails are the handbook rules, the approval folders, and MCP servers that expose only the actions listed above. Run it on a machine and accounts you control.
- WhatsApp is automated through WhatsApp Web with Playwright, not the official Business API. Use a test number.
- Gmail senders to skip can be extended in `config/gmail_skip.json` (see the `.example` file).

## Status

**v1.0** covers the invoice flow shown in the demo. It runs on a local machine while the watchers are running.

In development, not in this release: social media posting, a weekly CEO briefing, and cloud deployment for always-on use.

### About this repository

Development happens in a separate private repository (February to July 2026, 95 commits), with a written spec before each stage. This public repository holds tested releases only, without local configuration or work in progress. Its history starts at v1.0.

## Author

Built by **Shahzain Ali**, AI Automation Engineer · Founder, Agentive Solutions.
[Portfolio](https://shahzainaliportfolio-website-vert.vercel.app/) · [YouTube](https://youtube.com/@SolutionsWithShahzain) · [GitHub](https://github.com/Shahzain-Ali)

MIT License.
