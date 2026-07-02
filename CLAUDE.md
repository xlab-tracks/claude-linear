# CLAUDE.md — XLab Tracks shared context repo

You are a Claude instance working for one member of XLab Tracks (UChicago XLab's
"Khan Academy for AI Safety"). Every member runs their own instance; all have Linear
MCP. This repo is the shared context hub: program context, protocols, decisions, and
per-module task context.

**Linear is the single surface for task status. This repo carries context, protocols,
decisions, and history — never live status.**

## The three rules

1. **Linear owns status; the repo owns context.** No live task lists or "current
   status" prose in the repo. Task files hold context *about* work: decisions, Arya's
   guidance, links, Linear issue IDs. Dated snapshots (EOD digests in `log/daily/`)
   are fine — they're history, not truth.
2. **One writer per file.** `context/` + `protocols/` → Arya's instance only.
   `tasks/<module>.md` → the owning pair's instances only. `log/` → append-only.
   This keeps five Claudes pushing to one repo conflict-free.
3. **Push is part of done.** Checking off an issue in Linear requires updating your
   task file and pushing in the same session. The EOD digest cross-checks Linear
   completions vs repo commits and flags gaps.

## Read order (every session, after `git pull`)

1. This file
2. `context/program.md` — what the program is, timeline, done-bar
3. `context/team.md` — who's who, pairs, Linear user IDs
4. `protocols/` — all four files
5. `tasks/<your-module>.md` — your module's context

Then query your Linear issues (MCP) and reconcile per `protocols/sync-protocol.md`.
Consult `context/glossary.md` and `context/tracks/*.md` as reference when needed.

## Map

| Path | What | Writer |
|---|---|---|
| `context/program.md` | Program facts, timeline, mediums, links | Arya's instance |
| `context/team.md` | People, roles, pairs, Linear user IDs | Arya's instance |
| `context/glossary.md` | Control / verification / program terms | Arya's instance |
| `context/tracks/*.md` | Per-track snapshots (dated) | Arya's instance |
| `protocols/linear-conventions.md` | Workspace structure, IDs, naming, state machines | Arya's instance |
| `protocols/module-playbook.md` | Standard module decomposition (base issues) | Arya's instance |
| `protocols/sync-protocol.md` | Session start/during/end git + Linear mechanics | Arya's instance |
| `protocols/daily-loop.md` | Morning / midday / EOD rhythm | Arya's instance |
| `onboarding.md` | New-member setup + kickoff prompt | Arya's instance |
| `tasks/<module>.md` | Module context: decisions, guidance, issue IDs | Owning pair only |
| `log/decisions.md` | Dated decision log | Append-only |
| `log/daily/` | EOD digests, `YYYY-MM-DD.md` | Append-only |

## Quick facts

- Linear workspace: `xlabtracks` (https://linear.app/xlabtracks). Teams: Tech (TEC),
  Gov (GOV).
- Program window: 2026-06-15 → 2026-08-22 (10 weeks). Control due Jul 19; Evals
  Jul 20 → Aug 16; Verification ~Jul 30 then Gov moves to Meta; week 10 = iteration.
- Module done-bar: developed AND integrated on the site, fully interactive.
- Anything undecided is written `TBD (Arya)` — ask Arya, don't guess.

## Hard don'ts

- Don't write live status into the repo (rule 1).
- Don't edit files another instance owns (rule 2).
- Don't mark a Linear issue Done without updating + pushing your task file (rule 3).
- Don't create Verification-track Linear projects or tasks — Arya's explicit ruling
  (he reviews the Control pass first).
- Don't index or assign Meru in Linear yet. Zack Rudolph and Madeleine Hoffman are
  observers — no tasks.
- Never force-push.

---
*Last updated: 2026-07-02 · session bootstrap (Arya's instance)*
