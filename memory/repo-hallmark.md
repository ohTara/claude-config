---
name: repo-hallmark
description: Hallmark design skill - makes UIs look designed, not generated
metadata:
  type: reference
---

# Hallmark Design Skill

**Repo:** `~/projects/hallmark` | **Source:** https://github.com/Nutlope/hallmark

## What It Is
A design skill for building websites/pages that "look designed, not generated." Enforces a hard floor against model defaults, deals direction so consecutive builds don't converge, one idea per screen.

## The Floor (Non-Waivable Rules)
1. Every color/font goes through a `:root` token — no literal colors past token block
2. Never `transition: all`; never animate `width`/`height`/`top`/`left`
3. Never one italic word inside roman heading
4. `overflow-x: clip` on `html` and `body` — never `hidden`, never `100vw`
5. Image-bearing grid tracks use `minmax(0, 1fr)`; display heads carry `overflow-wrap: break-word; min-width: 0`
6. Every interactive element has `:focus-visible`, appearing instantly
7. Every animation has `prefers-reduced-motion: reduce` fallback; content visible without JS
8. No invented metrics, testimonials, logo walls, case-study counts
9. No eyebrow labels, no tracked capitals/small caps — labels are body face, step smaller, sentence/lower case, untracked
10. No middle-dot meta strings, arrows glued to links, decorative status dots
11. No purple-to-blue gradients, card-in-card, emoji icons, hand-drawn browser windows
12. Hero headline, one sentence, primary action visible at 1280×800 without scroll
13. ~80 words per screen; hero = headline, one sentence, actions
14. Container capped & centered: at 1920 gutters grow, measure/grids don't
15. CSS line 1 = Hallmark stamp, then critique line, then waivers
16. Run `node <skill-dir>/scripts/sloplint.mjs <output> --render` before handoff; fix every FAIL

## Flow
0. **Pre-flight** — read project, capture signals (design.md, brand-spec, fonts, palette, running app, Inspo MCP, TOGETHER_API_KEY)
1. **Ask once** — Material (real content), Audience, Use (one action), Tone (extreme: editorial/brutalist/soft/utilitarian/luxury/playful/technical/austere)
2. **Shape** — design page from material; name job (subscribe/book/visit/attend/buy/try/sign up/hire/join/listen); read anatomy from `references/anatomy.md`
3. **Direction** — user names theme → build it; user asks custom → design freely; else deal 3 themes via `theme.mjs deal`
4. **Load** — layout.md, anatomy.md (job part), imagery.md, craft.md, genre file, theme file, gates.md §1-4
5. **Picks block** — single recital of decisions (shape, theme, chrome, hero, signature, sections, material, sweep)
6. **Build** — scaffold → tokens.css + base.css; hero first → sloplint --stage hero → hero review → sections; one idea per screen; show don't describe; page invariants; stamp
7. **Sweep** — sloplint until clean; walk J and R/J gates; finish review in fresh context; material ask; update Picks block

## Genres (Auto-Detected)
- **atmospheric** — AI tool, generative, music, video, voice, dark
- **modern-minimal** — SaaS, enterprise, API, platform, developer tool, infra, B2B
- **playful** — playful, fun, friendly, soft, kids, games, community
- **editorial** — default for most consumer/family

## Relevance for You
- **Echoes of the Crypt** — could redesign game UI/HUD with Hallmark principles
- **Web projects** — any frontend work benefits from the Floor rules
- **Portfolio/docs** — Read genre for documentation sites

## Key Commands
```
/hallmark <prompt>           # Build new page
/hallmark redesign <path>    # Full redesign keeping content/wiring
/hallmark audit <path>       # Report on existing design
```

**Perché:** Sistema design completo con "Floor" invalicabile, tema/genre dealing, Picks block per decisioni esplicite, sloplint automatizzato. Elimina "AI-looking" defaults.
**Come applicare:** Per nuove pagine web/UI, invoca `/hallmark`; per redesign esistenti usa `redesign <path>`; il Floor va applicato sempre (no waiver per punti 1-16).