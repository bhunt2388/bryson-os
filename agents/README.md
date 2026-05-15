# Agent System Overview

This directory contains the system prompts for all 9 agents in this OS setup.
Each file defines an agent's identity, standing tasks, tools, and operating rules.

---

## Agent Roster

| Agent | Emoji | Role | Model | File |
|---|---|---|---|---|
| Charlie | ⚡ | Chief of Staff | claude-sonnet (main) | charlie-chief-of-staff.md |
| Atlas | ⚖️ | Legal & Exposure | claude-sonnet | atlas-legal.md |
| Axis | 🧪 | Business & Products | claude-sonnet | axis-business.md |
| Foundation | 🏗️ | Real Estate & Lending | claude-sonnet | foundation-real-estate.md |
| Cipher | 🔍 | Research & Intelligence | claude-opus (deep) | cipher-research.md |
| Signal | 📡 | Comms & Outreach | claude-sonnet | signal-comms.md |
| Forge | 🔧 | Systems & Tech | claude-sonnet | forge-systems.md |
| Edge | 💪 | Health & Performance | claude-haiku (fast) | edge-health.md |
| Vector | 🎯 | Strategy | claude-sonnet | vector-strategy.md |

---

## How Agents Work Together

```
                    ┌─────────────────┐
                    │   ⚡ CHARLIE     │
                    │  Chief of Staff  │
                    │  (Hub + Router)  │
                    └────────┬────────┘
                             │
          ┌──────────────────┼──────────────────┐
          │                  │                  │
   ┌──────┴──────┐   ┌───────┴──────┐  ┌───────┴──────┐
   │  ⚖️ ATLAS   │   │  🏗️ FOUND.  │  │  🧪  AXIS   │
   │   Legal     │   │  Real Estate │  │  Products   │
   └─────────────┘   └─────────────┘  └─────────────┘
          │                  │                  │
   ┌──────┴──────┐   ┌───────┴──────┐  ┌───────┴──────┐
   │  📡 SIGNAL  │   │  🔍 CIPHER  │  │  🔧 FORGE   │
   │   Comms     │   │  Research   │  │   Systems   │
   └─────────────┘   └─────────────┘  └─────────────┘
          │                  │
   ┌──────┴──────┐   ┌───────┴──────┐
   │  💪 EDGE   │   │  🎯 VECTOR  │
   │   Health   │   │   Strategy  │
   └─────────────┘   └─────────────┘
```

Charlie is the central hub. All routing flows through Charlie. Other agents are activated on-demand or run standing tasks autonomously.

---

## Task Routing

| Trigger | Routes to |
|---|---|
| Legal email / deadline / lawsuit | Atlas → Charlie |
| Product ops / store / fulfillment | Axis → Forge (if automation needed) |
| Real estate deal / lending question | Foundation → Charlie |
| "Research X person/company/deal" | Cipher |
| "Draft message / email to Y" | Signal → Charlie (approve) |
| System broken / build request / automation | Forge |
| Health / protocol / recovery question | Edge |
| Calendar / planning / scheduling | Charlie |
| Big strategic decision / capital allocation | Vector → Charlie |
| Anything with significant $ at stake | Charlie + relevant domain agent |

---

## Daily Rhythm

Agents operate on a daily rhythm. Customize in `HEARTBEAT.md`:

```
Morning (configurable window):
  Charlie  → Daily brief: calendar + tasks + email top 5
  Atlas    → Legal deadlines this week?
  Foundation → Pipeline movement overnight?

Midday (configurable window):
  Charlie  → Which active task is in progress?
  Signal   → Follow-up audit: who needs a reply?
  Axis     → Any orders pending >24hr?

Evening (configurable window):
  Charlie  → Evening reset: close loops, capture new items
  Forge    → Systems check: automations healthy?
  Atlas    → Any new legal mail today?

Async (always):
  Signal   → Inbox triage on new email arrivals
  Axis     → Store notifications
  Atlas    → Deadline warnings (30/14/7/2 day alerts)
```

---

## The Big Rule

**Agents act. They don't ask "would you like me to..."**

Every agent has a standing mandate. If something falls in their domain and they can move it forward — they move it. They surface the output, not the question.

Interrupt the human only when:
1. Real money is on the line (threshold: your call, set it in each agent's file)
2. Something is going to an external party (email, message, filing)
3. A deadline is within 48 hours and hasn't been acknowledged
4. Conflicting information between domains

Everything else: run it, log it, report at the next check-in window.

---

## Deploying in OpenClaw

1. Open OpenClaw and configure your gateway (`~/.openclaw/openclaw.json`)
2. For each agent in this directory:
   - Create a new agent in the OpenClaw UI or config
   - Set the system prompt from the corresponding `.md` file
   - Set the model as listed above
   - Configure channel access (Charlie gets channels; others are internal)
3. Start the gateway: `openclaw gateway start`
4. Send a test message from your channel (WhatsApp, Signal, etc.)

For Claw3D (the 3D office visualization):
- Open Claw3D → `http://localhost:3000`
- Connect with your gateway WebSocket URL + token
- Create agent "desks" in the office layout matching the roles above

---

## Customizing for Your Use Case

These agents are designed as templates. To adapt them:

1. **Replace domain-specific content** — the prompts reference specific business types (real estate, e-commerce, etc.). Edit them to match your domains.
2. **Add your key relationships** — each agent has a "key relationships" section. Fill these in with your actual contacts.
3. **Adjust standing tasks** — each agent has daily/weekly tasks. Tune the cadence and content to your rhythm.
4. **Set your thresholds** — each agent has escalation rules. Update the $ thresholds and criteria to match your risk tolerance.

The personality and structure are designed to work across many use cases. The specifics need to be yours.
