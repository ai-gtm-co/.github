[**ai-gtm.co**](https://ai-gtm.co/) · [Motive Graph](https://motivegraph.com/) [(GitHub)](https://github.com/MotiveGraph) · [Samuel](https://github.com/samuelgtm)

<h1><picture>
  <source media="(max-width: 660px)" srcset="images/overview-small.svg">
  <img src="images/overview.svg" width="1280" alt="ai-gtm.co · 121 skills for GTM agents. Eight team packs and 29 playbooks cover acquisition, sales, operations and retention.">
</picture></h1>

**Give an agent the next piece of revenue work you need done.** Find the demo requests still waiting for a person. Turn a buyer’s reply into a handoff for the account owner. Explain which deals changed the forecast before the team meets.

[**Revenue Skills**](https://github.com/ai-gtm-co/revenue-skills) includes **121 skills, 29 playbooks, 8 roles and 8 team packs**. Start with a [focused role](https://github.com/ai-gtm-co/revenue-skills/blob/59ce62885a39c4593cd00ea7f3ef42277080d511/TEAMS.md#start-small-with-a-role) for a single job, or install a full team pack. Review your own exports locally and keep the source rows behind each decision.

[Install a skill](https://github.com/ai-gtm-co/revenue-skills/blob/main/docs/agents.md#install-a-folder) · [Choose by team](teams.md) · [Browse the catalog](https://github.com/ai-gtm-co/revenue-skills/blob/main/CATALOG.md) · [Packaged releases](https://github.com/ai-gtm-co/revenue-skills/releases)

## What do you have open?

| File in hand | First decision | Evidence to inspect |
| --- | --- | --- |
| [One opportunity export](https://github.com/ai-gtm-co/revenue-skills/blob/main/docs/pipeline-call.md) | What needs chasing before the pipeline call? | Overdue dates, ownership gaps and coverage by check |
| [An inbound CSV](https://github.com/ai-gtm-co/revenue-skills/blob/main/docs/standup.md) | Who already has a listed owner? | Conflicting IDs, restrictions and records to resolve |
| [Two pipeline snapshots](https://github.com/ai-gtm-co/revenue-skills/blob/main/docs/week.md) | What moved this week? | Slips, transfers, missing records and changes to stage rules |
| [Event bookings and spend](https://github.com/ai-gtm-co/revenue-skills/blob/ac134d21c754b9385d2c58b3681222073fe2aa2b/docs/attendance.md) | What did each confirmed attendee cost? | Five CSV exports, repeat bookings, cancellations and months with spend but no events |
| [Campaign history](https://github.com/ai-gtm-co/revenue-skills/blob/main/docs/marketing.md) | Would a different credit rule change the spending discussion? | Late touches, coverage gaps and approval dates |
| [Renewal records](https://github.com/ai-gtm-co/revenue-skills/blob/main/docs/team.md#renewal) | Which notice needs a decision first? | Signed terms and deadlines |
| [Historical rankings](https://github.com/ai-gtm-co/forecast-backtest) | Would a new queue improve our picks? | Dated outcomes at the same review capacity |

Use the current [Revenue Skills source](https://github.com/ai-gtm-co/revenue-skills) for the first three guides. Start with fictional records. Keep real files and private results in approved storage.

**Try the attendance example** from the Revenue Skills source root with Python 3.12. The three fictional scans represent two people. A later month adds spend even though nobody attended that month.

~~~sh
python -I -B -S attendance.py --csv-dir examples/attendance-csv
~~~

**What if an agent leaves out its citation?** Put the `main` sources for [Forecast Backtest](https://github.com/ai-gtm-co/forecast-backtest/blob/f4a0ff1d0f34ad170940e9b6cdf09c80a028d39d/checks/check_history_coverage.py) and [Revenue Skills](https://github.com/ai-gtm-co/revenue-skills/tree/db159571c3708c37a927a05b005aad974559e8be) side by side as `forecast-backtest` and `revenue-skills`. From `forecast-backtest`, run `python -I -B -S checks/check_history_coverage.py` with Python 3.12. The fictional replay rejects an uncited action even when the decision matches. This check came after v0.4.0.

## Where to start

**Growth and outbound.** Find accounts with a fresh reason to buy. Check [signal quality](https://github.com/ai-gtm-co/revenue-skills/tree/main/skills/gtm-signal-lineage), [creative approvals](https://github.com/ai-gtm-co/revenue-skills/tree/main/skills/gtm-creative-clearance) and [sequence health](https://github.com/ai-gtm-co/revenue-skills/tree/main/skills/gtm-sequence-health). Follow campaign credit through [invoices and payments](https://github.com/ai-gtm-co/revenue-skills/blob/main/workflows/campaigns.md) before changing spend.

**Inbound and sales.** [Build the response queue](inbound.md) from arrivals, shifts and replies. Check [owner acceptance](https://github.com/ai-gtm-co/revenue-skills/tree/main/skills/gtm-owner-acceptance). Use [Reply Desk](https://github.com/ai-gtm-co/reply-desk) to separate a request for a revised quote from an instruction to stop marketing.

**Pipeline and finance.** [Weekly Close](https://github.com/ai-gtm-co/weekly-close) reconciles new deals, changes in value and shifts in reporting rules. [Forecast Backtest](https://github.com/ai-gtm-co/forecast-backtest) tests whether a new ranking would have put better opportunities in front of managers with the same hours available.

**Customer revenue.** Build a [renewal calendar](https://github.com/ai-gtm-co/revenue-skills/tree/main/skills/gtm-renewal-calendar) around notice dates and contract revisions. Check [expansion signals](https://github.com/ai-gtm-co/revenue-skills/tree/main/skills/gtm-expansion-signals) before asking the seller to open a new opportunity.

## Give an agent its first assignment

Install the [lead response skill](https://github.com/ai-gtm-co/revenue-skills/tree/main/skills/gtm-lead-response) and point your agent at the [sample exports](https://github.com/ai-gtm-co/revenue-skills/tree/main/examples/agent-inbound).

> Use $gtm-lead-response to prepare the 10:15 UTC handoff. Our target is 15 staffed minutes. Put buyers still waiting first. Separate late replies from open work. Cite the events behind each decision and leave ownership unchanged.

<picture>
  <source media="(max-width: 660px)" srcset="images/inbound-small.svg">
  <img src="images/inbound.svg" width="1120" alt="Example at 10:15 UTC. D02 is still waiting at 44 staffed minutes and D05 is due at 15. People replied to D03 at 17 minutes, D01 at 15 and D04 at 2.">
</picture>

The shift lead gets two buyers to follow up with. One has waited 44 staffed minutes. The other just reached 15. A third buyer received a late reply and belongs in the coaching review.

[**Run the handoff**](inbound.md) · [Map your CSVs](inbound.md#use-your-own-exports) · [Compare four operating decisions](work.md)

## Build a repeatable workflow

Start with the [data contracts](https://github.com/ai-gtm-co/revenue-skills/tree/main/schemas) and map a private export. The [warehouse models](https://github.com/ai-gtm-co/revenue-skills/tree/main/warehouse) keep opportunities, orders and payments separate so one invoice cannot multiply pipeline. Use the [integration patterns](https://github.com/ai-gtm-co/revenue-skills/blob/main/workflows/patterns.md) to define the owner, review cutoff and recovery steps.

For an agent that needs to coordinate work across a whole account, explore [Motive Graph](https://github.com/MotiveGraph). Its components model what a change affects, which actions are authorized and how to verify delivery.

**Operating limits.** Of the 121 skills, 116 run local checks and five guide human review. The examples use fictional data. The scripts leave live systems untouched. Confirm how your agent handles private files and output before using business data.

[Playbooks](https://github.com/ai-gtm-co/revenue-skills/blob/main/workflows/README.md) · [Offline handbook](Handbook.html) · [Design credits](design/README.md)
