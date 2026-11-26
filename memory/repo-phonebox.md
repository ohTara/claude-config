---
name: repo-phonebox
description: PhoneBox - turn old Android phone into desk panel for PC monitoring, AI coding, touch controls
metadata:
  type: reference
---

# PhoneBox

**Repo:** `~/projects/phonebox` | **Source:** https://github.com/ersinkoc/phonebox

## What It Is
Pairs a full-screen **Android app** (Android 5+) with a small **desktop agent** (.NET 10, Windows/Linux/macOS). Build panel in browser-based visual editor: **137 widgets**, **30 templates**, multiple pages, live preview. Connect several phones, or switch one phone between paired computers. No root, no PhoneBox account, no cloud service required.

## What You Can Do

| Use Case | Phone Display |
|----------|---------------|
| **PC Monitoring** | CPU, GPU, RAM, disks, network, ping; charts, GPU details, process controls |
| **AI Coding** | Claude, Codex, Antigravity quotas, reset times, burn-rate forecasts; local Claude Code, Codex, OpenCode sessions (native + WSL); GitHub reviews, CI status |
| **Touch Controls** | App/URL shortcuts, key combos, macros; app audio, mic, media, OBS, system via Control Deck |
| **Everyday** | Now Playing, internet radio, clocks, weather, calendars, notes, checklists, pomodoro, timers |
| **Automation** | Webhook values/notifications, Home Assistant controls/rules reacting to computer activity |

## Key Features
- Tap AI session for model, timing, token details
- Opt-in to Codex/Claude Code/OpenCode permission prompts → **Allow/Deny/Always allow** from phone
- CodexBar integration adds quota providers + cost overview
- USB (data cable + USB debugging) or Wi-Fi pairing (no debugging needed)
- Live demo: https://ersinkoc.github.io/phonebox/

## Quick Start

**Windows 10/11 (PowerShell):**
```powershell
irm https://raw.githubusercontent.com/ersinkoc/phonebox/main/setup.ps1 | iex
```

**Linux/macOS:**
```sh
curl -fsSL https://raw.githubusercontent.com/ersinkoc/phonebox/main/setup.sh | bash
```

Setup downloads latest release, verifies SHA-256, offers missing deps + start-at-login, opens settings at `http://127.0.0.1:8765`. Can also install Android app over USB. Re-run to update/repair keeping settings/pairings.

## Architecture
- **Desktop Agent** (.NET 10) — runs on Windows/Linux/macOS, exposes local API at `:8765`
- **Android App** — full-screen panel, connects to desktop agent via USB/Wi-Fi
- **Visual Editor** — browser-based at `http://127.0.0.1:8765`, 137 widgets, 30 templates
- **No cloud** — direct local connection; USB debugging only on trusted computers

## Relevance for You
- **Old Android phone** (Vivobook era) → repurpose as desk panel for Pop!_OS Minecraft server monitoring
- **AI coding sessions** — monitor Claude Code/Codex quotas, approve permission prompts from phone
- **Server monitoring** — CPU/RAM/disk/network for `server-wtmemmico` (6GB heap, PaperMC)
- **Home Assistant integration** — automate based on server activity
- **Touch controls** — media, OBS, system controls from desk panel

## Widgets Relevant to Your Setup
- **PC Monitoring** — CPU/GPU/RAM charts, process list, disk I/O, network throughput
- **AI Coding** — Claude Code quota, reset time, burn rate, token usage per session
- **Minecraft Server** — custom webhook/widget for player count, TPS, memory usage
- **Home Assistant** — control lights, switches, scripts based on server state

**Perché:** Trasforma vecchio Android in pannello da scrivania per monitoring server, sessioni AI coding, controlli touch. Zero cloud, USB/Wi-Fi, 137 widget, editor visivo.
**Come applicare:** 1) `curl setup.sh | bash` su Pop!_OS; 2) Installa app Android via USB; 3) Configura widget: PC monitoring (CPU/RAM/disco/server MC), AI coding (Claude Code quota), Home Assistant; 4) Usa per approvare prompt permission da telefono mentre codifichi.