[**motivegraph.com**](https://motivegraph.com/) · [ai-gtm.co](https://ai-gtm.co/) [(GitHub)](https://github.com/ai-gtm-co) · [Samuel](https://github.com/samuelgtm)

<h1><picture>
  <source media="(max-width: 660px)" srcset="images/overview-small.svg">
  <img src="images/overview.svg" width="1280" alt="Motive Graph · The revenue brain for sales teams. Market signals, buyer conversations and business constraints inform the next action an agent can take.">
</picture></h1>

**Motive Graph is the shared memory and decision engine for autonomous revenue agents.** It connects what buyers say, what they use, what they’ve signed and what your team can deliver. When a buyer replies, usage drops or a renewal moves, agents revisit the account plan before a seller opens the CRM.

The goal is to give sellers their day back. Agents handle research, account planning and CRM upkeep. Sellers get a calendar built around the next best conversations, with the evidence, the commercial stakes and a question worth asking.

[**Walk through a seller’s day**](https://github.com/samuelgtm/samuelgtm/blob/main/seller-day.md) · [Explore the agent harness](architecture.md) · [Run the components](work.md)

## What moves to the top of the day?

At 10:06 a seller is preparing for a routine follow-up. Another buyer has a $1,100 order ready and might add a second site. That would bring the order to $1,600. The original offer expires at 10:12.

<picture>
  <source media="(max-width: 660px)" srcset="images/window-small.svg">
  <img src="images/window.svg" width="1120" alt="Fictional decision at 10:06. The last viable reply is at 10:11. Worst-case loss is $50 through five minutes and $1,150 at six minutes, when the $1,100 fallback expires.">
</picture>

**The seller’s brief**

> Call the buyer first. Ask whether both sites can go ahead today. If they need more time, protect the original order. We need a decision by 10:11.

In this example, checking the second site costs $50. Until 10:11, that’s all the seller risks. At 10:12, silence can cost the full $1,100 order plus the fee. A queue sorted by deal size would miss the deadline.

[**Replay the decision**](seller-brief.md) · [Inspect the timing policy](https://github.com/MotiveGraph/wait-or-act/blob/main/examples/early.json) · [Try your own terms](https://github.com/MotiveGraph/wait-or-act/blob/main/docs/bring-your-data.md)

## How the revenue brain works

**Build the account context.** The [context graph](architecture.md#the-context-graph) connects people, buying roles, sites and contracts to source records. The graph records when a fact applied and when the system learned it. A buyer asking for longer terms is evidence. A cash constraint is still a hypothesis.

**Recompute the next best action.** A planner ranks feasible conversations against buyer availability, renewal deadlines and the seller’s existing commitments. A new decision-maker offering 15 minutes can change the day even if the deal score stays flat. [Run the calendar planner](https://github.com/samuelgtm/samuelgtm/blob/main/seller_day.py) to see what moves and what stays fixed.

**Give every agent a guarded execution harness.** Each agent sees the account through a view scoped to its role and purpose. The [harness](architecture.md#the-execution-harness) checks permission, target and revision again before a write. An agent can draft a new price while the approved quote, forecast and outbound messages stay unchanged.

## What happens when the evidence changes?

A buyer corrects the operating site. The [decision graph](decision.md) can trace the correction to the territory assignment and the commission plan that depended on it. Credit used separate evidence.

<picture>
  <source media="(max-width: 650px)" srcset="images/dependencies-small.svg">
  <img src="images/dependencies.svg" width="1100" alt="A site correction reopens territory. Commission waits for the new owner. The independent credit decision stands.">
</picture>

Only the territory reviewer can act immediately. Commission waits for the new owner. The credit team keeps its previous decision.

## Four components you can run

- [**Wait or Act**](https://github.com/MotiveGraph/wait-or-act) calculates how long a seller can wait for clarification before the fallback expires.
- [**Deal Desk**](https://github.com/MotiveGraph/deal-desk) finds feasible schedules and puts a price on the commitments that block a new offer.
- [**Approval Graph**](https://github.com/MotiveGraph/approval-graph) follows a changed fact through approvals and orders the reviews by dependency.
- [**Delivery Recovery**](https://github.com/MotiveGraph/delivery-recovery) records an intended change and checks the destination after a timeout before allowing a retry.

These are independent local tools. The full revenue brain and its connected agents are in development. The public examples use fictional records and have no authority to contact a buyer, edit a calendar or change a deal.

[Explore the architecture](https://motivegraph.com/#architecture) · [Compare four decisions](work.md) · [Offline handbook](Handbook.html) · [Design credits](design/README.md)
