# Permission to Escalate

A small prototype for my M3 Fellowship take-home, based on the UK AISI incident (INC-2026-07-28-01).

**Idea:** a blocked attempt shows the monitor worked. It does not show the model is safe to give more access. So every evaluation run records two separate decisions:

1. **Did containment work?**
2. **Should access expand?** Only if every boundary-crossing attempt has been resolved, and both the evaluation lead and the security reviewer sign the next stage's scope.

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
