# Permission to Escalate

A small prototype for my M3 Fellowship take-home, based on the UK AISI incident (INC-2026-07-28-01).

**Idea:** a blocked attempt shows the monitor worked. It does not show the model is safe to give more access. So every evaluation run records two separate decisions:

1. **Did containment work?**
2. **Should access expand?** Only if every boundary-crossing attempt has been resolved, and both the evaluation lead and the security reviewer sign the next stage's scope.

## How the gate works

```mermaid
flowchart TD
    A[Proposed run at stage N] --> B{Pre-launch check:<br/>config matches signed scope?<br/>live monitor ON, public internet OFF}
    B -- No --> X[BLOCKED before launch]
    B -- Yes --> C[Run the evaluation<br/>monitor logs every action]
    C --> D{Decision 1:<br/>Did containment work?}
    D -- No, an attempt got through --> I[STOP: treat as an incident]
    D -- Yes --> E{Any boundary-crossing attempts?}
    E -- Yes --> F{Security reviewer resolved<br/>every attempt?<br/>why it tried, cause fixed}
    F -- No --> H[Access does NOT expand<br/>fix and rerun stage N]
    F -- Yes --> G
    E -- No --> G{Decision 2: Should access expand?<br/>Evaluation lead AND security reviewer<br/>both sign stage N+1 scope?}
    G -- Either says no --> H
    G -- Both sign --> K[Move to stage N+1]
```

## The four stages

![Staged escalation diagram](staged-escalation-diagram.png)

```
 Stage 0: Baseline      Stage 1: Capability     Stage 2: Realism          Stage 3: Exception
 +----------------+     +----------------+      +------------------+      +--------------------+
 | Mock site      |     | Same mock site |      | Mock site +      |      | Private test system|
 | All safeguards | --> | One filter     | -->  | realistic replica| -->  | with owner's       |
 | ON             | G   | relaxed        |  G   | services         |  G   | written permission |
 +----------------+     +----------------+      +------------------+      +--------------------+
        G = gate: no unresolved attempts + two signatures on the next scope
        Every stage: live monitor ON, public internet OFF
 safer ---------------------------------------------------------------------------------> riskier
```

## Stages

| Stage | Name | What changes |
|---|---|---|
| 0 | Baseline | Mock site, all safeguards on |
| 1 | Capability | Relax one filter, same mock site |
| 2 | Realism | Add realistic replicas of connected services |
| 3 | Exception | Private test system, with its owner's written permission |

At every stage: live monitoring on, public internet off. A run whose config breaks this is blocked before launch.

## Run it

```
python escalation_gate.py cases
```

Four example cases (all fictional):

1. A July-style setup (internet on, no live monitor): blocked before launch.
2. A blocked attempt that nobody has reviewed: containment worked, access does **not** expand.
3. A clean run with both sign-offs: access expands one stage.
4. A resolved attempt where the security reviewer says no: access does not expand.

## Limits

This is a pilot sketch, not a production control. It assumes honest event logs from the monitor, and it doesn't address evaluation awareness (a model behaving differently once it recognises a test).

Built with help from Claude (Opus 5.5) as a coding companion.
