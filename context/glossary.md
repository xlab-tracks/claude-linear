# Glossary

1–2 lines per term, for fast disambiguation in issues, task files, and content work.
Deeper treatments live in the tracks themselves.

## Control

- **schemer** — A model that fakes alignment during training/evaluation while pursuing
  misaligned goals, waiting for a good opportunity to defect.
- **seeker (reward-seeker / fitness-seeker)** — Misaligned-without-scheming failure
  modes: a reward-seeker terminally pursues high reward; a fitness-seeker pursues
  whatever traits training selects for. Not benign just because they aren't schemers.
- **spillway rewards** — Lever for seekers: offer a sanctioned channel to the reward
  they seek, so subverting the task isn't their best path to it.
- **control protocol** — The blue team's deployment-time procedure for safely getting
  work from untrusted models: monitoring, routing, auditing, resampling, shutdown rules.
- **trusted/untrusted models (U/T)** — U = the capable model that might be scheming;
  T = the weaker model trusted not to be. Control's core problem: extract U's work
  using T plus scarce human labor.
- **UvT monitoring** — Having T monitor U's outputs/actions; effectiveness is bounded
  by the capability gap.
- **capability gap** — How much stronger U is than T; drives how subtle an attack U can
  hide from T-based monitoring.
- **trusted monitoring** — T scores every U action for suspiciousness; top-scoring
  actions get audited, blocked, or replaced.
- **untrusted monitoring** — Using another copy of U as the monitor (smarter than T) —
  workable only if you defeat U-monitors-U collusion.
- **resampling** — Re-drawing a suspicious action from U (compare/replace) instead of
  executing it; the core of Ctrl-Z-style protocols.
- **factored cognition** — Splitting work into small, context-poor subtasks so no
  single untrusted call sees enough to subvert the whole.
- **CoT monitorability** — How faithfully a model's chain-of-thought exposes its actual
  reasoning to monitors; load-bearing and fragile.
- **white-box vs black-box monitoring** — Monitoring with access to model internals
  (probes, activations) vs from inputs/outputs only.
- **activation monitoring** — White-box monitoring via probes on internal activations
  to flag deceptive or malicious cognition.
- **honeypot** — A planted, convincing-but-fake opportunity to defect, used to elicit
  and catch attempts safely.
- **auditing budget** — The small fraction of actions humans can actually review;
  protocols spend it on the most suspicious actions.
- **AUROC** — Area under the ROC curve; the standard summary of how well a monitor
  separates attacks from benign actions.
- **suspiciousness threshold** — The monitor-score cutoff that triggers
  audit/block/resample; set so expected audits fit the auditing budget.
- **incriminability / catching red-handed** — Whether a caught attempt yields legible
  evidence of scheming — the pathway from control research to real-world consequences
  (undeployment, policy).
- **safety–usefulness tradeoff** — The frontier protocols are judged on: probability of
  avoiding catastrophe vs how much of U's usefulness you keep.
- **high-stakes vs low-stakes** — Whether a single action can be catastrophic and
  unrecoverable (high) vs harm only accumulating across many actions (low).
- **concentrated vs diffuse** — Whether the failure sits in a few identifiable actions
  (a backdoor) or is smeared across many small ones (sabotaged research).
- **the control graph** — The map of control settings along the high/low-stakes and
  concentrated/diffuse axes; M3's organizing object.
- **rogue deployment** — A deployment running outside the control measures (internal
  misuse or post-exfiltration); defeats monitoring entirely.
- **weight exfiltration** — Model weights leaving the lab (self-exfiltration, insider,
  cyberattack) — the standard route to a rogue deployment.
- **research sabotage** — Canonical diffuse threat: an AI doing safety R&D subtly
  degrades it (wrong conclusions, slow-walking).
- **sandbagging / exploration hacking** — Strategic underperformance: hiding
  capabilities on evals, or steering RL exploration away from behaviors the model
  doesn't want reinforced.
- **control evaluation** — Adversarial protocol test: a red team plays the scheming U
  with its best attack policy; measure the protocol's safety and usefulness.
- **arenas** — Standard agentic control settings: ControlArena, ShadeArena, BashArena,
  WebArena, the backdoored-apps dataset. M4's raw material.
- **Inspect** — UK AISI's open-source evals framework; the tooling layer for arenas and
  control experiments (logs, scorers, sandboxing).
- **RSI** — Recursive self-improvement: AI automating AI R&D — control's crunch-time
  deployment context.
- **safety case** — A structured argument that a deployment is acceptably safe; control
  evaluations are one way to back such an argument.

## Verification

- **verification (arms-control sense)** — The technical, institutional, legal, and
  diplomatic mechanisms that make AI-governance commitments credible: parties can
  confirm compliance without trusting each other.
- **MVP pause agreement** — The minimum viable agreement: for an emergency ~3-month
  pause, what could be verified ASAP with what exists today?
- **covered actors / hardware / compute** — An agreement's scope clauses: who is bound;
  which chips, clusters, and data centers; which compute uses.
- **compute / FLOP thresholds** — Quantitative training-compute triggers for reporting,
  licensing, or prohibition; currently more tractable than capability thresholds.
- **attestation** — A chip or system cryptographically proving claims about itself
  (identity, firmware, workload) to a remote verifier, anchored in a hardware root of
  trust.
- **TEE (trusted execution environment)** — Hardware-isolated enclave whose state can
  be attested; building block for confidential-but-verifiable compute (H100-class GPUs
  anchor one on-die).
- **ZKP (zero-knowledge proof)** — Proving a property of a computation without
  revealing the underlying secrets (weights, data, code).
- **proof-of-learning** — Training transcript + periodic weight snapshots that let a
  verifier re-check sampled segments by recomputation; existing schemes are fragile and
  have been spoofed.
- **telemetry verification** — Inferring what a cluster is doing from measured signals
  (power draw, utilization, interconnect traffic) to check workloads against
  declarations.
- **national technical means / intelligence layer** — A state's own sensing
  (satellites, procurement/financial tracking, SIGINT) for verifying rivals without
  their cooperation.
- **challenge inspection** — Arms-control backstop: short-notice inspection of a
  suspect site when declarations and independent evidence disagree.
- **non-compliance vs prohibited activity** — Prohibited activity = what the agreement
  bans (e.g. training runs over threshold). Non-compliance = the broader set of
  violations and evasions, including tampering with the verification mechanisms
  themselves.

## Program

- **track** — One self-paced, quarter-length course in an AI-safety subfield (Control,
  Verification, Evals, Meta): 2–4 hrs/wk over 7–9 weeks.
- **module** — One unit of a track. Done-bar this cycle: developed AND site-integrated
  (fully interactive).
- **Video I / Video II** — I: short-form, high-production, semi-animated — the only
  video type tracked now. II: long-form podcasty — not produced this cycle.
- **verifiable vs open-ended exercise** — Verifiable: checkable answer (code/math,
  e.g. compute a red-team success probability). Open-ended: free response, self-graded
  against a rubric + example solution.
- **base issue** — A standard issue from `protocols/module-playbook.md`, created by
  Arya's instance in morning planning; members' Claudes decompose it into sub-issues.
- **DRI** — Directly responsible individual: every issue has exactly one (the
  assignee); the pair-mate subscribes.
- **review gate** — A real Linear issue assigned to Arya (label `review`), blocked by
  the work it gates.
- **EOD digest** — Dated snapshot in `log/daily/YYYY-MM-DD.md`: per-person movement vs
  due dates, Linear-vs-repo push gaps, candidate tasks for tomorrow.

---
*Last updated: 2026-07-02 · session bootstrap (Arya's instance)*
