---
name: repo-t3code
description: T3 Code - open-source control plane for coding agents (Claude Code, Codex, Cursor, etc.)
metadata:
  type: reference
---

# T3 Code

**Repo:** `~/projects/t3code` | **Source:** https://github.com/pingdotgg/t3code

## What It Is
Open-source "bring-your-own-subscription" control plane for coding agents. Node WebSocket server wraps provider CLIs (Claude Code, Codex, Cursor, Grok, OpenCode, Antigravity, Kiro, Pi, Muse Code, fx, ACP agents) and serves web, desktop (Electron), and mobile (React Native) clients.

## Key Features
- **Your subscriptions** — T3 doesn't resell tokens; drives agents you're already signed into
- **Every agent in one place** — change models mid-thread, hand tasks between agents
- **Desktop, web, phone** — one server, same threads everywhere; iOS/Android apps
- **Remote ready** — local network, Tailscale, or T3 Connect (tunnel solution)
- **Git built in** — each thread in own worktree; review diff, commit, push, PR in one button
- **Performance is a feature** — measure it, treat dropped frame as bug
- **MIT licensed** — fork under your own branding (trademarks excluded)

## Architecture
- **`apps/server`** — WebSocket, event-sourced orchestration (`Orchestrator` → `EventSink` → `EffectWorker`), providers, checkpointing. Uses Effect/TypeScript.
- **`apps/web`** — React/Vite UI; `apps/desktop` wraps it (Electron); `apps/mobile` is React Native
- **`packages/contracts`** — Effect/Schema wire contracts + derived helpers
- **`packages/client-runtime`** — client connection + domain state shared by web/mobile
- **`.repos/`** — vendored read-only references (never edit; `vpr sync:repos` updates)

## Four Non-Negotiables
1. **Open at the core** — share roadmap, thinking, code; many users run forks
2. **Performance without compromise** — audit for regressions (websocket data, CSS animations, list rendering)
3. **Remote ready** — new features must support local/remote/tunnel modes
4. **Multi-surface** — web, desktop, mobile all supported

## Three Ways to Hurt Yourself
1. **Killing by pattern** — never `pkill -f`/`pgrep | kill`; your agent has worktree path in argv. Kill only PID captured at spawn, or port owner from `ss -H -ltnp` after confirming `/proc/<pid>/cwd`.
2. **Writing to live install** — `~/.t3/userdata` is real DB in use. Read/copy OK. Never start server against it, never open read-write, never clean up.
3. **Baking in origins** — never set `VITE_HTTP_URL`/`VITE_WS_URL` for dev. Dev is single-origin, Vite proxies `/api`, `/ws`, `/oauth`, `/.well-known`. Setting them bakes localhost into bundle, breaks remote.

## Hit Every Surface Checklist
- Entry points: Chat view, Settings, command palette, keybindings
- Clients: Web, desktop (Electron/IPC), mobile (React Native) — shared in `packages/client-runtime`
- Providers: Every adapter needs decision (even "not supported")
- Agents: Capabilities as service methods reachable by MCP/tools/scheduled tasks
- Contracts: Wire changes in `packages/contracts`
- Reverse states: Every way in needs way out + visibility (snooze/unsnooze)
- Connection modes: Local, remote/relay, tunnel; multi-device, multi-environment
- Languages: Translate in `apps/{web,mobile}/src/i18n/translations`
- Docs: Check if change makes existing guidance inaccurate

## Dev Workflow
- `vp i` — install (wait for `.t3/setup-running` PID)
- `vp run dev --share` — wait for `pairingUrl:`, hand full URL to user
- Test data: Always copy (never symlink) `statev2.sqlite`, refresh it
- `vp run check:changed` before push (NOT repo-wide checks)
- `vp test run <files>` + `vp run typecheck` for iteration
- Real-app Scenarios: `vp run scenarios:prove`
- Frontend changes: one integrated pass in real client (`test-t3-app` for web, `test-t3-mobile` for mobile)

## Skills Available (in `.claude/skills/`)
- `test-t3-app` — browser verification against isolated dev state
- `test-t3-mobile` — native iOS/Android via Device panel
- `launch-video` — 1920x1080 MP4 demo video from real app
- `contribution-triage` — enforce PR policy

## Relevance for You
- **Unified agent control** — run Claude Code, Codex, Cursor from one UI (web/desktop/mobile)
- **Remote access** — approve Codex/Claude steps from phone via Tailscale/T3 Connect
- **Worktree per thread** — natural fit for your git workflow
- **MCP integration** — connect outside agents over MCP
- **Performance patterns** — websocket optimization, Effect/TypeScript architecture

**Perché:** Control plane completo per agenti coding (Claude Code, Codex, Cursor, ecc.) con web/desktop/mobile, remote-ready, git worktree per thread. Sostituisce Claude Desktop/Codex App/Cursor Glass.
**Come applicare:** Installa `t3` CLI (`curl -fsSL https://t3.codes/install.sh | sh`); avvia server `t3`; connetti app mobile via Tailscale/T3 Connect; usa worktree per thread; integra agenti via MCP.