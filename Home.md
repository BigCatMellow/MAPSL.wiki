# MAPSL — Project Wiki

MAPS_L is a provider-neutral operating system around capable AI workers. It
combines task truth, bounded authority, orchestration, reusable methods,
verification, recovery, and durable evidence. It does not replace agent
judgment, and it is not tied to one model, provider, terminal, or user
interface.

This Wiki is the **orientation surface for a fresh agent** and an explanation
layer. It is **not an authority store** or a source of live task state. For work
in this repository, the applicable live target contract (candidate snapshot:
[`AGENTS.md`](https://github.com/BigCatMellow/MAPSL/blob/3bd713dec7aef004858b553d3b7b2a6e6faa051f/AGENTS.md)),
approved roadmap/task scope, runtime state, merged code/tests, and current
GitHub evidence take precedence.

> **Development status:** MAPSL is the controlled successor to [MAPS_Lean](https://github.com/BigCatMellow/MAPS_Lean), still a migration candidate rather than a released or cut-over system. See [Development](https://github.com/BigCatMellow/MAPSL/wiki/Development) for branch status and [Capability Status](https://github.com/BigCatMellow/MAPSL/wiki/Capability-Status) for scoped evidence.

## Start here

1. Understand [What MAPS_L Is](https://github.com/BigCatMellow/MAPSL/wiki/What-MAPS_L-Is).
2. Apply it with the [First Task Walkthrough](https://github.com/BigCatMellow/MAPSL/wiki/First-Task-Walkthrough).

Before acting, [recover live authority and state](https://github.com/BigCatMellow/MAPSL/wiki/Development#recover-live-authority-and-state).
Read only the relevant specialist page: [Methods](https://github.com/BigCatMellow/MAPSL/wiki/Methods-and-Protocols),
[Spiderweb and Information Architecture](https://github.com/BigCatMellow/MAPSL/wiki/Spiderweb-and-Information-Architecture),
[Work System and Research](https://github.com/BigCatMellow/MAPSL/wiki/Work-System-and-Research),
[Orchestration and Worker Routing](https://github.com/BigCatMellow/MAPSL/wiki/Orchestration-and-Worker-Routing),
[Runtime Architecture and Controls](https://github.com/BigCatMellow/MAPSL/wiki/Runtime-Architecture-and-Controls),
or [Capability Status](https://github.com/BigCatMellow/MAPSL/wiki/Capability-Status). The sidebar owns the complete navigation.

The candidate [docs/FIRST_RUN.md](https://github.com/BigCatMellow/MAPSL/blob/3bd713dec7aef004858b553d3b7b2a6e6faa051f/docs/FIRST_RUN.md) and other projected
repository links are **pinned snapshots**, not live authority. The normal
repository reading budget is:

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
| **Runtime-backed** | Concurrent or resumable work needs machine-enforced state | SQLite, LangGraph, run binding, Hooks, optional hcom session transport for Rise & Shine (RnS) recovery |

The existence of a runtime feature is not a reason to use it. Choose the
smallest mechanism that removes a real coordination, authority, recovery, or
verification failure mode.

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
- Production code may exist while a successor capability remains **VERIFY** or **FINISH** because
  its required real-world exercise or evidence has not occurred.

## Optional `/pilot` entry point

The repository includes a thin Agent Skill at
[`/.claude/skills/pilot/SKILL.md`](https://github.com/BigCatMellow/MAPSL/blob/3bd713dec7aef004858b553d3b7b2a6e6faa051f/.claude/skills/pilot/SKILL.md).
When a client discovers it, `/pilot` invokes the MAPS_L operating method. It is
not another authority source and does not import MAPSL-specific permission
into the target project.

---
Development preview from [documentation revision 3bd713dec7aef004858b553d3b7b2a6e6faa051f](https://github.com/BigCatMellow/MAPSL/tree/3bd713dec7aef004858b553d3b7b2a6e6faa051f). Publication does not authorize runtime cutover.
