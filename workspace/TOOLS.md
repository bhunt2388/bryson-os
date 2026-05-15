# TOOLS.md - Local Notes

Skills define _how_ tools work. This file is for _your_ specifics — the stuff that's unique to your setup.

---

## What Goes Here

Things like:

- Camera names and locations
- SSH hosts and aliases
- Preferred voices for TTS
- Speaker/room names
- Device nicknames
- Local service URLs and ports
- Anything environment-specific

---

## Template — Fill In Your Setup

### Local Services

```markdown
# OpenClaw Gateway
- URL: ws://localhost:18789
- Token: (stored in ~/.openclaw/openclaw.json — never put here)

# n8n Automation
- URL: http://localhost:5678
- Username: your_username

# Claw3D (if using)
- URL: http://localhost:3000
```

### Obsidian Vault

```markdown
# Vault location
- Path: ~/Library/Mobile Documents/iCloud~md~obsidian/Documents/YOUR_VAULT_NAME
# or non-iCloud:
# Path: ~/Documents/YOUR_VAULT_NAME

# Key folders
- Dashboard: 00-Dashboard/
- Daily notes: Daily Notes/
- Projects: Projects/
```

### SSH Hosts

```markdown
# Format: alias → host, user, purpose
# home-server → 192.168.1.100, user: admin, purpose: local file server
# vps-prod → your.vps.ip, user: ubuntu, purpose: production apps
```

### Cameras / Smart Home

```markdown
# If you have cameras or smart home devices, list them here
# living-room → Main area, 180° wide angle
# front-door → Entrance, motion-triggered
```

### TTS / Voice

```markdown
# ElevenLabs voice preference (if using sag for TTS)
# Preferred voice: "Nova" (warm, clear)
# Default speaker: [speaker name or device]
```

### Devices / Hardware

```markdown
# List key devices your agent might reference
# work-mac → Mac mini (M-series), primary machine
# laptop → MacBook Pro, travel machine
```

---

## Why Separate from Skills?

Skills are shared — they come from ClawHub and shouldn't contain your personal setup details.

TOOLS.md is yours. It holds the specifics of your environment so your agents know the lay of the land without you having to explain it every session.

---

_Add whatever helps you do your job. This is your agent's cheat sheet for your setup._
