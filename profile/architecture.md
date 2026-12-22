# How an agent knows what it can still do

[Profile](README.md) · [Correction timeline](decision.md) · [Public components](work.md)

A proposal, the buyer’s request and the seller’s permission to save a draft have different lifetimes. Motive Graph tracks which versions an agent relied on so a new request can change the plan without silently expanding the agent’s authority.

## The context graph

A useful retrieval result includes the subject, the relationship, its source and the time interval in which it applies. A buyer can be a site contact, a proposal reader and a purchasing approver in different contexts.

| Question | Evidence the agent needs | Reason to hold |
| --- | --- | --- |
| Who asked for the change? | Person, site, speaker role and cited source span | The person matches the parent account but the site is ambiguous. |
| Which terms apply? | Product, offer revision, effective interval and scope | The new site falls outside the approved scope. |
| What did we know then? | Event time, recorded time, revisions and withdrawals | A required source had not arrived at the decision cutoff. |
| Why might the buyer care? | Supporting and opposing observations linked to a hypothesis | The inference has no support or conflicts with a newer source. |

The retrieval boundary comes first. Filter by reader, account, purpose and applicable time before ranking evidence. A highly relevant restricted document still cannot supply a claim to that reader.

[Inspect a purpose-scoped brief](https://github.com/ai-gtm-co/revenue-skills/tree/main/skills/gtm-motive-brief) · [Check evidence expiry](https://github.com/ai-gtm-co/revenue-skills/tree/main/skills/gtm-evidence-expiry)

## The decision graph

Record the target revision, evidence versions, feasible alternatives, binding constraints and policy used at decision time. Follow affected edges from a changed fact to the decisions that used it. Reopen the first eligible review and hold downstream decisions until their prerequisites are settled.

Checking only the inputs to the winning plan misses a second failure. A newly available alternative can make the previous choice obsolete even if every fact about that choice remains true. Include the candidate population and resource window when deciding whether a plan can be reused.

[Review the dependency implementation](https://github.com/MotiveGraph/approval-graph/blob/main/motivegraph/approval_impact.py) · [Compare feasible schedules](https://github.com/MotiveGraph/deal-desk/blob/main/src/retention.mjs)

## The execution harness

A scheduled worker, an inbound event and a user request can all propose the same operation. They should reach the same execution check.

| Checkpoint | Required match | On disagreement |
| --- | --- | --- |
| Plan | Current target, owner, permitted operations and time window | Rebuild the alternatives. |
| Review | Exact target revision, payload, purpose and authority | Request a fresh decision. |
| Execute | Current grant and the same operation key | Block a changed payload or expired grant. |
| Reconcile | Destination, receipt and intended fields | Preserve uncertainty and the original deadline. |
| Learn | Decision-time features, seller feedback and later outcome | Keep late evidence out of the earlier replay. |

One request can produce several effects. Track the internal memo, the commercial approval and the external message independently. The memo can succeed while the quote waits for a reviewer and the message remains blocked.

[Read the local journal](https://github.com/MotiveGraph/delivery-recovery/blob/main/motivegraph_ledger/delivery.py) · [Follow a missing acknowledgment](https://github.com/MotiveGraph/delivery-recovery/blob/main/docs/retry-or-not.md)

## What is implemented here

The public tools isolate dependency review, constrained scheduling, timed choices and delivery recovery. Each accepts its own documented inputs and emits a local decision. This page describes the broader design. Production identity, connector permissions, transactional guarantees and provider behavior require verification in the system where an action would occur.
