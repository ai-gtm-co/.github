<h1><picture>
  <source media="(max-width: 600px)" srcset="images/overview-small.svg">
  <img src="images/overview.svg" width="1200" alt="ai-gtm.co · Revenue workflows you can run. 121 skills, 29 playbooks and eight team packs.">
</picture></h1>

**Bring a CRM export, a campaign report or last week’s forecast.** Start with the question your team needs to settle. Each workflow names the records it needs, the decision it can support and what a person still has to verify.

[**Revenue Skills**](https://github.com/ai-gtm-co/revenue-skills) &nbsp; · &nbsp; [Download a team pack](https://github.com/ai-gtm-co/revenue-skills/releases/tag/v0.3.0) &nbsp; · &nbsp; [Choose by role](teams.md) &nbsp; · &nbsp; [Warehouse models](https://github.com/ai-gtm-co/revenue-skills/tree/main/warehouse)

## Start with the work on your desk

| What happened | Bring | Open |
| --- | --- | --- |
| A CRM import changed the owner of a deal. | Source and destination rows, stable IDs and an independent account roster. | [Revenue Skills](https://github.com/ai-gtm-co/revenue-skills/blob/main/docs/bring-your-data.md) |
| The pipeline number jumped after a stage change. | Two opportunity snapshots and both versions of the inclusion rule. | [Weekly Close](https://github.com/ai-gtm-co/weekly-close/blob/main/docs/pipeline-diff.md) |
| A buyer changed a quote and opted out in one reply. | Coded reply events, contact IDs and current channel preferences. | [Reply Desk](https://github.com/ai-gtm-co/reply-desk/blob/main/docs/inbox-to-crm.md) |
| A new forecast ranking needs to earn its place. | Historical scores, outcomes known by the cutoff and weekly review capacity. | [Forecast Backtest](https://github.com/ai-gtm-co/forecast-backtest/blob/main/docs/bring-your-data.md) |

## How much of Friday’s growth was real?

In this fictional close the dashboard shows a **$5,922.99** increase in pipeline. The team started counting discovery deals this week. Sales operations needs to explain both changes before finance signs off.

<picture>
  <source media="(max-width: 600px)" srcset="images/decision-small.svg">
  <img src="images/decision.svg" width="940" alt="Fictional weekly close. New deals add $5,500, resizing subtracts $1,377.01 and the definition change adds $1,800.">
</picture>

Under last Friday’s rule, new deals and resizing contributed **$4,122.99**. Counting discovery contributed the other **$1,800**. The team can explain the dollar bridge and still hold the close for an unresolved euro exception. Each currency needs its own reconciliation.

[Inspect the calculation](https://github.com/ai-gtm-co/weekly-close/blob/main/cases/weekly/bridge.py) · [Run a close with your own files](https://github.com/ai-gtm-co/weekly-close/blob/main/docs/bring-your-data.md) · [Try another definition](review.md)

For your own review, [map two ordinary exports](https://github.com/ai-gtm-co/weekly-close/blob/main/docs/friday.md). Give finance the currency breakdown and each seller only their open questions. The next week keeps the original deadlines.

## Which campaign gets the budget?

First touch gives search $745. Last touch gives it $100. Customers paid the same $1,385 either way. [Compare attribution on your own exports](https://github.com/ai-gtm-co/revenue-skills/blob/main/skills/gtm-campaign-attribution/references/attribution.md) and [check the invoice trail](https://github.com/ai-gtm-co/revenue-skills/blob/main/workflows/campaigns.md) before reallocating spend.

## Build the workflow around a decision

**Growth and demand generation.** Pair the exact ad and landing page with their approval. Check whether the campaign has had time to convert before reallocating spend. Follow attributed deals through invoice and payment records.

[Creative clearance](https://github.com/ai-gtm-co/revenue-skills/tree/main/skills/gtm-creative-clearance) · [Sequence health](https://github.com/ai-gtm-co/revenue-skills/tree/main/skills/gtm-sequence-health) · [Follow the same $1,385 under two credit rules](https://github.com/ai-gtm-co/revenue-skills#which-campaign-earned-the-sale)

**Inbound and sales operations.** Separate arrival, assignment, acceptance and first human response. A timely automated reply can hide a lead that no seller has accepted.

[Check owner acceptance](https://github.com/ai-gtm-co/revenue-skills/tree/main/skills/gtm-owner-acceptance) · [Audit response times](https://github.com/ai-gtm-co/revenue-skills/tree/main/skills/gtm-lead-response) · [Review a mixed reply](https://github.com/ai-gtm-co/reply-desk)

**Forecast and retention.** Rebuild the deal as the team knew it at the cutoff. Keep forecast errors separate from seller prioritization. Anchor renewal work to notice dates and contract versions.

[Backtest a ranking](https://github.com/ai-gtm-co/forecast-backtest) · [Review calibration](https://github.com/ai-gtm-co/revenue-skills/tree/main/skills/gtm-forecast-audit) · [Build a renewal queue](https://github.com/ai-gtm-co/revenue-skills/tree/main/skills/gtm-renewal-calendar)

## Use a private export

Start with the [field contracts](https://github.com/ai-gtm-co/revenue-skills/blob/main/schemas/README.md). Keep extracts outside the checkout. Map the columns, declare units and cutoffs, and reconcile record counts to a source you trust. Review the resulting holds with the person who owns the decision.

The library contains 116 local checks and five human procedures. Examples are fictional. The tools do not contact buyers or update live systems.

[Four worked decisions](work.md) · [Browse the 29 playbooks](https://github.com/ai-gtm-co/revenue-skills/blob/main/workflows/README.md) · [Offline handbook](Handbook.html) · [Design credits](design/README.md)
