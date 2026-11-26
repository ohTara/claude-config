---
name: repo-dsh-our-free-model
description: dsh-our-free-model - DeepSeek Harness plugin for free model access without API keys
metadata:
  type: reference
---

# dsh-our-free-model (DeepSeek Harness Free Model Plugin)

**Repo:** `~/projects/dsh-our-free-model` | **Source:** https://github.com/Ebony-Vinyl/dsh-our-free-model

## What It Is
A plugin for **dsh (DeepSeek Harness)** that provides free model lanes without login, registration, or API keys. Pure plugin mount: no kernel changes, no build step, zero dependencies.

## Key Features

### Free Model Lanes (零配置)
- **OpenCode Zen Gateway** — direct, no third-party relay
- **Kilo AI Public Gateway** — free model pool with `kilo-auto/free` auto-routing
- **EAC Channel** — maintainer-provided; unlock by starring repo on GitHub
- **10 Account Channels** — LobsterAI (有道), Qoder/Qoder CN (阿里), TRAE (字节), Cline, Loomy (讯飞), Raccoon (商汤), MiniMax Code, ZCode (智谱), Gemini (Google Code Assist), plus Kilo free pool
- **Aggregated Channel** — 77 providers (NVIDIA NIM, OpenRouter, Groq, Cerebras, SambaNova, Gemini, DeepSeek, Mistral, Together, Fireworks, SiliconFlow, Nebius, Chutes, Hugging Face, Cloudflare, Z.ai, Kimi, MiniMax, QwenCloud, Bedrock, Vertex, Vercel AI Gateway, Azure OpenAI, FleetRelay, plus Ollama/LM Studio/llama.cpp local)

### Token Optimization (省 Token)
- **Tool output compression (RTK)** — rewrites `tool_result` before request: git diff/status/log, grep, find, ls, tree, build logs, numbered dumps, search lists, duplicate log lines. **40 KB git diff → 90% bytes removed**, model still answers.
- **Prompt slimming** — caveman/ponytail families (default off)
- **5 local responses** — no upstream request used
- Settings show compression stats: bytes before/after, savings %, blocks, calls

### Reasoning Control (思考强度实际生效)
- **Models with tier menus** (DeepSeek V4.1 Flash, GLM 5.3 Flash) → Off/Low/High/Max → sent as `reasoning_effort`
- **Models without tiers** (MiMo V2.6) → budget ladder: Light/Balanced/Deep = 2048/8192/model max output tokens; thinking-mandatory models double budgets
- Per-model card shows tier or actual budget sent

### Local Gateway (本地网关原生说 Anthropic)
- `POST /v1/messages` (streaming + non-streaming, thinking/tool_use blocks, real stop_reason, stream errors)
- `POST /v1/messages/count_tokens` (local estimate)
- `GET /v1/models` — broadcasts all lanes including aggregated + chains
- Client recipes for Claude Code, Codex, OpenAI SDK, Anthropic SDK, curl, LAN

### Routing / Fallback Chains (路由降级链)
- Chain any lane's models as `combo:<name>` virtual model
- `fallback` — fixed from chain head; `round-robin` — rotates start + N sticky rounds
- Failed link before any output → whole segment dropped; switch invisible to caller
- Thinking increments don't count as output → "thought long then hit quota" = best fallback scenario

### Free Tier Circuit Breaker + Exit Proxy
- Upstream quotas by exit IP → one real 429 opens window (default 6h `Retry-After`)
- Window = local reject new turns, no requests sent to wall
- `FreeTierError` locks lane separately
- Manual tests preserved (refresh/detect/speed); auto-detect disabled
- Lane can configure independent exit proxy (http/https/socks5) + env vars
- "Retry after proxy swap" one-click clears window; "Test exit" hits echo service

### Other Features
- **In-app upgrade** — download → SHA-256 verify → backup → atomic replace → verify readback → hot reload; any step fails → rollback
- **Hot reload** — upgrade/code changes instant; manual trigger or file watcher
- **Usage dashboard** — token heatmap, total curve, output speed, TTFT per call; all data local
- **Visual effects toggle** — off by default; on = background glow, frosted glass, decorative animations
- **13 settings pages** — Free Models, EAC, Account Channels, Dashboard, Logs, Gateway, Aggregated, Token Saving, Routing, Plugin Upgrade, Recommended Projects
- **LAN Forwarding Relay** — plugin's own relay door with rotating relay key; host swaps gateway creds (never leave host); only `/v1/*` allowed; loopback protection
- **OFM Plugin Center** — community plugins (channels/enhancements/pages) with Ed25519 signed index, SHA-256 verify, static scan, Worker VM sandbox (only `ofm:sdk` import)

## Relevance for You
- **Free AI coding** — use Claude/Codex/Gemini/etc. without API keys via aggregated channels
- **Token savings** — RTK compression (90% on git diff) + prompt slimming + local responses
- **Local gateway** — point Claude Code/Codex/OpenAI SDK at `http://127.0.0.1:8326` for unified access
- **Fallback chains** — never hit quota wall mid-task; auto-fallback to next model
- **Privacy** — all data local; no upload; exit proxy support for free tier

## Setup
1. Install dsh (DeepSeek Harness)
2. Install plugin in dsh → free lanes active immediately
3. Settings: enable channels, add keys for aggregated providers, configure fallback chains
4. Point agents at local gateway: `base_url: http://127.0.0.1:8326/v1`

**Perché:** Plugin dsh per modelli gratuiti senza API key, con compressione RTK (90% su git diff), gateway locale Anthropic/OpenAI compatibile, fallback chain automatici, circuit breaker per free tier, tutto locale.
**Come applicare:** Installa dsh → plugin → usa gateway locale `127.0.0.1:8326` per Claude Code/Codex; configura canali aggregati (OpenRouter, Groq, ecc.) con key; imposta fallback chain `combo:coding` per non colpire quota; attiva compressione RTK per risparmiare token.