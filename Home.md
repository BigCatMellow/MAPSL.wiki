# MAPSL — Project Wiki

MAPS_L is a provider-neutral operating system around capable AI workers. It
combines task truth, bounded authority, orchestration, reusable methods,
verification, recovery, and durable evidence. It does not replace agent
judgment, and it is not tied to one model, provider, terminal, or user
interface.

This Wiki is the **orientation surface for a fresh agent** and an explanation
layer. It is **not an authority store** or a source of live task state. For work
in this repository, current
[`AGENTS.md`](https://github.com/BigCatMellow/MAPSL/blob/985148e86fcdf605166fe75977923d9316d5da1d/AGENTS.md),
approved roadmap/task scope, runtime state, merged code/tests, and current
GitHub evidence take precedence.

> **Development status:** MAPSL is the controlled successor to [MAPS_Lean](https://github.com/BigCatMellow/MAPS_Lean), still a migration candidate rather than a released or cut-over system. See [Development](https://github.com/BigCatMellow/MAPSL/wiki/Development) for branch status and [Capability Status](https://github.com/BigCatMellow/MAPSL/wiki/Capability-Status) for scoped evidence.

## Start here

- New to the system: [What MAPS_L Is](https://github.com/BigCatMellow/MAPSL/wiki/What-MAPS_L-Is)
- Keeping project knowledge connected: [Spiderweb and Information Architecture](https://github.com/BigCatMellow/MAPSL/wiki/Spiderweb-and-Information-Architecture)
- Full work system: [Work System and Research](https://github.com/BigCatMellow/MAPSL/wiki/Work-System-and-Research)
- Reasoning and planning: [THINK and PLAN](https://github.com/BigCatMellow/MAPSL/wiki/Methods-and-Protocols#think-and-plan)
- Implementation: [Runtime Architecture and Controls](https://github.com/BigCatMellow/MAPSL/wiki/Runtime-Architecture-and-Controls)
- Multi-agent work: [Orchestration and Worker Routing](https://github.com/BigCatMellow/MAPSL/wiki/Orchestration-and-Worker-Routing)
- Need to understand the method/protocol structure: [Methods and Protocols](https://github.com/BigCatMellow/MAPSL/wiki/Methods-and-Protocols)
- Want a practical example: [First Task Walkthrough](https://github.com/BigCatMellow/MAPSL/wiki/First-Task-Walkthrough)
- How MAPSL is tested and improved: [Evaluation and Controlled Improvement](https://github.com/BigCatMellow/MAPSL/wiki/Evaluation-and-Controlled-Improvement)
- Why the framework evolved: [Design History and Recovered Ideas](https://github.com/BigCatMellow/MAPSL/wiki/Design-History-and-Recovered-Ideas)
- Need current development status: [Development](https://github.com/BigCatMellow/MAPSL/wiki/Development)
- Need to know whether a capability is actually complete: [Capability Status](https://github.com/BigCatMellow/MAPSL/wiki/Capability-Status)
- Working in this repository: follow
  [`docs/FIRST_RUN.md`](https://github.com/BigCatMellow/MAPSL/blob/985148e86fcdf605166fe75977923d9316d5da1d/docs/FIRST_RUN.md)

The normal repository reading budget is:

```text
target authority + approved roadmap/task + one relevant MAPS_L method
```

Do not read the whole Wiki or repository as a prerequisite.

## The system in one view

```text
human owner approves objective and permission envelope
                         |
                         v
orchestration operator recovers truth and selects bounded work
                         |
             acts or dispatches agent slots
                         |
                         v
              evidence returns to operator
                         |
       reconcile -> verify/review -> continue or stop
```

The operator owns the parent outcome. A worker owns only its bounded task.
**Delegation transfers execution, never ownership.** A finished child task is a
reconciliation point, not proof that the larger project is complete.

## Operating depths

Use only as much MAPS_L as the work needs.

| Depth | Appropriate use | Typical mechanisms |
| --- | --- | --- |
| **Method-only** | Small or single-agent work | objective, DONE condition, boundary, verification, one playbook method |
| **Orchestrated** | Multi-task, multi-agent, or long-lived work | roadmap, bounded workers, task records, handoffs, independent review |
| **Runtime-backed** | Concurrent or resumable work needs machine-enforced state | SQLite, LangGraph, run binding, Hooks, optional hcom session transport for RnS recovery |

The existence of a runtime feature is not a reason to use it. Choose the
smallest mechanism that removes a real coordination, authority, recovery, or
verification failure mode.

## Core pages

- [What MAPS_L Is](https://github.com/BigCatMellow/MAPSL/wiki/What-MAPS_L-Is) — purpose, concepts, and responsibility boundaries
- [Methods and Protocols](https://github.com/BigCatMellow/MAPSL/wiki/Methods-and-Protocols) — how global authority, reusable methods, important
  subprotocols, and project-specific procedures fit together
- [Task, Run and Flow Lifecycle](https://github.com/BigCatMellow/MAPSL/wiki/Task%2C-Run-and-Flow-Lifecycle) — task states, immutable runs, and every
  current `maps flow` verb
- [Execution, Recovery and Worktrees](https://github.com/BigCatMellow/MAPSL/wiki/Execution%2C-Recovery-and-Worktrees) — session lineage, guarded recovery,
  lease expiry, and Git worktree enforcement
- [Context, Memory, Skills and Capabilities](https://github.com/BigCatMellow/MAPSL/wiki/Context%2C-Memory%2C-Skills-and-Capabilities) — context plans, trust classes,
  progressive Skill loading, manifests, and known enforcement limits
- [Review, Authority and Merge Safety](https://github.com/BigCatMellow/MAPSL/wiki/Review%2C-Authority-and-Merge-Safety) — independent review, operators,
  release checks, and the mandatory merge route
- [Emergence, Triage and Learning](https://github.com/BigCatMellow/MAPSL/wiki/Emergence%2C-Triage-and-Learning) — cross-root synthesis, improvement
  capture, recurrence handling, and frozen regression cases
- [Spiderweb and Information Architecture](https://github.com/BigCatMellow/MAPSL/wiki/Spiderweb-and-Information-Architecture) — meaningful relationships, lifecycle, provenance, and retrieval cost
- [Operator and Developer Tools](https://github.com/BigCatMellow/MAPSL/wiki/Operator-and-Developer-Tools) — installation, tests, housekeeping and common operator surfaces

The three complementary guides cover the overall [work system](https://github.com/BigCatMellow/MAPSL/wiki/Work-System-and-Research), [worker orchestration](https://github.com/BigCatMellow/MAPSL/wiki/Orchestration-and-Worker-Routing), and [runtime architecture](https://github.com/BigCatMellow/MAPSL/wiki/Runtime-Architecture-and-Controls). The [method map](https://github.com/BigCatMellow/MAPSL/wiki/Methods-and-Protocols#method-map) routes to every canonical playbook owner.

## Rules that prevent common failures

- Capability is not permission.
- Evidence outranks prose, summaries, and confidence.
- Forward-relevant knowledge should have meaningful relationships, not become isolated or duplicated. See [Spiderweb](https://github.com/BigCatMellow/MAPSL/wiki/Spiderweb-and-Information-Architecture).
- SQLite owns mutable task truth; Markdown records human-readable intent and
  evidence. Do not maintain a second hand-edited task database.
- LangGraph recommends routes; it does not create scope or authority.
- hcom transports messages and controls sessions; it does not own task truth.
- RnS recovers known active work; it does not invent or reassign work.
- A context plan assembles what may be read. It is not the same as delivering
  that context to a provider session.
- An open PR or proposal is not current behavior.
- Production code may exist while a capability remains **IN PROGRESS** because
  its required real-world exercise or evidence has not occurred.

## Optional `/pilot` entry point

The repository includes a thin Agent Skill at
[`/.claude/skills/pilot/SKILL.md`](https://github.com/BigCatMellow/MAPSL/blob/985148e86fcdf605166fe75977923d9316d5da1d/.claude/skills/pilot/SKILL.md).
When a client discovers it, `/pilot` invokes the MAPS_L operating method. It is
not another authority source and does not import MAPSL-specific permission
into the target project.

---
Development preview from [documentation revision 985148e86fcdf605166fe75977923d9316d5da1d](https://github.com/BigCatMellow/MAPSL/tree/985148e86fcdf605166fe75977923d9316d5da1d). Publication does not authorize runtime cutover.
