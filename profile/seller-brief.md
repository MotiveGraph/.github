# When a five-minute wait is the limit

[Motive Graph](README.md) · [Agent architecture](architecture.md) · [Wait or Act](https://github.com/MotiveGraph/deal-desk/tree/main/wait-or-act) · [Calendar replay](https://github.com/samuelgtm/samuelgtm/blob/main/seller-day.md)

A seller can secure a $1,100 order for one site now. The buyer could include a second site and bring the order to $1,600. Checking availability costs $50 even if the buyer stays silent. The deal owner requires at least $1,050 after that cost.

This is a fictional example. The code compares two offer values and uses whole minutes from a starting point. For this walkthrough, minute zero is 10:00. The seller is at minute six.

## The brief a seller should see

**10:06 · Call the buyer first.** “Can both sites go ahead today, or should we lock in the first one?” If they can confirm within two minutes, the seller can still preserve the original order. If they need six, take the one-site order to the deal owner now.

- **Why now?** The $1,100 option expires at 10:12. An answer at that minute is too late.
- **What can I offer?** The two-site option requires confirmation. Verify the terms and your permission again before using either option.
- **What if the buyer goes quiet?** Decide while the current option remains open. Leave enough time for approval and execution.

## Replay both outcomes

From the [Wait or Act module directory](https://github.com/MotiveGraph/deal-desk/tree/main/wait-or-act), use Node.js 22.18 or later. Both commands run locally.

~~~sh
node wait.mjs examples/early.json --json
node wait.mjs examples/late.json --json
~~~

The [early](https://github.com/MotiveGraph/deal-desk/blob/main/wait-or-act/examples/early.json) and [late](https://github.com/MotiveGraph/deal-desk/blob/main/wait-or-act/examples/late.json) inputs differ only in the delay. Compare `selected` for each result. The `periods` array gives every interval where the same decision holds.

| Outcome | Reply at 10:08 | Reply at 10:12 |
| --- | ---: | ---: |
| Best net outcome | $1,550 | $1,550 |
| Net outcome on silence | $1,050 | −$50 |
| Worst loss against acting now | $50 | $1,150 |
| Weighted net outcome | $1,300 | $750 |
| Meets the $1,050 floor | Yes | No |

The example assigns half the weight to yes, a quarter to no and a quarter to silence. The weighted amounts depend on those assumptions. The fallback deadline holds even if the weights change.

**Five minutes is the limit in this model.** At 10:11 the fallback is available. At 10:12 it has expired, so a negative answer or silence leaves only the fee. The $1,600 offer expires at 10:14. For a real decision, subtract any time needed to verify, approve and execute. If those steps need two whole minutes, plan for a reply by 10:09.

[Compare saved results](https://github.com/MotiveGraph/deal-desk/blob/main/wait-or-act/docs/results.json) · [Read the implementation](https://github.com/MotiveGraph/deal-desk/blob/main/wait-or-act/src/wait-review.mjs) · [Map your policy](https://github.com/MotiveGraph/deal-desk/blob/main/wait-or-act/docs/bring-your-data.md)

## From a timing check to the seller’s calendar

This is how the broader agent design uses a result like this. The timing component runs independently. Its `authority` is `none` and its `external_actions` count stays at zero.

1. **Resolve the account.** Retrieve the buyer’s role, site, quote revision, applicable commercial floor and expiry from sources the agent can read. If two sites match, ask the owner to resolve identity.
2. **Rank the opportunity to act.** Give the planner the last feasible reply time and the actions needed afterward. Preserve promised calls. If the seller is booked, surface the conflict and an authorized backup if one exists. The [calendar example](https://github.com/samuelgtm/samuelgtm/blob/main/seller_day.py) demonstrates the scheduling step separately.
3. **Keep permissions separate.** An agent may draft a question while the seller still owns the conversation and a reviewer owns the offer. Bind the decision to the buyer, terms, revision and expiry. Recheck each at use.
4. **React to a correction.** If the buyer changes the site, [reopen the dependent approvals](decision.md). If a write times out, [read the destination before retrying](https://github.com/MotiveGraph/delivery-recovery/blob/main/docs/retry-or-not.md). A missing reply from the destination leaves the outcome unknown.

## How to evaluate a rollout

Replay decisions with the information available at the time. Give both queues the same seller hours. Count buyer conversations completed before expiry, promised callbacks missed, concessions granted and time spent on account preparation. Review overrides with sellers. A [historical comparison](https://github.com/ai-gtm-co/forecast-backtest) can expose ranking errors. A controlled rollout is needed to estimate how much selling time the system gives back.
