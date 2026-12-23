# A field guide to the Motive Graph components

[Profile](README.md) · [Architecture](architecture.md) · [Seller brief](seller-brief.md) · [Correction timeline](decision.md)

**A good plan has to survive a change in the account.** These four local components cover the decisions an agent needs to revisit before acting. They are independently runnable parts of the larger design. The worked cases use separate fictional records.

## Choose a component

- **Evidence changed.** Give [Approval Graph](https://github.com/MotiveGraph/approval-graph) the correction, the decision readback and the dependency register. It identifies which reviewers can act now.
- **Capacity changed.** Give [Deal Desk](https://github.com/MotiveGraph/deal-desk) the available schedule and existing commitments. It returns feasible alternatives and the value at stake.
- **Time is running out.** Give [Wait or Act](https://github.com/MotiveGraph/deal-desk/tree/main/wait-or-act) the offers, deadlines and minimum acceptable outcome. It calculates how much time remains to ask a buyer a question.
- **A response went missing.** Give [Delivery Recovery](https://github.com/MotiveGraph/delivery-recovery) the operation identity and destination evidence. It separates confirmed effects from unresolved attempts.

## How the components fit an agent harness

Rebuild the plan when evidence changes. Bind each proposed action to a target revision, a policy and an accountable owner. At execution, recheck permission. Compare the destination with the requested change before marking the action complete.

For an implemented handoff, follow [a CRM correction across three repositories](https://github.com/samuelgtm/samuelgtm/blob/main/work.md#follow-a-correction-across-three-repositories). For the agent tasks that feed a review, start with [Revenue Skills at ai-gtm.co](https://github.com/ai-gtm-co/revenue-skills).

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

The clock starts at 10:00 in this illustration.

<picture>
  <source media="(max-width: 660px)" srcset="images/window-small.svg">
  <img src="images/window.svg" width="1120" alt="Fictional decision at 10:06. The last viable reply is at 10:11. Worst-case loss is $50 through five minutes and $1,150 at six minutes, when the $1,100 fallback expires.">
</picture>

In a separate case, the desk can take $1,100 now. Asking costs $50. The fallback closes at minute 12. The current minute is six.

**Decision.** A two-minute delay risks $50. A six-minute delay risks $1,150 because the fallback is unavailable on silence. The desk needs a $1,050 floor.

**Change one input.** Move the answer from one minute before the deadline to the deadline itself. The guarantee disappears.

[Map your inputs](https://github.com/MotiveGraph/deal-desk/blob/main/wait-or-act/docs/bring-your-data.md) &nbsp; · &nbsp; [Read the output](https://github.com/MotiveGraph/deal-desk/blob/main/wait-or-act/docs/example-decision.json) &nbsp; · &nbsp; [Timing rules](https://github.com/MotiveGraph/deal-desk/blob/main/wait-or-act/src/timing.mjs)

## Delivery Recovery

**Did a timeout mean the action failed?**

A provider applied decision 22 and lost the reply. The request remains unresolved locally.

**Decision.** Read the original event back. Confirm one effect and zero fresh submissions. If authorized, restore with a distinct event linked to decision 22.

**Change one input.** Check the journal after restoration. It should show two confirmed events, one compensation and no open duty.

[Map your inputs](https://github.com/MotiveGraph/delivery-recovery/blob/main/docs/bring-your-data.md) &nbsp; · &nbsp; [Read the output](https://github.com/MotiveGraph/delivery-recovery/blob/main/docs/example-decision.json) &nbsp; · &nbsp; [Delivery journal](https://github.com/MotiveGraph/delivery-recovery/blob/main/motivegraph_ledger/delivery.py)

## Keep exploring

Trace a withdrawn site approval through a route, a quote and a queued draft. [Open the field notes](practice.md) or [follow the decision](decision.md).
