<h1><picture>
  <source media="(max-width: 600px)" srcset="images/overview-small.svg">
  <img src="images/overview.svg" width="1200" alt="Motive Graph · Context graphs for GTM agents. Connect buyer evidence to decisions, permissions and verified actions.">
</picture></h1>

**A buyer adds a second office after a proposal is approved.** The original price still covers the first office. The combined quote needs another decision. A request for separate invoices can move forward internally while the buyer’s email hold stays in force.

Motive Graph is the system I’m building to give autonomous revenue agents a shared account history and a way to tell which actions are still valid.

[**Architecture**](architecture.md) &nbsp; · &nbsp; [Trace a correction](decision.md) &nbsp; · &nbsp; [Compare four decisions](work.md) &nbsp; · &nbsp; [Inspect the delivery journal](https://github.com/MotiveGraph/delivery-recovery/blob/main/motivegraph_ledger/delivery.py)

## Two graphs and an execution harness

- **Context graph.** Connect people, operating sites, roles, opportunities and commitments to source versions. Record both when a fact applied and when the system learned it. A buyer’s motive stays a hypothesis with supporting and conflicting evidence.
- **Decision graph.** Record the facts, alternatives, constraints and permissions behind each decision. A source correction can invalidate a conclusion even when the underlying account has barely changed.
- **Execution harness.** Check the role, target, operation and revision before a write. Record the intent, verify the resulting state and keep an uncertain effect open until it can be reconciled.

## What needs another approval?

A correction changes the operating site on a deal. In this fictional register, commission depends on territory. Credit relies on separate evidence.

<picture>
  <source media="(max-width: 650px)" srcset="images/dependencies-small.svg">
  <img src="images/dependencies.svg" width="1100" alt="One corrected site reopens territory and then commission. Credit remains valid because its evidence is independent.">
</picture>

The reviewer can reopen territory immediately. Commission must wait for the revised owner. Rerunning every approval would also consume a credit review that the correction never touched.

[Read the dependency traversal](https://github.com/MotiveGraph/approval-graph/blob/main/motivegraph/approval_impact.py) · [Map an approval register](https://github.com/MotiveGraph/approval-graph/blob/main/docs/bring-your-data.md)

## Follow a disputed deal

Start with the source and staged records in [CRM Diff](https://github.com/samuelgtm/crm-diff). If the office changes, keep the original deadline when [Deal Triage](https://github.com/samuelgtm/deal-triage) transfers the review. Give [Approval Graph](https://github.com/MotiveGraph/approval-graph) the correction receipt and the decisions that used that office. The reviewer should be able to explain both why territory reopened and why credit stayed closed.

## Four components you can inspect

| Decision | Public component | What to inspect |
| --- | --- | --- |
| Can we make an offer without breaking another promise? | [Deal Desk](https://github.com/MotiveGraph/deal-desk) | Feasible schedules and the smallest set of commitments worth revisiting. |
| Which decisions depend on the correction? | [Approval Graph](https://github.com/MotiveGraph/approval-graph) | Direct dependencies, downstream review order and unaffected evidence. |
| Is there time to ask the buyer one more question? | [Wait or Act](https://github.com/MotiveGraph/wait-or-act) | Reply timing, fallback expiry and the most the team can lose by waiting. |
| Did a timed-out update reach its destination? | [Delivery Recovery](https://github.com/MotiveGraph/delivery-recovery) | A durable event ID, a missing response and a readback before another attempt. |

## The cost of two promises

A job can use Monday or Tuesday. Either existing commitment can move with permission. Keeping either one alone leaves a feasible route. Keeping both closes both routes.

<picture>
  <source media="(max-width: 600px)" srcset="images/decision-small.svg">
  <img src="images/decision.svg" width="940" alt="Fictional scheduling example. The best flexible schedule returns $3,025. Keeping both promises returns $2,235.">
</picture>

The owner can recover **$790** by moving one commitment in this fictional schedule. Both alternatives make room for the same job. Counting both would double the opportunity.

[Inspect the solver](https://github.com/MotiveGraph/deal-desk/blob/main/src/retention.mjs) · [Compare the trade-offs](practice.md) · [Open the offline handbook](Handbook.html)

These repositories run separate local components. They illustrate the architecture under development. No example grants live authority, contacts a buyer or changes an agreement. [Design credits](design/README.md)
