> **Moved to [Lead Routing → Deal Triage](https://github.com/samuelgtm/lead-routing/tree/main/deal-triage).** This repository preserves earlier releases and commit history. For current code, download [Lead Routing](https://github.com/samuelgtm/lead-routing) and open `deal-triage/` for the original commands. From the new repository root, run `python -I -B -S agent.py combined example` for the joined review. [Migration and input guide](https://github.com/samuelgtm/lead-routing/blob/main/docs/combined.md).

<h1><picture>
  <source media="(max-width: 600px)" srcset="docs/cover-small.svg">
  <img src="docs/cover.svg" width="1200" alt="Deal Triage · Assign disputed deals without resetting the response clock.">
</picture></h1>

**Give the next review slot to a specific overdue case.** A territory transfer can create more exceptions than the team can handle. Allocate the available slots and show which cases still need an escalation.

[Agent starter](docs/starter.md) · [Run an agent review](docs/agent-run.md) · [Compare runs](docs/agent-run.md#compare-two-reviews)

[**Use your data**](#use-your-own-data) &nbsp; · &nbsp; [Output JSON](docs/example-decision.json) &nbsp; · &nbsp; [Queue format](examples/branch-queue.json) &nbsp; · &nbsp; [Queue logic](assignment_review/queue.py)

| Capacity for the branch review queue | What to expect |
| --- | --- |
| **Bring** | One branch review queue, the UTC review time and the number of available reviewer slots. |
| **Read** | Counts of staffed, waiting and overdue cases, unstaffed exposure by currency and the extra slots needed. |
| **Territory operations** | Separate reviewer assignment from deal ownership. Preserve the original hold until the site steward resolves it. |

Run `python -I -B -S handoff.py --example --brief` for a short decision with the example files. Add `--brief` to your `--folder` command for the same view of a private export. The saved JSON keeps the exact values for reconciliation.

## Who should work the held deal next?

In the fictional queue, one slot covers the overdue case. The entire $46,500.01 stays on hold.

<picture>
  <source media="(max-width: 600px)" srcset="docs/decision-small.svg">
  <img src="docs/decision.svg" width="1080" alt="One available reviewer still leaves $46,500.01 on hold. Fictional case.">
</picture>

| Scenario | Result | Interpretation |
| --- | --- | --- |
| No capacity | **0 slots** | At 14:59 the item needs a reviewer. Its original deadline has one minute left. |
| At deadline | **1 slot** | At 15:00 the case fits. Overdue first becomes true after this instant. The branch dispute still holds the deal. |
| After deadline | **1 min late** | At 15:01 the reviewer still has capacity. Preserve the 15:00 deadline and alert the steward. |

Open the [queue desk](Queue.html) after extraction. Use the local example to review the two branch references, then draft a decision. Return it to a steward who can verify the current view and authority.

[Saved outcomes](docs/results.json) &nbsp; · &nbsp; [Queue view](assignment_review/queue_view.py)

## Hand a case to a different reviewer

Ask the steward for two authorized queue exports for the same snapshot, one from each assignment. Keep the full receiving queue so the case competes for the actual available slots. Run [the transfer check](transfer.py) with the deal reference from CRM Diff, the review clock and a new output path in your private folder.

~~~sh
python -I -B -S transfer.py --previous PRIVATE/first.json --current PRIVATE/current.json --ref REF --at 2026-12-01T14:59:00Z --slots 1 --out PRIVATE/transfer.json
~~~

Use the actual review clock and capacity. The check requires an increased grant revision, a different reviewer, the same evidence and the original due time. Exit 3 keeps the case open. WAITING means there is no review slot yet. REVIEW means a reviewer can investigate the case. Neither state grants permission to change the deal.

[Get the source queues](https://github.com/samuelgtm/crm-diff/blob/main/docs/private-import.md#transfer-a-disputed-deal) · [Check the downstream approvals](https://github.com/MotiveGraph/approval-graph#check-a-transferred-case)

## Who can take the overdue case?

Fictional replay with one change to the input.

| Staffed slots | 1 | 0 |
| --- | --- | --- |
| Overdue without a reviewer | 0 cases | 1 case |
| Waiting for assignment | $0.00 | $46,500.01 |
| Review | [HOLD](docs/example-decision.json) | [HOLD](docs/changed-decision.json) |

With no slot available, escalate the staffing gap. The same $46,500.01 stays on hold in both runs, even after someone takes the case.

[Reproduce the change](docs/bring-your-data.md) · [Copy an agent prompt](docs/starter.md) · [See the correction route](https://github.com/ai-gtm-co/revenue-skills/blob/main/docs/routes.md#correction)

## Use your own data

Use Python 3.12 in the project root. Start in a private workspace with a new sibling folder. The first command creates sample files. The second reads that folder locally.

~~~sh
python -I -B -S handoff.py --init ../assignment-review-input
python -I -B -S handoff.py --folder ../assignment-review-input --at 2026-12-01T15:01:00Z --slots 1
~~~

Keep the original export read-only. Follow the [input map](docs/bring-your-data.md#input-map) to replace the sample files together for one authorized review. Run only the `--folder` command again. Set `--at` to the UTC review time and `--slots` to actual staffing. Keep the inputs and results outside Git.

**Read the result.** Compare `overdue` with `overdue_without_reviewer`. A staffed case can be late. `waiting_minor` is part of the held amount, so adding the two overstates exposure.

[Operator guide](docs/operator-guide.md) · [Decision schema](docs/decision.schema.json) · [Save the decision privately](docs/bring-your-data.md#save-the-decision-privately)

## Review a folder

The folder command uses fictional inputs for this run. One slot covers the overdue case. The $46,500.01 stays on hold.

~~~sh
python -I -B -S handoff.py --example
~~~

Expect `HOLD` and exit 3. Confirm the assigned cases with the site steward. Capacity cannot lift a hold.

[Set up your own folder](docs/bring-your-data.md) · [Expected summary](docs/example-decision.json) · [Change one condition](docs/changed-decision.json) · [Command reference](workflow.json)

## Run the example

From the project root, use Python 3.12 to run the fictional case locally.

~~~sh
python -I -B -S try_case.py
python -I -B -S try_case.py --json
~~~

Use `--json` to inspect the evidence. A successful replay can include a held decision. Open [Review.html](Review.html) locally to compare the outcomes.

## How the decision works

The queue contains opaque references. Inspect the observed and approved branch separately, even when two offices share a parent account. Sort by the original UTC deadline, then currency, then decreasing amount within that currency. A stable reference breaks a final tie.

## Change the inputs

Try one change in a separate practice copy. Keep the original as a baseline.

~~~sh
python -I -B -S review.py --queue examples/branch-queue.json --slots 1 --at 2026-12-01T15:01:00Z
~~~

Run the final command with zero slots at the same UTC time. The item should be waiting and overdue. Set the clock back to the instant of the deadline and it should still be waiting, with overdue false.

[Follow the input rules](docs/operator-guide.md) · [See the exact commands and exit codes](docs/replay.md)

## Who decides next

The sales operations steward must decide the branch from the underlying records. Record the original reference and view with that decision. Reload the queue after a correction. An exported review slot cannot confer CRM permission.

The queue reader checks shape, owner consistency and time. It cannot authenticate the operator or verify the CRM evidence behind a redacted reference. Use a fresh export from the owner.

## In the next review

Track overdue cases without a reviewer at each staffing cutoff, then count held cases released without a decision. A smaller visible queue can hide both problems.

[Compare both results and prepare the owner’s decision note](docs/decision-note.md)

After a steward corrects the office, use [Approval Graph](https://github.com/MotiveGraph/approval-graph) to trace the decisions that relied on it. Bring the recorded correction and a separate dependency register.

## Scope and feedback

Version 0.3.0. No open-source license is supplied for the original work. After extraction, open [Handbook.html](Handbook.html) to search the guides offline. On GitHub the HTML links display source code. [Safe use](SECURITY.md) · [Report a discrepancy](CONTRIBUTING.md)

[Type and illustration notices](docs/design/README.md)
