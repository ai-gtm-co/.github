# Which question does your team own?

[Profile](README.md) · [Worked decisions](work.md) · [Change the definition offline](Review.html)

The library organizes 121 skills into eight packs. The 29 playbooks connect the 116 runnable checks. Five additional procedures require human judgment. Choose the smallest pack that addresses your current problem.

In a complete copy of [Revenue Skills](https://github.com/ai-gtm-co/revenue-skills), run the commands below from its root. The profile itself contains the field notes.

~~~sh
python -I -B -S gtm.py pack
python -I -B -S gtm.py pack migration --to ../crm-review
~~~

## CRM migration and data quality

[Open the full pack and its skills](https://github.com/ai-gtm-co/revenue-skills/blob/main/TEAMS.md#crm-migration-and-data-quality)

**Can the team switch systems without changing account ownership or dropping an event?**

Bring a source export, a staged export, a separately prepared roster and the site crosswalk. Pause cutover when a population, site or replay cannot be reconciled.

This pack includes 11 skills. Start with CRM cutover, revenue data incident, account research triage.

~~~sh
python -I -B -S gtm.py pack migration
~~~

## Inbound and territory operations

[Open the full pack and its skills](https://github.com/ai-gtm-co/revenue-skills/blob/main/TEAMS.md#inbound-and-territory-operations)

**Can the right owner act before the original deadline?**

Bring dated arrivals, available territories, access decisions, delivery records and the original response clock. Keep the restriction in force if reachability, permission or ownership is unclear.

This pack includes 14 skills. Start with inbound response and routing, from signal to sales owner, inbound response coverage.

~~~sh
python -I -B -S gtm.py pack inbound
~~~

## Demand generation and lifecycle

[Open the full pack and its skills](https://github.com/ai-gtm-co/revenue-skills/blob/main/TEAMS.md#demand-generation-and-lifecycle)

**Which campaigns deserve another dollar once the conversion window closes?**

Bring spend, audience membership, exclusions, delivery receipts, conversion history and the attribution window. Withhold the rate if exposure, eligibility or the observation window is incomplete.

This pack includes 17 skills. Start with acquisition quality, campaign decision review, campaign allocation, conversion correction review.

~~~sh
python -I -B -S gtm.py pack growth
~~~

## Sales engineering and enablement

[Open the full pack and its skills](https://github.com/ai-gtm-co/revenue-skills/blob/main/TEAMS.md#sales-engineering-and-enablement)

**Can a seller make this claim to this account and still deliver the promised demo?**

Bring the buyer brief, permitted source editions, cited claims and current specialist availability. Withhold unsupported claims. Recheck permissions and capacity before making a commitment.

This pack includes 21 skills. Start with buying committee review, specialist scheduling, product claims and localization, sales enablement evidence, customer reference selection.

~~~sh
python -I -B -S gtm.py pack sales
~~~

## Pipeline and forecast management

[Open the full pack and its skills](https://github.com/ai-gtm-co/revenue-skills/blob/main/TEAMS.md#pipeline-and-forecast-management)

**Would the forecast survive the data cutoff and the same staffing budget?**

Bring dated opportunity snapshots, stage policies, staffing limits and historical rate vintages. Rebuild the comparison if any information arrived after its stated cutoff.

This pack includes 13 skills. Start with pipeline and forecast, territory and forecast review, forecast reconstruction.

~~~sh
python -I -B -S gtm.py pack forecast
~~~

## Deal desk and revenue accounting

[Open the full pack and its skills](https://github.com/ai-gtm-co/revenue-skills/blob/main/TEAMS.md#deal-desk-and-revenue-accounting)

**Which offer fits the constraints, and what should finance reconcile after booking?**

Bring time-limited approvals, contribution, fulfillment capacity, billing schedules, cash receipts and contract changes. Escalate expired terms and separate booked, billed, collected and recognized amounts.

This pack includes 16 skills. Start with quote to commission, month-end close, subscription economics, discovery under a deadline.

~~~sh
python -I -B -S gtm.py pack commercial
~~~

## Renewal and expansion

[Open the full pack and its skills](https://github.com/ai-gtm-co/revenue-skills/blob/main/TEAMS.md#renewal-and-expansion)

**Where does a renewal need intervention before a commercial exception becomes necessary?**

Bring the renewal calendar, usage, onboarding evidence, entitlement history and permitted concessions. Hold an expansion recommendation if identity, contract scope or the renewal baseline is unresolved.

This pack includes 13 skills. Start with activation to renewal, renewal concessions, lifecycle and revenue measurement.

~~~sh
python -I -B -S gtm.py pack retention
~~~

## Revenue data and automation

[Open the full pack and its skills](https://github.com/ai-gtm-co/revenue-skills/blob/main/TEAMS.md#revenue-data-and-automation)

**Can a workflow absorb late data, retries and manual review within its capacity?**

Bring partition inventories, event and shipment keys, delivery evidence, staffing rates and workload estimates. Stop the backfill when coverage or idempotency is unproven. Budget for human rework separately.

This pack includes 16 skills. Start with warehouse repair, fulfillment and weekly reporting, workflow economics, capacity and experiment design.

~~~sh
python -I -B -S gtm.py pack data
~~~

Take one pack at a time. A single check can reveal a problem without establishing its cause. Verify the business definition and the decision owner before using the result.
