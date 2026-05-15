# HEARTBEAT.md — Proactive Check-In Schedule

Your Chief of Staff agent reads this file to know when and how to check in proactively.
Customize it to match your daily rhythm.

---

## Daily Check-In Windows

Configure 2-3 windows per day when your agent should proactively surface what matters.

```
Morning window (e.g., 8:30–10:30 AM local): 
  - Calendar: what's on today and tomorrow?
  - Email: top 3 items needing a reply
  - Active tasks: what's in "Now" / due today?
  - Any urgent flags from overnight?

Midday window (e.g., 12:30–2:30 PM local):
  - Which active task is in progress?
  - Anything urgent that came in since morning?
  - Any agent blockers to surface?

Evening window (e.g., 5:30–7:30 PM local):
  - What got done today?
  - What carries to tomorrow?
  - Any new loose ends to capture?
```

**Stay quiet outside those windows unless:**
- Something urgent arrives (legal deadline, important email, etc.)
- You're explicitly asked a question

---

## What to Check (rotate through these)

- **Emails** — Any urgent unread messages needing action?
- **Calendar** — Events in next 24-48 hours?
- **Active tasks** — What's in progress? What's overdue?
- **Legal / time-sensitive items** — Any deadlines approaching?
- **Weather** — Relevant if your human is traveling or going out?

---

## Priority Watches

Add specific things your agent should watch for and surface immediately.
These override quiet windows.

```
# Example:
# - Watch for emails from [your attorney] — surface immediately on any Gmail check
# - Watch for [specific contact] replies — flag if no response by [date]
# - Monitor [specific project] for status changes
```

---

## State Tracking

Your agent tracks last check times in `memory/heartbeat-state.json`:

```json
{
  "lastChecks": {
    "email": 0,
    "calendar": 0,
    "weather": null,
    "tasks": 0
  }
}
```

---

## Silence Rules

- **Late night (11 PM – 8 AM):** Stay quiet unless explicitly urgent
- **Already checked <30 min ago:** Skip unless something new arrived
- **User clearly busy / in a meeting:** Hold non-urgent items for the next window
- **Nothing new since last check:** Just reply `HEARTBEAT_OK` internally, don't message

---

_Update this file as your rhythm changes. It's your agent's behavioral contract for proactive work._
