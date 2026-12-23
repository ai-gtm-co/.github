# Revenue workflows for an operating week

[ai-gtm.co](README.md) · [Choose a team pack](teams.md) · [Agent setup](https://github.com/ai-gtm-co/revenue-skills/blob/main/docs/agents.md) · [Warehouse models](https://github.com/ai-gtm-co/revenue-skills/tree/main/warehouse)

**Start with the decision someone has to make.** The four repos below cover different points in a revenue team’s week. Each works with its own inputs. The examples use separate fictional datasets.

## What to run and when

- **Before the shift.** Use [Revenue Skills](https://github.com/ai-gtm-co/revenue-skills) to turn arrivals, staffed hours and replies into a [queue for the shift lead](inbound.md). At migration time, use the same library to reconcile identity, ownership and permissions.
- **When a buyer replies.** [Reply Desk](https://github.com/ai-gtm-co/reply-desk) turns a coded conversation into proposed CRM changes, contact restrictions and questions for a human.
- **Before a forecast call.** [Weekly Close](https://github.com/ai-gtm-co/weekly-close) produces a bridge from the opening pipeline to the current one. Give finance the movement by currency and route exceptions to the people who can resolve them.
- **Before changing the queue.** [Forecast Backtest](https://github.com/ai-gtm-co/forecast-backtest) holds seller capacity fixed so differences in ranking can be evaluated fairly.

## Connect the reviews

Start with a [column map](https://github.com/ai-gtm-co/revenue-skills/blob/main/docs/projection.md) and an independent roster of expected IDs. Keep raw exports private and record the cutoff used for each decision. The [integration patterns](https://github.com/ai-gtm-co/revenue-skills/blob/main/workflows/patterns.md) show how to pass results to an owner and recover from a failed delivery.

For account-level coordination, [Motive Graph](https://github.com/MotiveGraph) models dependencies, deadlines and execution permissions. Its [component guide](https://github.com/MotiveGraph/.github/blob/main/profile/work.md) explains what each local tool verifies.

## Revenue Skills

**Which accounts need a data steward?**

A4 and A5 share an external key after case normalization. They carry $250 and $220 of exposure. The rows have several defects.

**Decision.** Count $470 once. Keep both rows and verify identity, permission and coverage before acting.

**Change one input.** Remove one row and compare against the independent roster. A warning can disappear when the input becomes incomplete.

[Map your inputs](https://github.com/ai-gtm-co/revenue-skills/blob/main/docs/bring-your-data.md) &nbsp; · &nbsp; [Read the output](https://github.com/ai-gtm-co/revenue-skills/blob/main/docs/example-decision.json) &nbsp; · &nbsp; [Projection logic](https://github.com/ai-gtm-co/revenue-skills/blob/main/workflows/intake.py)

## Weekly Close

**What changed on the same reporting rule?**

<picture>
  <source media="(max-width: 600px)" srcset="images/decision-small.svg">
  <img src="images/decision.svg" width="940" alt="New deals add $5,500 and resizing subtracts $1,377.01. Under the previous rule the increase is $4,122.99. Including discovery adds $1,800.">
</picture>

New deals add $5,500. Existing deals shrink by $1,377.01. The report also starts including discovery.

**Decision.** Report $4,122.99 of movement at the old definition and $1,800 of definition change. Separately investigate the missing €75.19.

**Change one input.** Apply the new rule to both weeks. The comparable movement becomes $4,923.00. Say which rule the meeting uses.

[Map your inputs](https://github.com/ai-gtm-co/weekly-close/blob/main/docs/bring-your-data.md) &nbsp; · &nbsp; [Read the output](https://github.com/ai-gtm-co/weekly-close/blob/main/docs/example-decision.json) &nbsp; · &nbsp; [Bridge calculation](https://github.com/ai-gtm-co/weekly-close/blob/main/cases/weekly/bridge.py)

## Reply Desk

**What survives a corrected seat count?**

A buyer asks about 41 seats, corrects the count to nine and asks to stop marketing. Single sign-on still matters.

**Decision.** The illustrative plan moves from $420 to $159 per month. Preserve the stop instruction independently. Require evidence that a provider actually applied it.

**Change one input.** Withdraw access to the supporting message. Hold the unsupported suggestion without restarting marketing.

[Map your inputs](https://github.com/ai-gtm-co/reply-desk/blob/main/docs/bring-your-data.md) &nbsp; · &nbsp; [Read the output](https://github.com/ai-gtm-co/reply-desk/blob/main/docs/example-decision.json) &nbsp; · &nbsp; [Reply rules](https://github.com/ai-gtm-co/reply-desk/blob/main/engine.mjs)

## Forecast Backtest

**Should the challenger replace the forecast ranking?**

The challenger finds two early wins. The baseline finds two later wins at the same review budget.

**Decision.** The overall result is tied at two captured wins each. Changing the tie order at the final review slot puts the challenger between one win behind and a tie. Keep the current ranking.

**Change one input.** Hide later outcomes from the early decision. Compare the same populations, capacity and cutoffs before scoring either method.

[Map your inputs](https://github.com/ai-gtm-co/forecast-backtest/blob/main/docs/bring-your-data.md) &nbsp; · &nbsp; [Read the output](https://github.com/ai-gtm-co/forecast-backtest/blob/main/docs/example-decision.json) &nbsp; · &nbsp; [Ranking logic](https://github.com/ai-gtm-co/forecast-backtest/blob/main/forecast/capacity.py)

## Keep exploring

Try a second pipeline example, a source correction and a routing disagreement. [Open the field notes](practice.md) or [follow the decision](review.md).
