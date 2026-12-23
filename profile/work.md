# Four reviews for a revenue team

[Profile](README.md) · [Run an inbound handoff](inbound.md) · [Offline case](Review.html) · [Additional scenarios](practice.md)

Start with the decision, then compare the output to the underlying records. Each case uses a separate fictional population. The links lead to the input contract, a saved result and the implementation.

## Revenue Skills

**Which accounts need a data steward?**

A4 and A5 share an external key after case normalization. They carry $250 and $220 of exposure. The rows have several defects.

**Decision.** Count $470 once. Keep both rows and verify identity, permission and coverage before acting.

**Change one input.** Remove one row and compare against the independent roster. A warning can disappear when the input becomes incomplete.

[Map your inputs](https://github.com/ai-gtm-co/revenue-skills/blob/main/docs/bring-your-data.md) &nbsp; · &nbsp; [Read the output](https://github.com/ai-gtm-co/revenue-skills/blob/main/docs/example-decision.json) &nbsp; · &nbsp; [Projection logic](https://github.com/ai-gtm-co/revenue-skills/blob/main/workflows/intake.py)

## Weekly Close

**What changed on the same reporting rule?**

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
