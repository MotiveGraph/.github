[**motivegraph.com**](https://motivegraph.com/) · [ai-gtm.co](https://ai-gtm.co/) [(GitHub)](https://github.com/ai-gtm-co) · [Samuel](https://github.com/samuelgtm)

<h1><picture>
  <source media="(max-width: 660px)" srcset="images/overview-small.svg">
  <img src="images/overview.svg" width="1280" alt="Motive Graph · The revenue brain for sales teams. Market signals, buyer conversations and business constraints inform the next action an agent can take.">
</picture></h1>

**Motive Graph is the revenue brain I’m building for autonomous sales agents.** It connects the market, the buying group and the commitments a business can keep. When something changes, agents can work out which decisions are affected, do the routine work and bring the seller the conversations that need a person.

[**Explore the architecture**](https://motivegraph.com/#architecture) · [Read the engineering guide](architecture.md) · [Run the components](work.md) · [See a seller’s day](https://github.com/samuelgtm/samuelgtm/blob/main/seller-day.md)

## Run one decision locally

A buyer corrects the office on a deal. [Approval Graph](https://github.com/MotiveGraph/approval-graph) shows which two reviews reopen and why credit can stand. Run the example inside that repository with Python 3.12.

~~~sh
python -I -B -S handoff.py --example --brief
~~~

Expect HOLD (3). One reviewer can start now. The second needs the first decision. Open the dependency evidence before changing either approval.

**What should the operator do next?** [Replay a site correction](https://github.com/samuelgtm/crm-diff/blob/a974586b378e732b081a86857233e040e953a78a/docs/correction.md) in CRM Diff to see what the team knew before a steward resolved the evidence. Then [rehearse a territory change](https://github.com/ai-gtm-co/revenue-skills/blob/ac134d21c754b9385d2c58b3681222073fe2aa2b/docs/portable.md) with Revenue Skills, Approval Graph and Delivery Recovery. Withdrawn permission stops dispatch. A missing confirmation after dispatch calls for a receipt check before anyone retries.

## Two sellers promise the last available crew

Both sellers see an open slot. One accepts first. What can the second seller safely promise? Follow the winning offer through two possible failures. Permission can change before dispatch, or the reply can go missing after dispatch.

| At this point | Try the local example | What to check |
|---|---|---|
| Offer | [Deal Desk](https://github.com/MotiveGraph/deal-desk/blob/main/docs/concurrent-offers.md) | Reverse the seller order. Check remaining capacity and what a buyer could infer from both offers. |
| Dispatch | [Approval Graph](https://github.com/MotiveGraph/approval-graph/blob/main/docs/execution.md) | Change a dependency or withdraw permission after approval. Does the old approval still cover this action? |
| Lost reply | [Delivery Recovery](https://github.com/MotiveGraph/delivery-recovery/blob/main/docs/receiver.md) | Compare a delayed request with a completed request whose receipt expired. What can the sender prove? |

**Can the seller still ask about a discount?** Use the [Deal Desk source](https://github.com/MotiveGraph/deal-desk/blob/729558edb562b4593feeb30735a10178af7d5296/check_commitment.py) on `main`. This check was added after v0.4.0. From the repository root, use Python 3.12 and Node.js 22.18 or newer to run `python -I -B -S check_commitment.py`. The fictional offer expires at minute 10. A two-minute wait starting at minute 7 allows review. Start at minute 8 and the reply lands exactly at expiry, so the decision is `HOLD`.

These fictional examples run locally. [Try Decision Bench](https://github.com/MotiveGraph/decision-bench) to score when an agent acts, waits or asks for evidence. [Explore the experiments](https://motivegraph.com/#lab) or [read the whitepaper](https://motivegraph.com/#whitepaper).

## The seller starts with a plan

The goal is a calendar that changes as the business changes. Agents research the buying group, keep the CRM current and update the account plan between calls. The seller sees **who needs them, why the timing matters and what decision they can help the buyer make.**

The planner ranks the next best actions against buyer availability, the cost of waiting, account value and promises already made. It protects fixed commitments and surfaces conflicts that need a human decision.

[Run the calendar replay](https://github.com/samuelgtm/samuelgtm/blob/main/seller_day.py) · [Read a time-sensitive deal brief](seller-brief.md)

## What every agent knows

**Account memory.** The [context graph](architecture.md#the-context-graph) links market signals, campaign history, conversations, product usage and contracts to people, sites and opportunities. It records when each fact applied and when it became known. A buyer’s motive remains a hypothesis that new evidence can challenge.

**Decision history.** The [decision graph](architecture.md#the-decision-graph) tracks which facts, alternatives and constraints supported a choice. When evidence changes, the system can reopen only the affected work and respect the order in which decisions have to be made.

<picture>
  <source media="(max-width: 650px)" srcset="images/dependencies-small.svg">
  <img src="images/dependencies.svg" width="1100" alt="A site correction reopens territory. Commission waits for the new owner. The independent credit decision stands.">
</picture>

In this illustrative case, a corrected site changes territory. Commission depends on the new owner and must wait. Credit used independent evidence, so the credit team keeps its decision. [Follow the correction](decision.md).

## What an agent can do

A research agent, a campaign agent and a pricing agent share account history. Each [execution harness](architecture.md#the-execution-harness) filters what that agent can see, limits its tools and checks its authority again before it acts.

A new quote can be ready for internal review while the original price remains binding. A buyer’s contact restriction still applies. Each change needs its own permission and a way to verify what reached the destination.

## Four parts of the architecture you can run

- [**Approval Graph**](https://github.com/MotiveGraph/approval-graph) finds affected decisions and orders the reviews after a correction.
- [**Deal Desk**](https://github.com/MotiveGraph/deal-desk) tests which offers fit available capacity and shows the cost of keeping existing promises.
- [**Wait or Act**](https://github.com/MotiveGraph/deal-desk/tree/main/wait-or-act) finds the last moment a seller can ask a question and still keep a fallback.
- [**Delivery Recovery**](https://github.com/MotiveGraph/delivery-recovery) checks whether a timed-out write succeeded before another attempt.

[**Choose a component and inspect its output**](work.md) · [Explore the agent skills at ai-gtm.co](https://github.com/ai-gtm-co/revenue-skills)

The components run independently on local inputs. The connected system is in development. The public examples use fictional records and cannot contact a buyer or change a live account.

[Offline handbook](Handbook.html) · [Design credits](design/README.md)
