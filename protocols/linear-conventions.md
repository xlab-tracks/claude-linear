# Linear conventions

Workspace: `xlabtracks` — https://linear.app/xlabtracks

## Teams

| Team | Key | ID |
|---|---|---|
| Tech Team | TEC | `4d38a68b-1ebf-4215-af9d-4e199dadaf43` |
| Gov Team | GOV | `72f5ff7e-0b82-48d6-9f58-84be21de10a3` |

## Hierarchy

**Initiative = track** (plus cross-cutting: Outreach, Distribution) → **Project =
module** → **Milestones = module parts** (Planning & Pedagogy / Content Production /
Site Integration) → **issues + sub-issues = the work**.

## Initiatives (post-restart)

| Initiative | Target | ID | Notes |
|---|---|---|---|
| Control Track | 2026-07-19 | `d1310c8b-d4a9-4adf-9836-101533a41c93` | |
| Verification Track | — | `9dc83ec0-71e1-43db-a99e-59416a93b12e` | NO projects/tasks yet — Arya's ruling |
| Evals Track | 2026-08-16 | `d7c17100-391c-4d37-91f7-a45cd71aaea2` | |
| Meta Track | 2026-08-22 | `148a45f0-33e3-4a7d-96d3-a0ac38f8e43c` | paused until ~Aug |
| Outreach | — | `342ce1fc-2364-40c3-9acb-fa8a71ca0d39` | advisor relations; "advice comes back → open issues" lands here |
| Distribution | — | `a2b222f0-e1fd-449c-87f8-08687f37af2e` | proposal, blurbs, one-pagers |

## Control module projects

| Project | ID | Provisional target |
|---|---|---|
| M1 | `45dc2b24-81bf-46ac-8118-536c6c98ea73` | Jul 12 |
| M2 | `db923708-878a-4b75-86b0-48901f6bdf6a` | Jul 12 |
| M3 | `89ce0285-af51-4286-bf68-ad456ecf9d1d` | Jul 8 |
| M4 | `86d21bc7-cd6b-4895-9aa4-4de1c4e62ced` | Jul 12 |
| M5 | `29a57674-7438-42d9-ae60-4d660a2ab8ea` | Jul 17 |
| M6 | `1e0a1f84-6a4c-434c-9134-d5dcecdc36f1` | Jul 17 |
| M7 | `d003efbb-d18a-4ce3-967c-b51c995906f4` | Jul 19 |
| M8 | `32abbdf3-fa6b-42e3-9050-a1845152af09` | Jul 19 |

## Skeleton projects (Evals / Meta)

| Project | ID | Notes |
|---|---|---|
| Evals — Planning | `79915ed0-71a7-4587-988c-397d28c5d921` | scoping; due ~Jul 19 |
| Evals — Outreach | `953c3dab-37ef-42a3-b43b-cb69a5806894` | intentionally empty |
| Meta — Planning | `e701b8c5-b627-4b67-8504-b63197ea0f82` | paused until ~Aug 1 |
| Meta — Outreach | `461d0271-20ad-4619-8461-52a785d23368` | intentionally empty |

## Issue conventions

- Naming: `M3 · Video — script`.
- Labels (workspace): `video`, `demo`, `exercises`, `readings`, `pedagogy`, `site`,
  `review`.
- Every issue: **exactly one DRI** (assignee) + **a due date**; pair-mate is subscriber.
- Priorities: only **Urgent** (today/blocker) and **High** (this week), sparingly.
- No estimates. No cycles — project target dates carry the weekly rhythm.
- Statuses: Linear defaults (Backlog / Todo / In Progress / Done / Canceled).

## State machines

- **Video** → two issues: `Video — script` (done = Script Ready), then
  `Video — record` (done = Recorded). Record is blocked by script.
- **Demo** → per demo: `Demo: <name> — spec to Claude`, then `Demo: <name> — working`.
- Everything else = single issue, binary done.

## Review gates

Review gates are real issues assigned to Arya (label `review`), blocked by the work
they gate.

---
*Last updated: 2026-07-02 · session bootstrap (Arya's instance)*
