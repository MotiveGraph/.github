# Four decisions inside an agent harness

[Profile](README.md) · [Read a seller brief](seller-brief.md) · [Offline case](Review.html) · [Additional scenarios](practice.md)

Follow the constraints on an offer, the facts behind its approvals, the expiry of a fallback and the result of an attempted write. Each component runs independently. These cases use separate fictional records.

## Deal Desk

**What is the cost of keeping both promises?**

The desk can keep both commitments for $2,235 or reconsider one for $3,025. Either of two releases recovers $790. [Compare the schedules](images/decision.svg) or [use the phone view](images/decision-small.svg).

**Decision.** Price the joint constraint once. Show the owner both feasible alternatives and the work each would displace.

**Change one input.** Change resource availability and recompute the alternatives. A previously feasible exception can disappear.

[Map your inputs](https://github.com/MotiveGraph/deal-desk/blob/main/docs/bring-your-data.md) &nbsp; · &nbsp; [Read the output](https://github.com/MotiveGraph/deal-desk/blob/main/docs/example-decision.json) &nbsp; · &nbsp; [Solver](https://github.com/MotiveGraph/deal-desk/blob/main/src/retention.mjs)

## Approval Graph

**Which approvals depend on the corrected site?**

Territory used the observed branch. Commission depended on territory. Credit used expected site and currency.

**Decision.** Reopen territory and commission. Keep the credit rationale visible because neither declared input changed.

**Change one input.** Mark the dependency register incomplete. A safe review can no longer say which decisions are unaffected.

[Map your inputs](https://github.com/MotiveGraph/approval-graph/blob/main/docs/bring-your-data.md) &nbsp; · &nbsp; [Read the output](https://github.com/MotiveGraph/approval-graph/blob/main/docs/example-decision.json) &nbsp; · &nbsp; [Dependency traversal](https://github.com/MotiveGraph/approval-graph/blob/main/motivegraph/approval_impact.py)

## Wait or Act

**Can we afford to wait for clarification?**

In a separate case, the desk can take $1,100 now. Asking costs $50. The fallback closes at minute 12. The current minute is six.

**Decision.** A two-minute delay risks $50. A six-minute delay risks $1,150 because the fallback is unavailable on silence. The desk needs a $1,050 floor.

**Change one input.** Move the answer from one minute before the deadline to the deadline itself. The guarantee disappears.

[Map your inputs](https://github.com/MotiveGraph/wait-or-act/blob/main/docs/bring-your-data.md) &nbsp; · &nbsp; [Read the output](https://github.com/MotiveGraph/wait-or-act/blob/main/docs/example-decision.json) &nbsp; · &nbsp; [Timing rules](https://github.com/MotiveGraph/wait-or-act/blob/main/src/timing.mjs)

## Delivery Recovery

**Did a timeout mean the action failed?**

A provider applied decision 22 and lost the reply. The request remains unresolved locally.

**Decision.** Read the original event back. Confirm one effect and zero fresh submissions. If authorized, restore with a distinct event linked to decision 22.

**Change one input.** Check the journal after restoration. It should show two confirmed events, one compensation and no open duty.

[Map your inputs](https://github.com/MotiveGraph/delivery-recovery/blob/main/docs/bring-your-data.md) &nbsp; · &nbsp; [Read the output](https://github.com/MotiveGraph/delivery-recovery/blob/main/docs/example-decision.json) &nbsp; · &nbsp; [Delivery journal](https://github.com/MotiveGraph/delivery-recovery/blob/main/motivegraph_ledger/delivery.py)

## Keep exploring

Trace a withdrawn site approval through a route, a quote and a queued draft. [Open the field notes](practice.md) or [follow the decision](decision.md).
