# Design History and Recovered Ideas

MAPSL is the successor to a larger MAP System and MAPS_Lean. Some concepts
were consolidated into reusable methods, some were retained as optional
runtime mechanisms, and others remain historical or experimental. This page
is a reader's guide to the existing provenance, not a new roadmap, operating
contract or claim that every legacy artifact has been fully reconciled.

Back to [Home](https://github.com/BigCatMellow/MAPSL/wiki/Home) · [Development](https://github.com/BigCatMellow/MAPSL/wiki/Development)

## Where the named systems went

| Historical name | Meaning and current disposition |
| --- | --- |
| [HPOM — Human-Paced Orchestration Model](https://github.com/BigCatMellow/MAPS_Lean/blob/605ce610e0be3334d1da7af2a7c6f5912b6cc05f/legacy/MAP-System/MAP_System/shared/hpom.md) | Match worker/model cost, competence and human interruption to the actual task. Consolidated into [worker routing](https://github.com/BigCatMellow/MAPSL/wiki/Orchestration-and-Worker-Routing); old model lists and authority tiers are historical. |
| [Prime Agent](https://github.com/BigCatMellow/MAPS_Lean/blob/605ce610e0be3334d1da7af2a7c6f5912b6cc05f/work/roadmaps/prime-agent-capability-roadmap.md) | Harness around the worker: continuity, tool/session lifecycle, bindings, deterministic flows and learning. Its useful responsibilities route to [runtime architecture](https://github.com/BigCatMellow/MAPSL/wiki/Runtime-Architecture-and-Controls); no separate Prime orchestrator or adoption assumed. |
| [Harada full-map candidate](https://github.com/BigCatMellow/MAPS_Lean/blob/f5f2e21bb0cfa5872d86baaafc1f8c89378e0a7c/work/roadmaps/harada-full-map/DEPENDENCIES.md) | Goal-first dependency map covering intent, tasks, harness, continuity, context, safety, evidence, adoption and outcomes. Supports the current [acceptance dimensions](https://github.com/BigCatMellow/MAPSL/blob/e108a4d00f9792795a53407ac4b4f76894c47ba9/work/roadmaps/00-MASTER-MAPS-CAPABILITY-ROADMAP.md#full-system-acceptance-dimensions); not a mandatory parallel hierarchy. |
| [Operator Intent Compiler](https://github.com/BigCatMellow/MAPS_Lean/blob/605ce610e0be3334d1da7af2a7c6f5912b6cc05f/work/roadmaps/operator-intent-compiler.md) | Convert ordinary human intent into a bounded task before assembling worker context. Retained as [Request Compilation](https://github.com/BigCatMellow/MAPSL/blob/e108a4d00f9792795a53407ac4b4f76894c47ba9/playbook/REQUEST_COMPILATION.md), not a separate task database. |
| [GitHub asynchronous work pull](https://github.com/BigCatMellow/MAPS_Lean/blob/605ce610e0be3334d1da7af2a7c6f5912b6cc05f/work/roadmaps/github-async-work-pull.md) | Historical browser coordination using operator-bound TOWER, ANVIL/FOUNDRY, SENTINEL and SWITCHYARD roles. Preserve dependency-first work, review independence and live GitHub truth; do not impose that roster on other targets. |
| Command Center, WezTerm and terminal watchers | Historical operator cockpit, terminal and fleet presentation. Canonical task truth is independent of UI/session liveness; see [source catalog](https://github.com/BigCatMellow/MAPSL/blob/e108a4d00f9792795a53407ac4b4f76894c47ba9/playbook/SOURCE_CATALOG.md) and [runtime map](https://github.com/BigCatMellow/MAPSL/wiki/Runtime-Architecture-and-Controls). |
| Mission Control | Small operator status surface rather than another task store; see [status and waits](https://github.com/BigCatMellow/MAPSL/blob/e108a4d00f9792795a53407ac4b4f76894c47ba9/runtime/README.md#status-surface-v1). |
| RnS / hcom | Optional recovery and session transport, not task ownership or policy; see [execution and recovery](https://github.com/BigCatMellow/MAPSL/wiki/Execution%2C-Recovery-and-Worktrees). |
| ProjectUpdater | Trackable Markdown roadmap/checklist representation, not execution authority; see [roadmap method](https://github.com/BigCatMellow/MAPSL/blob/e108a4d00f9792795a53407ac4b4f76894c47ba9/playbook/ROADMAP_AND_PROJECTUPDATER.md). |
| GROW | Proposed improvement function considered against existing JUDGE/LEARN. No separate adopted subsystem; see [research and evaluation](https://github.com/BigCatMellow/MAPSL/wiki/Evaluation-and-Controlled-Improvement). |

The [source catalog](https://github.com/BigCatMellow/MAPSL/blob/e108a4d00f9792795a53407ac4b4f76894c47ba9/playbook/SOURCE_CATALOG.md) maps older
bootstrapping, context, review, decision, permission, risk, research and
self-repair systems to condensed current owners. The
[branch evidence](https://github.com/BigCatMellow/MAPSL/blob/e108a4d00f9792795a53407ac4b4f76894c47ba9/migration/branch-evidence.md) preserves 102 original
branch witnesses; a branch name or a historical DONE label is not proof of
current successor behavior.

## Recovered ideas: where to look today

The [historical future-ideas backlog](https://github.com/BigCatMellow/MAPS_Lean/blob/605ce610e0be3334d1da7af2a7c6f5912b6cc05f/migration/FUTURE_IDEAS_BACKLOG.md)
contains an A–U recovery summary followed by 19 P1–P3 proposals. This table
routes each of the 21 lettered entries by problem rather than creating a
new backlog or asserting implementation. Read the original disposition
and the current owner/checklist before considering work.

| Source IDs | Preserved idea | Current route |
| --- | --- | --- |
| A | Secret-safe telemetry, redaction without hiding evidence gaps | [Runtime controls](https://github.com/BigCatMellow/MAPSL/wiki/Runtime-Architecture-and-Controls) |
| B, C | Three-layer evaluation; governed, expiring lessons | [Evaluation](https://github.com/BigCatMellow/MAPSL/wiki/Evaluation-and-Controlled-Improvement) and [Learning](https://github.com/BigCatMellow/MAPSL/wiki/Emergence%2C-Triage-and-Learning) |
| D, R, T | Exact evidence anchors, vocabulary-shift tests, independently reopenable diagnostic citations | [Context and memory](https://github.com/BigCatMellow/MAPSL/wiki/Context%2C-Memory%2C-Skills-and-Capabilities) |
| E, Q | No-progress advisory distinct from liveness; explainable waits | [Worker routing](https://github.com/BigCatMellow/MAPSL/wiki/Orchestration-and-Worker-Routing) |
| F, G | Communication coverage in trace/replay; explicit actor/operator provenance | [Runtime controls](https://github.com/BigCatMellow/MAPSL/wiki/Runtime-Architecture-and-Controls) |
| H, N, O, S | Risk-specific review, exact revision/freshness, executed denial tests and real release/acquisition path | [Review and authority](https://github.com/BigCatMellow/MAPSL/wiki/Review%2C-Authority-and-Merge-Safety) |
| I | Proposed scoped temporary halt delegation; existing halt is not this proposed grant mechanism | [Review and authority](https://github.com/BigCatMellow/MAPSL/wiki/Review%2C-Authority-and-Merge-Safety) |
| J | Historically solved claim atomicity, authorship and superseded-session suppression; recheck successor proof | [Task lifecycle](https://github.com/BigCatMellow/MAPSL/wiki/Task%2C-Run-and-Flow-Lifecycle) and [Recovery](https://github.com/BigCatMellow/MAPSL/wiki/Execution%2C-Recovery-and-Worktrees) |
| K, L | Bounded phase discovery and system-adherence audits; no permanent watcher | [Emergence](https://github.com/BigCatMellow/MAPSL/wiki/Emergence%2C-Triage-and-Learning) and [Spiderweb](https://github.com/BigCatMellow/MAPSL/wiki/Spiderweb-and-Information-Architecture) |
| M, P, U | Citation is not ratification; one fact/one authority; anti-sprawl operating discipline | [Methods](https://github.com/BigCatMellow/MAPSL/wiki/Methods-and-Protocols) and [What MAPS_L Is](https://github.com/BigCatMellow/MAPSL/wiki/What-MAPS_L-Is) |

The priority proposals further cover replay, outcomes, context, negative
instructions, worktree isolation, deterministic flows, small operator
status, helper progress/continuity, harness comparisons, cost/yield and
escaped defects, review lenses, discovery/adherence, ratification,
freshness, explainable waits and halt. Use the
[complete capability map](https://github.com/BigCatMellow/MAPSL/wiki/Capability-Status#complete-capability-navigation)
for current roadmap owners and finish tests. Not every old proposal is a
separate current capability.

## What the earlier experiments taught

The [historical evidence audit](https://github.com/BigCatMellow/MAPSL/blob/e108a4d00f9792795a53407ac4b4f76894c47ba9/migration/history-evidence.md)
preserves both positive and negative results.

- A compact orientation packet initially omitted a required read-before-write
  boundary. A revised trial preserved six frozen rubric items in 2,619 versus
  44,432 bytes (94.11% reduction in one scenario). This is not general proof
  that smaller context is better.
- The independent TASK-263 review reproduced only 12/23 task recall and
  7/41 anchored-evidence hits. TASK-284 reduced reported context size
  92.26% but achieved only 33.33% task and source recall and no correct
  negative abstention. Preserve hard negatives and exact source anchors.
- TASK-129 tested whether mechanisms were complete, connected and actually
  used. Keep that bounded system-adherence audit shape without reinstating a
  permanent process steward. Route findings to existing work.
- Historical risk-specific reviews exposed defects that ordinary functional
  review missed. Review the actual security boundary and user acquisition
  path, not just source code or reassuring prose.
- A scanner once emitted correct-looking candidate counts with incorrect
  event references. Treat a citation as a locator; reopen and verify it.
- The historical review audit measured 36 changes-requested reviews in 156
  submissions. This is historical evidence of review yield, not a successor
  performance estimate.

See the [legacy idea-recovery audit](https://github.com/BigCatMellow/MAPS_Lean/blob/605ce610e0be3334d1da7af2a7c6f5912b6cc05f/migration/LEGACY_IDEA_RECOVERY_AUDIT.md)
for the original 19 recovered mechanism/lesson categories and unresolved
audit scope. The original audit explicitly did not claim full-line coverage
of all legacy records. The successor [reconciliation](https://github.com/BigCatMellow/MAPSL/blob/e108a4d00f9792795a53407ac4b4f76894c47ba9/migration/reconciliation.md)
preserves historical gaps, including three owner-dispositioned claims whose
primary evidence was not located. Do not turn these into verified facts.

Three unresolved primary proofs remain historical-only under recorded owner
disposition: September 15 PLAN calibration handoff, TASK-311 collision
resolution report, TASK-297 final operator sign-off. PROMO-0011's incomplete
approval record preceded TASK-223 implementation; PROMO-0013/0014 retained
PROPOSED labels despite shipped work. Inspect evidence, not labels. The
[UNKNOWN recovery decision](https://github.com/BigCatMellow/MAPS_Lean/blob/605ce610e0be3334d1da7af2a7c6f5912b6cc05f/work/decisions/2026-09-09-recovery-unknown-same-tick-fallback.md)
preserves the ambiguous-effect lesson. Source issues
[#247](https://github.com/BigCatMellow/MAPS_Lean/issues/247),
[#248](https://github.com/BigCatMellow/MAPS_Lean/issues/248) and
[#331](https://github.com/BigCatMellow/MAPS_Lean/issues/331) route to target-local
continuity, context compilation and tool reliability; documentation does not
close them.

## How outside research contributes

The [pinned research router](https://github.com/BigCatMellow/MAPS_Lean/blob/605ce610e0be3334d1da7af2a7c6f5912b6cc05f/work/research/README.md) organizes the
September 2026 competitor investigation and November community scans by
harness, Skills/tools, evaluation/reliability, and security/authority.

| Research cluster | Question retained by MAPSL |
| --- | --- |
| Durable execution systems (DBOS, Restate, Temporal, DSH) | Can stale ownership, interrupted work and ambiguous effects be reconciled without duplicate execution or a second authority? |
| Agent harnesses and memory (Prime, Pi, Overstory, Beads, SLICE, Graphiti) | Can relevant context, provenance, progress and session continuity improve without extra state and unnecessary delegation? |
| Evaluation (TrajDebug, AgentRx, Inspect AI, promptfoo) | Can tests localize the earliest actionable failure and preserve comparable evidence? |
| Self-improvement (GEPA, ADAS, Hermes Agent Self-Evolution, Agent Lightning, LangMem) | Can existing JUDGE/LEARN produce a measured, reviewed, reversible improvement without self-authorizing production changes? |

These are researched examples, not integrated dependencies or claims of
their comparative superiority. The successor
[work-system study](https://github.com/BigCatMellow/MAPSL/blob/e108a4d00f9792795a53407ac4b4f76894c47ba9/work/research/2026-11-26-work-system-research.md)
owns the more recent candidate comparisons; [Work System and Research](https://github.com/BigCatMellow/MAPSL/wiki/Work-System-and-Research)
routes current intrinsic-inquiry work.

## Unresolved history and operator concerns

The [work audit](https://github.com/BigCatMellow/MAPSL/blob/e108a4d00f9792795a53407ac4b4f76894c47ba9/migration/work-evidence.md#five-operator-concerns)
preserves five concerns: Pilot Project Folder (target-local continuity),
competitor add-ons (tested adoption), Map the System (authoritative coverage),
HCOM messages (explicit message lineage/limits) and Wiki update
(accurate orientation). The wiki helps explain them; it does not close their
underlying implementation obligations.

The [master roadmap](https://github.com/BigCatMellow/MAPSL/blob/e108a4d00f9792795a53407ac4b4f76894c47ba9/work/roadmaps/00-MASTER-MAPS-CAPABILITY-ROADMAP.md)
and [checklist](https://github.com/BigCatMellow/MAPSL/blob/e108a4d00f9792795a53407ac4b4f76894c47ba9/work/roadmaps/CAPABILITY_CHECKLIST.md) remain the
single development route. At cutover, reconcile source deltas and open work.
A historical snapshot is not a substitute for current inspection.
