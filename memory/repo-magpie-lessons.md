---
name: repo-magpie-lessons
description: Magpie LESSONS.md - hard-won lessons from AI-assisted development at scale
metadata:
  type: reference
---

# Magpie Lessons (AI-Assisted Development at Scale)

**Repo:** `~/projects/magpie` | **Source:** https://github.com/yetone/magpie

## Context
Magpie is an AI coding assistant with 220+ commits/day, ~170 releases/day, written/reviewed/merged by agents. LESSONS.md captures what went wrong and the rules that would have caught it.

## Key Lessons by Category

### Reproduce the Reporter's Exact Case
- **Rule:** Reproduce on their surface (GUI/TUI/CLI), provider, agent, layout. Check their goal, not a step.
- **Evidence:** #834 came back 4 times fixing only agent in screenshot; #792/#743/#791/#933 closed/reopened within hours.
- **Apply:** Before calling fixed, run exact scenario user reported.

### Build Fixtures from Reporter's Literal Bytes
- **Rule:** Use their actual data, not invented samples.
- **Evidence:** #823 "proved" Trae case with invented JSON; screenshot had no JSON. Parser grew 2 formats since.
- **Apply:** Collect real failing turns first for model-output parsers.

### Diff Every Header Against Official Client When Vendor Refuses
- **Rule:** Before retries/fallbacks, diff failing request headers vs official client.
- **Evidence:** Copilot Auto took 4 releases; cause was missing `X-GitHub-Api-Version` beside `Copilot-Session-Token`.
- **Apply:** Header diff first, then fix.

### Decide Refusal Type Before Resting Account
- **Rule:** Is refusal about account, model, or request content? Test same request on second account.
- **Evidence:** WorkBuddy "unapproved channel" counted as account fault, rested accounts for 5 days.
- **Apply:** Classify refusal → fix root cause, not symptom.

### Fix What Error Is About, Not How It's Worded
- **Rule:** Fix the underlying issue, not just the error message wording.
- **Evidence:** Zhipu 429 "余额不足" was actually wrong endpoint (Coding Plan vs pay-as-you-go).
- **Apply:** Ask why request failed, fix that, point user to fix in message.

### Scope Vendor Rules to That Vendor
- **Rule:** Don't cap every model over one vendor's report.
- **Evidence:** DeepSeek report capped all models at 272K, including Claude.
- **Apply:** Add test that another vendor's model is unchanged.

### A Restriction Covers Every Route Reaching the Guarded Thing
- **Rule:** `count_tokens` and decision models weren't covered until later fix.
- **Evidence:** Keys held to some models could reach any other via advisor tool.
- **Apply:** List all entry points, test each.

### Scope Privacy/Security Exemptions by Protocol Position, Not Key Name
- **Rule:** Tool call input written by model → exemptions by shape leak secrets.
- **Evidence:** `"signature": "DB_PASSWORD=..."` in tool args went unmasked.
- **Apply:** Limit exemption to thinking/reasoning blocks; test with protected key in tool args.

### A Security Gap a Doc Names Is an Open Bug
- **Rule:** When doc says "no Host check → DNS rebinding counts as same-origin", file issue same commit.
- **Evidence:** DNS rebinding hole documented, reproduced on main, fixed in c431225a.
- **Apply:** Doc + issue in same commit.

### A Test Never Swaps time.Local
- **Rule:** Code takes zone from its own variable; swapping `time.Local` races other tests.
- **Evidence:** TestHeldClock and testenv.Zone cleanup still open races.
- **Apply:** Give code its own zone variable; never swap global.

### Work Added to Every Request/Poll Is Costed at That Rate
- **Rule:** Put body scan after cheap checks; time on largest reply.
- **Evidence:** 24MB reply took 1m45s on every try; fixed by reading body only after failure known.
- **Apply:** Cheap checks first, expensive work only when needed.

### A New Route/Setting Runs Guard Tests That List All Routes
- **Rule:** Run `internal/cli`, `internal/gui`, `internal/gateway` whole for new routes/fields.
- **Evidence:** 6+ times in 5 days new routes left guards red; parity tests list every route.
- **Apply:** `grep -n` parity map before push.

### Flaky Tests: Find the Cause, Don't Rerun
- **Rule:** "Test that fails on main is a bug to fix now." Inject delay to reproduce.
- **Evidence:** TestPluginSOCKSProxy timeout — cause was port reuse by dead proxy. Found by injecting reuse.
- **Apply:** `git log origin/main` for commit naming that run/test. File issue with output in same commit.

### A Red on Main Has a First Bad Commit
- **Rule:** `git bisect` finds it faster than list grows.
- **Evidence:** 111 red files on main; review bisected in 2 runs, fixed in one helper.
- **Apply:** Choose GUI files by what change touches (grep selectors/words), not by name.

### One Commit, One Goal
- **Rule:** Don't answer two problems under one subject.
- **Evidence:** 6e080ca04 answered psikent AND windy under one subject naming only first.
- **Apply:** Split if goals diverge.

### A Commit's --stat Names Only Files Its Change Touched
- **Rule:** `git show --stat HEAD` after rebase — deletions in "new" files = stale tree.
- **Evidence:** Three commits took out unrelated files; `reset --soft` onto newer base caused this.
- **Apply:** Rebase the commit instead of `reset --soft`.

### A Fix That Holds Only for New Data Says What Happens to Old
- **Rule:** Every user, not just reporter.
- **Evidence:** Imported skills kept stale link; only reporter told to re-import.
- **Apply:** Migrate old data in same commit or document migration.

### Never Let Default Override User-Set Value
- **Rule:** User's explicit config wins.
- **Evidence:** Plugin preset brought every plugins.yml up once; user who ran command themselves overwritten.
- **Apply:** Check user config before applying defaults.

### Nothing Lands in Agent Config/Permissions Without User Asking
- **Rule:** Opt-in from market, never adopt automatically.
- **Evidence:** MCP server added unasked, users found deny in permissions.
- **Apply:** Offer, never adopt.

## Verification Rules
- **A fixed date in test checked against every clock code reads** — hold every clock, run TZ=UTC and far zone
- **A test waits for the state it checks, not earlier step** — read code that sets "ready", assert what's done before that sign
- **A byte-for-byte stream check allows what protocol allows** — leave out SSE comments; failure names byte where bodies part
- **A test that bounds a count runs at -cpu 1 too** — single CPU exposes extra work
- **A full run gives slow packages room** — use `-timeout 45m`
- **A quiet test log is not a hang until package's own time says so** — compare last burst time with reported seconds

## Moved to Code Standards (Seen 3+ Days)
- Record written once run ended
- One full suite on a machine at a time
- Check value gone looks past generated text
- Commit --stat names only changed files
- Red's issue read to last comment, patch taken first
- Mover's min = npm version when change lands
- One commit, one goal
- Size budget met, not raised
- Never let default override user value
- Checkout/worktree/log belongs to session that made it
- Fix reaches every sibling
- Change re-derives everything built on it
- Test failing on main = bug to fix now
- Merge only reviewed head, write what was run
- Real use before building on it
- GUI tests in both engines, narrow widths, every language

**Perché:** Lezioni concrete da sviluppo AI ad alta velocità (220 commit/giorno). Ogni lezione ha evidence specifico (PR/commit) e regola applicabile.
**Come applicare:** Prima di push: `git show --stat HEAD` (no stale tree), riproduci caso esatto utente, diff header vs client ufficiale, `git bisect` per red su main, una goal per commit, migra dati vecchi, opt-in non auto-adopt.