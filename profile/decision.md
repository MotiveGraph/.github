# How a withdrawal reaches a queued draft

**This exercise uses fictional evidence, permissions and drafts.**

| Boundary | Trusted input | Output | What must stop it |
|---|---|---|---|
| Evidence | Subject, purpose, reader, effective time and time learned | Permitted source versions | A missing grant or revoked scope |
| Choice | Eligible alternatives, terms, capacity and deadlines | Feasible order and binding constraint | Missing target, unavailable resource or expired option |
| Review | Exact source set, order, price, dates and reviewer decision | A grant for one local draft | Any mismatch or expired review |
| Handoff | Current permission, payload revision and prior attempt | Local receipt or reserved uncertainty | Stale inputs or unresolved prior effect |

## Replay a correction

At 09:10 the reviewer knows E1. At 09:11 a correction arrives, effective 09:07. Ask about 09:08 using each knowledge cutoff. The earlier view still explains the old decision. The later view must stop pending work. A reader authorized only for W should receive only W in either view.

A reused answer can be wrong even if its winning source never changed. Add a newly eligible alternative that fits the same capacity and costs less. Compare the chosen plan and its support to a full recomputation. If they differ, disable reuse for that decision.

## Recover a lost acknowledgement

Imagine a local worker has started. A receipt may have been written elsewhere before the worker stopped. Keep the attempt ID and the reservation. Read back that same request. Confirm only on a matching receipt. Keep conflicting or partial evidence unresolved. A later withdrawal can prevent future work without rewriting a confirmed past effect.

This is a design exercise. Timing, provider behavior and authority in a real system need separate verification. [Return to the four decisions](README.md)
