[**ai-gtm.co**](https://ai-gtm.co/) · [Motive Graph](https://motivegraph.com/) [(GitHub)](https://github.com/MotiveGraph) · [Samuel](https://github.com/samuelgtm)

<h1><picture>
  <source media="(max-width: 660px)" srcset="images/overview-small.svg">
  <img src="images/overview.svg" width="1280" alt="ai-gtm.co · 121 skills for GTM agents. Eight team packs and 29 playbooks cover acquisition, sales, operations and retention.">
</picture></h1>

**Give a revenue agent a job your team does every week.** Find the demo requests that still need a human reply. Explain why the pipeline moved. Flag renewals where the notice date comes before the next account review.

[**Revenue Skills**](https://github.com/ai-gtm-co/revenue-skills) · [Install one skill](https://github.com/ai-gtm-co/revenue-skills/blob/main/docs/agents.md#install-a-folder) · [Choose a team pack](teams.md) · [Browse all 121 skills](https://github.com/ai-gtm-co/revenue-skills/blob/main/CATALOG.md)

## Who needs a call right now?

Give an agent the [lead response skill](https://github.com/ai-gtm-co/revenue-skills/tree/main/skills/gtm-lead-response), the intake export, staffing calendar and reply log. Here’s a request you can use with the [sample files](https://github.com/ai-gtm-co/revenue-skills/tree/main/examples/agent-inbound).

> Use $gtm-lead-response to prepare the 10:15 UTC handoff. Our target is 15 staffed minutes. Put people still waiting first. Separate late replies from open work and show the events behind each decision. Keep the queue private and leave ownership unchanged.

<picture>
  <source media="(max-width: 660px)" srcset="images/inbound-small.svg">
  <img src="images/inbound.svg" width="1120" alt="Example at 10:15 UTC. D02 is still waiting at 44 staffed minutes and D05 is due at 15. People replied to D03 at 17 minutes, D01 at 15 and D04 at 2.">
</picture>

**D02 goes first.** A bot replied in a minute. The buyer has now waited 44 staffed minutes for a person. D05 just reached the target and needs a rep too.

D01 waited 15 staffed minutes too. Seven fell before a break and eight after it. A rep replied exactly on time, so D01 stays out of the callback queue.

[**Run the five leads**](inbound.md) · [Map your own CSVs](inbound.md#use-your-own-exports) · [Inspect the clock](https://github.com/ai-gtm-co/revenue-skills/blob/main/skills/gtm-lead-response/scripts/run.py)

## From a campaign to a revenue review

**Which campaign deserves more budget?** In the [attribution example](https://github.com/ai-gtm-co/revenue-skills#which-campaign-earned-the-sale), switching to last touch gives the webinar $695 more credit. Buyers paid the same $1,385. Reconcile payments to invoices, then compare [margin against a holdout](https://github.com/ai-gtm-co/revenue-skills/tree/main/skills/gtm-campaign-margin) before moving spend.

**Who should follow up?** A buyer asks for a revised quote and opts out of marketing in the same reply. [Reply Desk](https://github.com/ai-gtm-co/reply-desk/blob/main/docs/inbox-to-crm.md) separates the quote request from the channel restriction. The account owner can prepare the revision while marketing stays paused.

**How much did pipeline grow?** In this sample [Weekly Close](https://github.com/ai-gtm-co/weekly-close), the dashboard rose by $5,922.99. Finance needs to know how much came from a change in the reporting rule.

<picture>
  <source media="(max-width: 600px)" srcset="images/decision-small.svg">
  <img src="images/decision.svg" width="940" alt="New deals add $5,500 and resizing subtracts $1,377.01. Under the previous rule the increase is $4,122.99. Including discovery adds $1,800.">
</picture>

Keep last week’s rule and the increase is **$4,122.99**. Counting discovery adds the remaining **$1,800**. [Run the bridge on two exports](https://github.com/ai-gtm-co/weekly-close/blob/main/docs/friday.md) or [change the definition](review.md).

**Which deals earn a manager’s time?** Give two rankings the same number of review slots. [Forecast Backtest](https://github.com/ai-gtm-co/forecast-backtest) uses the evidence available at each cutoff and shows whether a different tie order reverses the result.

## Build it into your stack

- [**The skill catalog**](https://github.com/ai-gtm-co/revenue-skills/blob/main/catalog.json) gives each skill a request, input mode and entry point. Install the entire skill folder so the agent can read the references and run its checks.
- [**29 playbooks**](https://github.com/ai-gtm-co/revenue-skills/blob/main/workflows/README.md) connect the reviews. Start with a [connector handoff](https://github.com/ai-gtm-co/revenue-skills/blob/main/workflows/patterns.md) or combine exceptions into a [meeting agenda](https://github.com/ai-gtm-co/revenue-skills/blob/main/docs/agenda.md).
- [**Warehouse models**](https://github.com/ai-gtm-co/revenue-skills/tree/main/warehouse) keep opportunities, orders, invoices and applied cash at their own grain. Check keys, counts and currency totals before joining them.

Of the 121 skills, 105 accept mapped CSVs, 11 run on specialized inputs and five guide a human review. The examples use fictional records. The scripts run locally and leave live systems untouched. Check where your agent sends files and tool output before using private data.

[Four worked reviews](work.md) · [Download team packs](https://github.com/ai-gtm-co/revenue-skills/releases/tag/v0.3.0) · [Offline handbook](Handbook.html) · [Design credits](design/README.md)
