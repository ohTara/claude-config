---
name: repo-impeccable
description: Impeccable design/audit skill with Rust engine for frontend anti-pattern detection
metadata:
  type: reference
---

# Impeccable Design/Audit Skill

**Repo:** `~/projects/impeccable` | **Source:** https://github.com/pbakaus/impeccable

## What It Is
A sophisticated design skill with a Rust-based engine (`impeccable` binary) for frontend design, critique, audit, polish, and animation. One skill (`impeccable`) with 24 commands.

## Architecture (v3.0+)
- **Single skill** `impeccable` with 24 sub-commands (`/impeccable polish`, `/impeccable audit`, etc.)
- **Engine binary** (Rust, Cargo workspace) — all verbs route through `scripts/impeccable` launcher
- **Rule engine in `crates/core`** — every check, browser rule adapters, visual-contrast decisions
- **WASM compilation** (`crates/wasm`) for extension, live overlay, site
- **Provider-agnostic** — generates `.claude/skills/`, `.cursor/skills/`, `.agents/skills/`, etc.

## Four Modes (Per Surface, Not Project)
| Mode | Visitor Success | Example Surfaces |
|------|-----------------|------------------|
| **Persuade** | Decides and acts | Landing pages, marketing, pricing |
| **Operate** | Completes a task | App UI, dashboards, editors, admin, settings |
| **Read** | Understands something | Docs, articles, guides, help, changelogs |
| **Experience** | Inside the work | Portfolios, galleries, showcases |

## Platform Axis (Orthogonal to Mode)
- **web** — default, no extra rules
- **ios** — loads `reference/ios.md` (Apple HIG distilled)
- **android** — loads `reference/android.md` (Material Design 3 distilled)
- **adaptive** — loads both iOS + Android refs (Flutter/RN/KMP)

## Key Commands (24 total)
- Design: `concept-seed`, `new-work`, `adapt`, `animate`, `layout`, `visualize`
- Critique: `audit`, `critique`, `polish`, `doctor`
- Utility: `init`, `document`, `context`, `pin`, `hooks`, `detect`, `telemetry`

## Anti-Pattern Detection (`impeccable detect`)
- Runs on text/HTML via Rust engine
- **Hook cost matters** — runs on every Edit/Write; measure with `cargo run --release -p impeccable-html --example rule_cost`
- Oracle tests pin behavior (`tests/oracle/`)
- Rule packs: downstream crates can add rules via `RulePack` trait

## Artifact Staleness System
- **Tier 1** (boot): `impeccable context` — cheap checks only, emits one `CONTEXT_STALE` directive
- **Tier 2** (on demand): `impeccable doctor` — git log, workspace sweep, ignore-list validation
- Findings are data: `{id, artifact, path, severity: auto|mention|route, summary, fix}`
- `doctor --fix` applies only `auto` findings

## Prose Rules (`docs/STYLE.md`)
Banned: em dashes, `load-bearing`, `highest-leverage`, `biggest unlock`, `seamless`, `robust`, `delve`, `elevate`, `empower`, `underscore`, `pivotal`, `tapestry`, `data-driven`, `reflex defaults`, `collapses into monoculture`, `in today's`, `gone are the days`, `whether you're`, `let's dive in`, `in summary`, `in conclusion`, `moreover`, `furthermore`

## Relevance for You
- **Frontend audits** — `impeccable detect` on HTML/CSS/JS for anti-patterns
- **Design work** — modes/platforms map to your projects (game UI = Operate, docs = Read)
- **Skill development** — reference for building sophisticated multi-command skills

## Build/Test
```bash
bun run build            # Source-first build
bun run build:release    # With root harness sync + engine binaries
bun run test             # Unit + static fixtures + plugin loader E2E
bun run test:live-e2e    # Full-cycle live-mode (Playwright, ~2 min)
bun run test:skill-behavior  # LLM-backed skill text verification (~5 min)
cargo test --workspace   # Rust tests (~10 min)
```

**Perché:** Skill matura con engine Rust, 4 mode × 4 platform, anti-pattern detection via hook, staleness system a 2 tier, prose validation. Reference per skill design avanzato.
**Come applicare:** `impeccable detect` su file frontend per audit; usa mode/platform per contesto; studia `SKILL.src.md` + `reference/` per pattern skill multi-comando.