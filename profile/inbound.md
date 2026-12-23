# Run an inbound handoff from three exports

[ai-gtm.co](README.md) · [Revenue Skills](https://github.com/ai-gtm-co/revenue-skills) · [Agent setup](https://github.com/ai-gtm-co/revenue-skills/blob/main/docs/agents.md) · [Team packs](teams.md)

A fast automated acknowledgment can hide an unanswered demo request. At handoff, give the shift lead a short list of buyers still waiting and a separate list of cases for coaching. A late reply belongs in the second list.

## Reproduce the 10:15 handoff

Use Python 3.12 at the root of [Revenue Skills](https://github.com/ai-gtm-co/revenue-skills). The command reads the [five-lead example](https://github.com/ai-gtm-co/revenue-skills/tree/main/examples/agent-inbound) without writing to the CRM.

~~~sh
python -I -B -S gtm.py agent lead-response --csv examples/agent-inbound/projection.json --register examples/agent-inbound/scope.json --roster examples/agent-inbound/roster.csv --exceptions 10
~~~

Expect `HOLD` and exit code `3`. The runner checked all five leads. Append `--brief` for aggregate counts. Keep the detailed output private when working on real leads.

| Priority | Evidence at 10:15 UTC | Handoff |
| --- | --- | --- |
| 1 · D02 | Arrived at 09:31. A bot answered at 09:32. No human reply in 44 staffed minutes. | Confirm who on shift H-2 can take it now. The first response is 29 minutes overdue. |
| 2 · D05 | Arrived at 10:00. A bot replied at 10:03. The 15-minute target has just been reached. | Confirm coverage on the same shift. Check for a new human reply before contact. |
| 3 · D03 | Arrived at 09:12. A human answered at 09:29. | Review the two-minute delay with the desk lead. Leave it out of the callback queue. |

Two leads need no follow-up from this review. D04 received a reply in two minutes. D01 arrived at 08:53, the desk closed at 09:00 and reopened at 09:30. The 09:38 reply took 45 elapsed minutes and exactly 15 staffed minutes.

[Inspect the arrivals](https://github.com/ai-gtm-co/revenue-skills/blob/main/examples/agent-inbound/leads.csv) · [Check the staffed windows](https://github.com/ai-gtm-co/revenue-skills/blob/main/examples/agent-inbound/shifts.csv) · [Read the replies](https://github.com/ai-gtm-co/revenue-skills/blob/main/examples/agent-inbound/replies.csv)

## Use your own exports

Keep the files in an approved private folder outside the checkout. Confirm that your agent can process those files and its tool output there. Use stable IDs in place of names and omit message bodies.

From the same repository root, inspect the contract and create blank templates in a new sibling directory.

~~~sh
python -I -B -S gtm.py agent lead-response --describe
python -I -B -S gtm.py agent lead-response --init ../inbound-review
~~~

1. **Cut one UTC day.** Translate timestamps into whole minutes from midnight on that date. Set the cutoff and target in the projection. Keep overnight cases separate until you have a clock that covers both days.
2. **Map three tables.** For leads, use the stable ID, queue and arrival. For staffed windows, use the shift ID, queue, start and end. For replies, use the event ID, lead ID, time and actor. Classify automated replies as `bot`. Verify the source of any event marked `human`.
3. **Reconcile coverage.** Have a steward supply a separate [scope declaration](https://github.com/ai-gtm-co/revenue-skills/blob/main/examples/agent-inbound/scope.json) and [roster](https://github.com/ai-gtm-co/revenue-skills/blob/main/examples/agent-inbound/roster.csv) from independent controls. A roster derived from the same export cannot reveal missing rows. Resolve overlapping shifts or missing coverage before trusting the clock.

Put your mapped CSVs beside `projection.json`, using the template filenames. With the controls saved as `scope.json` and `roster.csv` in that directory, run the summary first.

~~~sh
python -I -B -S gtm.py agent lead-response --csv ../inbound-review/projection.json --register ../inbound-review/scope.json --roster ../inbound-review/roster.csv --brief
~~~

If you get `INVALID`, fix the file or mapping. If you get `UNVERIFIED`, resolve coverage before reporting a rate. For `HOLD`, replace `--brief` with `--exceptions 10` to inspect up to ten records. Reconcile the total held before treating the list as complete.

## Hand off the right work

The [clock](https://github.com/ai-gtm-co/revenue-skills/blob/main/skills/gtm-lead-response/scripts/run.py) measures time to first human response. It cannot grant consent or prove a rep accepted a lead. Check [owner acceptance](https://github.com/ai-gtm-co/revenue-skills/tree/main/skills/gtm-owner-acceptance), current channel permissions and recent activity before anyone reaches out. Keep the original arrival time when ownership changes.

For a weekly review, track open overdue requests, requests due now and replies that came late as three separate counts. Ask the shift lead which buyers still need help and the operations owner which staffing gaps keep recurring.
