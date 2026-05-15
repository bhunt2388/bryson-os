# ⚡ Bryson OS

**A multi-agent AI operating system built on [OpenClaw](https://openclaw.ai)**

Bryson OS is a personal command infrastructure for high-output operators. It runs 9 specialized AI agents simultaneously — each owning a domain of your business and personal life — coordinated through a central Chief of Staff. You only get interrupted when something requires your judgment. Everything else runs.

> This is not a chatbot setup. This is an operating system for your life and business.

---

## What is Bryson OS?

Bryson OS is a fully configured multi-agent AI system built on the [OpenClaw](https://openclaw.ai) framework. It gives you:

- **9 permanent agents** each owning a specific domain (legal, real estate, comms, research, health, systems, strategy, business ops, and your Chief of Staff)
- **Proactive operations** — agents run standing tasks daily without being asked
- **WhatsApp / Signal as the control surface** — talk to your AI office from your phone
- **Deep integrations** — Gmail, Google Calendar, Linear, Obsidian, n8n automation, and more
- **A unified workspace** — your knowledge base, agent memory, and automation layer in one place

The philosophy: **you only touch decisions that require your judgment. Everything else runs.**

---

## Agent Roster

| Agent | Emoji | Role | What They Handle |
|---|---|---|---|
| Charlie | ⚡ | Chief of Staff | Hub agent — routes everything, holds full context, morning/midday/evening briefs, memory keeper |
| Atlas | ⚖️ | Legal & Exposure | Active lawsuits, contracts, demand letters, deadlines, attorney coordination, exposure mapping |
| Axis | 🧪 | Business & Products | E-commerce ops, store fulfillment, inventory, affiliate programs, regulatory signals, product research |
| Foundation | 🏗️ | Real Estate & Lending | Deal pipeline, lending positions, underwriting, partner relationships, capital deployment |
| Cipher | 🔍 | Research & Intelligence | Deep research, due diligence, competitive intel, regulatory deep-dives, person research |
| Signal | 📡 | Comms & Outreach | Inbox triage, email/WhatsApp drafts, follow-up cadences, relationship management |
| Forge | 🔧 | Systems & Tech | n8n automations, integrations, dashboard builds, cron jobs, system health monitoring |
| Edge | 💪 | Health & Performance | Protocols, training, recovery, peptide stack tracking, biohacking, performance optimization |
| Vector | 🎯 | Strategy | Business strategy, capital deployment decisions, macro thinking, cross-domain synthesis |

---

## Architecture Overview

### OpenClaw
[OpenClaw](https://openclaw.ai) is the AI agent gateway that powers this system. It:
- Runs a local WebSocket gateway (`ws://localhost:18789`) your agents connect through
- Routes messages from channels (WhatsApp, Signal, Telegram, etc.) to the right agent
- Manages agent sessions, memory, and tool access
- Provides a skill system for extending agent capabilities

### Agents
Each agent is a persistent AI persona with:
- A dedicated system prompt (in `agents/`)
- Access to specific tools via OpenClaw skills
- Its own workspace files and memory
- A defined set of standing tasks it runs autonomously

### Skills
Skills are modular capability packages that give agents tools. Examples: `gog` for Gmail/Calendar, `things-mac` for task management, `obsidian` for note-taking. Install from [ClawHub](https://clawhub.ai).

### Channels
Channels are how you talk to your agents. WhatsApp, Signal, Telegram, or even a web interface. Configure once in `openclaw.json`, and messages route automatically.

### Workspace
The workspace (`~/.openclaw/workspace/`) is the shared brain:
- `AGENTS.md` — operational instructions for all agents
- `SOUL.md` — persona and tone guidelines
- `MEMORY.md` — long-term curated memory
- `memory/` — daily raw notes (gitignored)
- `agents/` — individual agent system prompts

---

## Prerequisites

Before you start, you need:

- **macOS** (Apple Silicon recommended; x86 works)
- **Node.js** v18+ (`brew install node`)
- **Git** (`brew install git`)
- **An Anthropic API key** — [console.anthropic.com](https://console.anthropic.com)
- **A Perplexity API key** (optional, for web search) — [perplexity.ai](https://perplexity.ai)
- **WhatsApp** on your phone (for the primary control channel)
- **Obsidian** (optional, for the vault/brain features)
- **n8n** (optional, for automation) — [n8n.io](https://n8n.io)

---

## Step-by-Step Setup

### 1. Install OpenClaw

```bash
npm install -g openclaw
```

Verify installation:
```bash
openclaw --version
```

### 2. Clone This Repo

```bash
git clone https://github.com/YOUR_USERNAME/bryson-os.git
cd bryson-os
```

### 3. Configure Environment Variables

```bash
cp .env.example .env
```

Open `.env` and fill in your API keys and configuration. The required ones to start:
- `ANTHROPIC_API_KEY` — your Claude API key
- `OPENCLAW_TOKEN` — your gateway token (see step 4)
- `WHATSAPP_*` variables — if using WhatsApp as your channel

### 4. Set Up OpenClaw Config

```bash
cp openclaw.json.example ~/.openclaw/openclaw.json
```

Edit `~/.openclaw/openclaw.json` and replace all `YOUR_*` placeholders with your actual values. This is where agents, channels, and skills are configured.

On first run, OpenClaw will generate a gateway token:
```bash
openclaw gateway start
# Copy the token from the output → paste into openclaw.json and .env
```

### 5. Set Up Your Workspace

```bash
# Create the workspace directory
mkdir -p ~/.openclaw/workspace

# Copy workspace templates
cp -r workspace/* ~/.openclaw/workspace/
```

Then customize the key files:
- `~/.openclaw/workspace/USER.md` — fill in your name, timezone, and context
- `~/.openclaw/workspace/IDENTITY.md` — customize your Chief of Staff agent's name and persona
- `~/.openclaw/workspace/SOUL.md` — adjust tone and personality to your preference

### 6. Authenticate Google / Gmail

Install the `gog` skill CLI and authenticate:

```bash
# Install gog (included when you install the gog skill — see step 7)
gog auth add you@gmail.com --services gmail,calendar,drive,contacts
```

Follow the OAuth flow in your browser. Credentials are stored locally and never leave your machine.

### 7. Install Skills

Install each skill from ClawHub:

```bash
# Core skills
clawhub install gog                # Gmail, Calendar, Drive, Contacts
clawhub install things-mac         # Things 3 task management (macOS)
clawhub install weather            # Weather lookups
clawhub install obsidian           # Obsidian vault access
clawhub install github             # GitHub integration
clawhub install gh-issues          # GitHub Issues + PR management
clawhub install 1password          # 1Password secrets management

# Agent productivity
clawhub install adhd-assistant     # ADHD-friendly planning and task management
clawhub install auto-skill-hunter  # Discovers and installs new skills automatically
clawhub install auto-updater       # Keeps OpenClaw and skills up to date
clawhub install clawd-presence     # Always-on agent visibility display
clawhub install multi-search-engine # 16-engine web search (no API keys required)

# Automation
clawhub install taskflow           # Multi-step durable task coordination
```

### 8. Set Up Channels

Connect your messaging channels so you can talk to your agents from your phone.

See the [OpenClaw Channels documentation](https://openclaw.ai/docs/channels) for the latest setup guides for:
- **WhatsApp** (recommended primary channel)
- **Signal**
- **Telegram**

At minimum, configure one channel in `~/.openclaw/openclaw.json`.

### 9. Set Up Obsidian + iCloud (Optional)

If you want your agent's knowledge base to sync to your iPhone:

1. Install [Obsidian](https://obsidian.md) on Mac and iPhone
2. Create a new vault in your iCloud Drive:
   - Mac path: `~/Library/Mobile Documents/iCloud~md~obsidian/Documents/YOUR_VAULT_NAME`
3. Set `OBSIDIAN_VAULT_PATH` in your `.env` to this path
4. The Obsidian skill will read and write notes to this vault, which syncs automatically to your phone

### 10. Start Gateway and Verify

```bash
openclaw gateway start
```

Check status:
```bash
openclaw gateway status
```

Send a test message from WhatsApp (or your configured channel) to verify the connection.

You should get a response from Charlie within a few seconds.

---

## Skills Used

| Skill | Description | Install |
|---|---|---|
| `gog` | Gmail, Calendar, Drive, Contacts via Google CLI | `clawhub install gog` |
| `things-mac` | Add and manage Things 3 todos on macOS | `clawhub install things-mac` |
| `weather` | Current weather and forecasts | `clawhub install weather` |
| `obsidian` | Read and write Obsidian vault notes | `clawhub install obsidian` |
| `github` | GitHub issues, PRs, CI, releases | `clawhub install github` |
| `gh-issues` | Fetch issues, delegate fixes, open PRs | `clawhub install gh-issues` |
| `1password` | Sign in and read secrets from 1Password | `clawhub install 1password` |
| `adhd-assistant` | ADHD-friendly planning and task management | `clawhub install adhd-assistant` |
| `auto-skill-hunter` | Auto-discovers and installs high-value skills | `clawhub install auto-skill-hunter` |
| `auto-updater` | Daily auto-updates for OpenClaw and skills | `clawhub install auto-updater` |
| `clawd-presence` | Physical presence display for agent visibility | `clawhub install clawd-presence` |
| `multi-search-engine` | 16-engine web search (7 CN + 9 Global) | `clawhub install multi-search-engine` |
| `taskflow` | Durable multi-step task coordination | `clawhub install taskflow` |

---

## Obsidian + iCloud Setup

Your agent's knowledge base lives in Obsidian and syncs to your iPhone automatically via iCloud.

**Recommended vault structure:**
```
YOUR_VAULT_NAME/
├── 00-Dashboard/          # Agent dashboard and cache files
├── Daily Notes/           # Agent session logs (auto-written)
├── Legal/                 # Active legal matter notes
├── Real Estate/           # Deal memos and pipeline notes
├── Lending/               # Structured lending positions
├── Research/              # Cipher research outputs
└── Health/                # Edge protocol tracking
```

**Setup:**
1. Create vault at the iCloud path (see step 9 above)
2. Open Obsidian on Mac → Open vault → navigate to the iCloud path
3. Install Obsidian on iPhone → Open vault → iCloud → select same vault
4. Sync happens automatically — no plugin or subscription required

Your agents will write to this vault during sessions, and you can read everything on your phone.

---

## Gmail Integration

Gmail is connected via the `gog` skill, which uses Google OAuth 2.0.

**Setup:**
1. Create a project in [Google Cloud Console](https://console.cloud.google.com)
2. Enable Gmail API, Calendar API, Drive API, and People API
3. Create OAuth 2.0 credentials (Desktop app type)
4. Download the credentials JSON
5. Set `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` in your `.env`
6. Run: `gog auth add you@gmail.com --services gmail,calendar,drive,contacts`
7. Complete the OAuth flow in your browser

Your Signal agent will triage your inbox daily, and Atlas will watch for legal-related emails automatically.

---

## Customization Tips

**Adapt agents to your life:**
- Each agent's system prompt is in `agents/`. Edit the prompts to match your actual business domains, relationships, and priorities.
- The `USER.md` file in workspace tells agents who you are — keep it current.

**Add your own agents:**
- Duplicate any agent `.md` file in `agents/`
- Add the agent to `openclaw.json` with its system prompt path
- Assign it to the right channel(s)

**Change the primary channel:**
- Swap WhatsApp for Telegram or Signal by updating the channels config in `openclaw.json`
- Charlie works on any channel that OpenClaw supports

**Add new automations:**
- Use n8n at `http://localhost:5678` to build workflows
- Forge can help build new automations on request
- Add new cron jobs via OpenClaw's built-in scheduler

**Extend with new skills:**
- Search [ClawHub](https://clawhub.ai) for skills that match your needs
- The `auto-skill-hunter` skill will proactively suggest new ones based on your usage

---

## Community & Resources

- **OpenClaw** — [openclaw.ai](https://openclaw.ai)
- **ClawHub** (skill registry) — [clawhub.ai](https://clawhub.ai)
- **OpenClaw Discord** — [discord.openclaw.ai](https://discord.openclaw.ai)
- **Documentation** — [openclaw.ai/docs](https://openclaw.ai/docs)
- **GitHub Issues** — Open an issue on this repo for questions about this setup

---

## Contributing

This is a personal OS template. Fork it, break it, make it yours. If you build something useful, consider sharing it as a ClawHub skill.

---

*Built with [OpenClaw](https://openclaw.ai) · Designed for operators, not users.*
