# Skills

Skills are modular capability packages that extend what your agents can do.
Install them from [ClawHub](https://clawhub.ai) using the `clawhub` CLI.

---

## How Skills Work

1. A skill adds new tools or capabilities to your agents
2. Skills are installed globally and available to all agents (unless scoped)
3. Each skill has a `SKILL.md` that the agent reads to understand how to use it
4. Skills are separate from your workspace — you can update skills without losing your config

---

## Recommended Skills for This OS

### Core Productivity

**`gog` — Google Workspace**
Gmail, Calendar, Drive, and Contacts via a clean CLI.
Signal uses this for inbox triage. Charlie uses it for calendar. Foundation uses it for deal-related emails.
```bash
clawhub install gog
```
After install: `gog auth add you@gmail.com --services gmail,calendar,drive,contacts`

---

**`things-mac` — Things 3 Task Management** *(macOS only)*
Add, update, list, and search Things 3 todos from your agents.
Charlie uses this for task capture. Edge uses it for protocol reminders.
```bash
clawhub install things-mac
```
Requires Things 3 installed on macOS. No additional config.

---

**`obsidian` — Obsidian Vault Access**
Read and write notes in your Obsidian vault. This is how agents build your knowledge base.
Atlas maintains legal matter notes. Foundation maintains deal memos. Charlie writes daily logs.
```bash
clawhub install obsidian
```
Configure vault path in `openclaw.json` or via the skill config.

---

**`weather` — Weather & Forecasts**
Current weather, rain, temperature, and forecasts for any location.
Charlie uses this during morning briefs if you're traveling or have outdoor plans.
```bash
clawhub install weather
```
Requires an OpenWeatherMap API key (free tier works).

---

### Developer & Automation

**`github` — GitHub Integration**
Issues, PR status, CI logs, comments, reviews, releases, and API queries via `gh`.
Forge uses this for any infrastructure or build work tracked in GitHub.
```bash
clawhub install github
```
Requires GitHub CLI (`gh`) installed and authenticated.

---

**`gh-issues` — GitHub Issues + PR Management**
Fetch issues, delegate fixes to subagents, open PRs, and watch CI.
Best for active software projects where Forge is driving development.
```bash
clawhub install gh-issues
```

---

**`taskflow` — Durable Multi-Step Task Coordination**
Coordinate long-running, multi-step tasks as a single durable job.
Forge uses this for complex build tasks. Charlie uses it for multi-day workflows.
```bash
clawhub install taskflow
```

---

### Agent Intelligence

**`adhd-assistant` — ADHD-Friendly Planning**
Daily planning, task breakdown, time management, prioritization, and routine management.
Great if you want more structured help with task execution and focus.
```bash
clawhub install adhd-assistant
```

---

**`auto-skill-hunter` — Proactive Skill Discovery**
Automatically discovers and installs high-value skills based on what you're working on.
Set it and let it find gaps in your agent capabilities.
```bash
clawhub install auto-skill-hunter
```

---

**`auto-updater` — Automatic Updates**
Keeps OpenClaw and all installed skills up to date daily.
Runs via cron, checks for updates, applies them, and messages you with a summary.
```bash
clawhub install auto-updater
```

---

**`clawd-presence` — Agent Presence Display**
Shows a live display of what your agent is doing — useful for always-on visibility.
Good for a dedicated monitor or small display next to your workspace.
```bash
clawhub install clawd-presence
```

---

**`multi-search-engine` — 16-Engine Web Search**
Search across 16 engines (7 Chinese + 9 global) without API keys.
Includes privacy engines and WolframAlpha knowledge queries.
```bash
clawhub install multi-search-engine
```

---

### Security

**`1password` — 1Password Secrets Management**
Sign in to 1Password CLI, read secrets, inject credentials.
Forge uses this to securely access API keys without hard-coding them.
```bash
clawhub install 1password
```
Requires 1Password app installed and CLI authenticated: `op signin`

---

## Installing Everything at Once

```bash
clawhub install gog things-mac obsidian weather github gh-issues taskflow adhd-assistant auto-skill-hunter auto-updater clawd-presence multi-search-engine 1password
```

---

## Finding More Skills

Browse the full registry at [clawhub.ai](https://clawhub.ai) or search:

```bash
clawhub search [keyword]
```

The `auto-skill-hunter` skill will also proactively suggest new skills based on your usage patterns.
