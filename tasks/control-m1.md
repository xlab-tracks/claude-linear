# M1 — Introduction, overview & threat modeling

**Pair:** Arya + Coby · **Linear project:** M1 (id `45dc2b24-81bf-46ac-8118-536c6c98ea73`) · **Provisional target:** Jul 12

## Scope

Track opener: why schemers are worth consideration, control vs alignment, control
terminology, threat modeling, safety–usefulness tradeoff, downstream effects of
control.

## Status snapshot (2026-07-02)

- Exercises + readings: done.
- Video script: needs prose revision — case-against-control content moves to M2;
  expand the case-for-control mapping.
- Video: not recorded.
- Demo: WIP — this demo sparked the fully-interactive pivot.
- Site: not on site; needs implementation under the fully-interactive done-bar.

## Decisions & Arya's guidance (dated, append)

- 2026-07-02 — Fully-interactive pivot (see `log/decisions.md`): M1 script gets a
  prose revision; case-against-control moves M1 → M2; M1 needs site implementation.

## Linear issue IDs (created 2026-07-02)

| Issue | What | DRI · due (provisional) |
|---|---|---|
| TEC-97 | Script — prose revision | Coby · Jul 8 |
| TEC-108 | Video — record (blocked by TEC-97) | Coby · Jul 12 |
| TEC-6 | Demo — spec to Claude | Done |
| TEC-7 | Demo — working (In Progress at creation) | Arya · Jul 10 |
| TEC-98 | Implement module on platform (interactive) | TBD (Arya) · Jul 12 |
| TEC-109 | Walkthrough / QA (blocked by TEC-98) | TBD (Arya) · Jul 12 |

Prior work closed 2026-07-02: TEC-1/3/11 (script v1), TEC-2/4/5 (TM I–III exercises).

## Make readings interactive (created 2026-07-05)

Parent TEC-120 (`M1 · Make readings interactive`, DRI Coby · due Jul 6, milestone
Content Production, label `readings`). One sub-issue per reading in TM I–III — each =
intersperse inline exercises / discussion prompts / demo hooks through the reading. All
due Jul 6, label `readings`, Content Production milestone.

| Issue | Reading | Section | DRI |
|---|---|---|---|
| TEC-121 | The case for ensuring powerful AIs are controlled | TM I | Arya |
| TEC-122 | Original control paper (AI Control, 2312.06942) | TM I | Coby |
| TEC-123 | Prioritizing threats for AI control (Greenblatt) | TM II | Coby |
| TEC-124 | Planning for Extreme AI Risks (Clymer) | TM II | Coby |
| TEC-125 | Ten people on the inside (Shlegeris) | TM II | Coby |
| TEC-126 | Catching AIs red-handed | TM III | Arya |
| TEC-127 | Efficient tradeoffs & the safety–usefulness tradeoff model | TM III | Coby |

Readings sourced from the M1 planning doc TM I–III sections. The interactive-conversion
design for "The case for control" (control property, control-eval red/blue sim, catching
red-handed, scrutability, trusted/untrusted taxonomy) is sketched in that doc's
"The case for Control" section.

## Links

- Planning doc: https://docs.google.com/document/d/1UCcp3yfXaDssZeagm56bkvL6bMX-Pa_2gFKoMqsKP6w
- Track outline: https://docs.google.com/document/d/1VVgazBlx3Gp8dGpT_yX8qaf_zpiIMzWcJafz_5YG-Wc
- Curated readings: Central Doc, "[Claude] Control Framework" section
  (https://docs.google.com/document/d/1PmonFjSvjIkIVmwK5WJ12hLoHwoeiwZfHVaHhXdOjTU)

## Open questions

- Whether to have a case against control section in the video, and if not, then what other threat-modelling content should we be including?
---
*Last updated: 2026-07-05 · added "Make readings interactive" TEC-120..127 (Arya's instance)*
