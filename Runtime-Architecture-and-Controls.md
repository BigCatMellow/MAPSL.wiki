# Runtime Architecture and Controls

The optional runtime supports durable task truth, deterministic eligibility,
evidence and recovery. This map is an orientation to the candidate's
implementation, not a security guarantee or an assertion that every seam is
wired into ordinary operation. Back to [Home](https://github.com/BigCatMellow/MAPSL/wiki/Home).

## Components and boundaries

| Component | Responsibility and source |
| --- | --- |
| Task state | SQLite [TaskStore](https://github.com/BigCatMellow/MAPSL/blob/3bd713dec7aef004858b553d3b7b2a6e6faa051f/runtime/state/store.py), claims, leases, review, immutable evidence and lifecycle. |
| Routing | [Routing](https://github.com/BigCatMellow/MAPSL/tree/3bd713dec7aef004858b553d3b7b2a6e6faa051f/runtime/routing) recommends eligible work; optional LangGraph stores separate checkpoints. |
| Decision | [DecisionBroker](https://github.com/BigCatMellow/MAPSL/blob/3bd713dec7aef004858b553d3b7b2a6e6faa051f/runtime/decision/README.md) ranks eligible choices only. |
| Policy | [Policy](https://github.com/BigCatMellow/MAPSL/tree/3bd713dec7aef004858b553d3b7b2a6e6faa051f/runtime/policy) checks explicit flags, approvals, capabilities and dispatch halt. |
| Harness | [Harness service](https://github.com/BigCatMellow/MAPSL/blob/3bd713dec7aef004858b553d3b7b2a6e6faa051f/runtime/harness/service.py), normalized provider operations, bindings and Hooks. |
| Communication | [hcom adapter and lineage](https://github.com/BigCatMellow/MAPSL/blob/3bd713dec7aef004858b553d3b7b2a6e6faa051f/runtime/communication/README.md), messages/session transport only. |
| Recovery | [RnS](https://github.com/BigCatMellow/MAPSL/blob/3bd713dec7aef004858b553d3b7b2a6e6faa051f/runtime/recovery/README.md), bounded recovery of known sessions. |
| Helpers | [Bounded helpers](https://github.com/BigCatMellow/MAPSL/blob/3bd713dec7aef004858b553d3b7b2a6e6faa051f/runtime/helpers/README.md), task-scoped one-shot work. |
| Context and Skills | [Context Builder](https://github.com/BigCatMellow/MAPSL/blob/3bd713dec7aef004858b553d3b7b2a6e6faa051f/runtime/context_builder.py), [delivery](https://github.com/BigCatMellow/MAPSL/blob/3bd713dec7aef004858b553d3b7b2a6e6faa051f/runtime/context_delivery.py) and [Skills](https://github.com/BigCatMellow/MAPSL/tree/3bd713dec7aef004858b553d3b7b2a6e6faa051f/runtime/skills). |
| Environment | [Environment spec, fingerprint and validation](https://github.com/BigCatMellow/MAPSL/tree/3bd713dec7aef004858b553d3b7b2a6e6faa051f/runtime/environment), compatibility and bound observations. |
| Integrity | [Run manifests, scope and budgets](https://github.com/BigCatMellow/MAPSL/blob/3bd713dec7aef004858b553d3b7b2a6e6faa051f/runtime/integrity/README.md). |
| Evidence and evaluation | [Run Record](https://github.com/BigCatMellow/MAPSL/blob/3bd713dec7aef004858b553d3b7b2a6e6faa051f/runtime/run_record.py), [evaluation](https://github.com/BigCatMellow/MAPSL/tree/3bd713dec7aef004858b553d3b7b2a6e6faa051f/runtime/evaluation), outcomes and frozen cases. |
| Learning | [Operational learning](https://github.com/BigCatMellow/MAPSL/blob/3bd713dec7aef004858b553d3b7b2a6e6faa051f/runtime/operational_learning.py), scoped reviewed guidance. |
| Operator visibility | [Status](https://github.com/BigCatMellow/MAPSL/blob/3bd713dec7aef004858b553d3b7b2a6e6faa051f/runtime/status.py), [wait projection](https://github.com/BigCatMellow/MAPSL/blob/3bd713dec7aef004858b553d3b7b2a6e6faa051f/runtime/wait_projection.py), trace and [NO_PROGRESS advisory](https://github.com/BigCatMellow/MAPSL/blob/3bd713dec7aef004858b553d3b7b2a6e6faa051f/runtime/no_progress.py). |

[Runtime README](https://github.com/BigCatMellow/MAPSL/blob/3bd713dec7aef004858b553d3b7b2a6e6faa051f/runtime/README.md) and [Control Plane](https://github.com/BigCatMellow/MAPSL/blob/3bd713dec7aef004858b553d3b7b2a6e6faa051f/playbook/CONTROL_PLANE.md)
own details and the connected workflow. State, recommendations, evidence and
transport must remain distinct.

## Connected operating trace (illustrative)

```text
Target contract + human objective / permission
→ recover reality → THINK if needed → PLAN / DONE → task / AGI
→ eligible action, dependencies, policy and halt
  method-only: execute → verify → reconcile parent
  optional runtime:
    TaskStore + routing → context / Skill admission + environment
    → atomic claim / immutable run (flow start STOPS)
    → separately authorized provider launch / explicit session binding
    → guarded context delivery if armed → bounded execution
    → exact-run submission / optional validation
    → independent exact-subject review / release check if applicable
    → task verdict → operator reconciles parent / next action
    interruption: inspect lease / run / environment; bounded recovery
    later outcome: trace → triage → frozen case → comparison
    → reviewed guidance / decision → next context and planning arc
```

This is not one executable command or universal enforcement claim. Dispatch
requires approved task/claim; recovery compatible environment and policy;
imported Skills trust/capability; review independent identity/exact subject;
comparison real configuration and outcome evidence. Spiderweb links records
without creating authority.

## ACI: normalized agent-computer interaction results

The [typed result envelope](https://github.com/BigCatMellow/MAPSL/blob/3bd713dec7aef004858b553d3b7b2a6e6faa051f/runtime/harness/types.py) separates operation
success from task completion, side effects from reads, and final from partial
responses. It includes a machine-readable code, operation ID, evidence
references and explicit SAFE, UNSAFE or UNKNOWN retry disposition. Session
state also includes UNKNOWN. A timeout or ambiguous provider response is not
permission to repeat a potentially mutating operation. HCOM currently has
explicit unsupported start/collect results; supported full lifecycle proof
is still open. See H1–H6 and 6.2/6.3 in the
[execution checklist](https://github.com/BigCatMellow/MAPSL/blob/3bd713dec7aef004858b553d3b7b2a6e6faa051f/work/roadmaps/CAPABILITY_CHECKLIST.md#execution-and-reliability).

## Execution identity and environment

An immutable run manifest binds stable task definition, exact context hashes,
worker/session lineage, read/write/forbidden scope, budgets and optional Git
worktree/base revision. Changed contracts or context can make a run stale;
verifiers report rather than automatically reset or clean a checkout.
An EnvironmentSpec declares required observations; fingerprint comparison
distinguishes compatible, drifted, incompatible or unknown environments.
Contracted startup records required evidence atomically; the integration
candidate adds compatibility checks before recovery and opt-in validation
at submission/review. See [boundary validation](https://github.com/BigCatMellow/MAPSL/blob/3bd713dec7aef004858b553d3b7b2a6e6faa051f/runtime/README.md#boundary-validation)
and [recovery](https://github.com/BigCatMellow/MAPSL/wiki/Execution%2C-Recovery-and-Worktrees).

The optional harness configuration binder records adapter and Hook metadata
identity on the exact run. A conflicting config is refused before the
adapter acts; unbound runs report missing coverage. Ordinary provider-launch
wiring remains open (L6). See [configuration identity](https://github.com/BigCatMellow/MAPSL/blob/3bd713dec7aef004858b553d3b7b2a6e6faa051f/runtime/README.md#harness-configuration-identity).

## Guards, Hooks and least privilege

Explicit policy includes destructive action, external side effects, security
sensitivity, broad architecture, paid execution and required operator approval.
Reshaping invalidates previous approval atomically. A worker's permitted
action must fit task, policy, approval and applicable capability/environment
constraints. The [agentic threat model](https://github.com/BigCatMellow/MAPSL/blob/3bd713dec7aef004858b553d3b7b2a6e6faa051f/work/security/AGENTIC_THREAT_MODEL.md)
documents attacks and expected denial behavior.

Hook infrastructure and canonical-run guards exist. Some supported paths
enforce them; opt-in paths and unwired consequential-action seams remain.
A successful unit test or a plan-time Skill check does not prove every tool
call is sandboxed. The checklist's 6.4, 6.24, SEC3 and SEC4 own remaining
proof. Dispatch halt is a distinct durable runtime control; GitHub merge HOLD
is repository governance, not the same state. See [policy code](https://github.com/BigCatMellow/MAPSL/tree/3bd713dec7aef004858b553d3b7b2a6e6faa051f/runtime/policy)
and [Review and Authority](https://github.com/BigCatMellow/MAPSL/wiki/Review%2C-Authority-and-Merge-Safety).

## Evidence and feedback

A [Run Record](https://github.com/BigCatMellow/MAPSL/blob/3bd713dec7aef004858b553d3b7b2a6e6faa051f/runtime/run_record.py) exports available provenance and
explicit coverage gaps; it is not a complete session replay. A read-only trace
shows canonical task events, run/criterion/review and outcome evidence.
Redaction is best effort for common secret patterns; never intentionally
store credentials in task or evidence text. A task's later outcome can differ
from its original acceptance; append-only observations preserve that fact
without rewriting review history. Frozen regression cases and reviewed
lesson promotion support controlled improvement. See
[Emergence, Triage and Learning](https://github.com/BigCatMellow/MAPSL/wiki/Emergence%2C-Triage-and-Learning).

## Verification and deployment

Local smoke exercises task/run/claim/review mechanics with disposable
fixtures. It does not launch real providers. The
[capability checklist](https://github.com/BigCatMellow/MAPSL/blob/3bd713dec7aef004858b553d3b7b2a6e6faa051f/work/roadmaps/CAPABILITY_CHECKLIST.md) distinguishes
scoped proof from remaining work; [Development](https://github.com/BigCatMellow/MAPSL/wiki/Development) explains
integration status. [Operator tools](https://github.com/BigCatMellow/MAPSL/wiki/Operator-and-Developer-Tools) covers
portable setup, read-only checks and wiki maintenance. No optional dependency
should be mandatory merely because the code exists.
