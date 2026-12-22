<h1><picture>
  <source media="(max-width: 600px)" srcset="docs/cover-small.svg">
  <img src="docs/cover.svg" width="1200" alt="Assignment Review · One available reviewer still leaves $46,500.01 on hold. Fictional example.">
</picture></h1>

[**Run the example**](#run-the-example) &nbsp; · &nbsp; [Compare two decisions](docs/decision-note.md) &nbsp; · &nbsp; [Use your data](docs/bring-your-data.md) &nbsp; · &nbsp; [Operator guide](docs/operator-guide.md) &nbsp; · &nbsp; [Input](examples/branch-queue.json) &nbsp; · &nbsp; [Saved results](docs/results.json) &nbsp; · &nbsp; [Source](assignment_review/queue_view.py)

**One available reviewer still leaves $46,500.01 on hold.**

A transfer put one open deal on the wrong branch. The reviewer has a single slot. Filling that slot changes who can investigate the case. It leaves both the amount held and the original due time intact.

## Run the example

Open a terminal at the root of the extracted folder. Use Python 3.12. The fictional example runs locally without installing packages or connecting an account.

~~~sh
python -I -B -S try_case.py
python -I -B -S try_case.py --json
~~~

The first command checks each saved outcome. The second prints the evidence behind it. Exit 0 from the rehearsal means the outputs match, including any holds. Open [Review.html](Review.html) locally to make your own call and compare the outcomes.

## Who should work the held deal next?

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

## How the decision works

The queue contains opaque references. Inspect the observed and approved branch separately, even when two offices share a parent account. Sort by the original UTC deadline, then currency, then decreasing amount within that currency. A stable reference breaks a final tie.

## Change the inputs

Copy the necessary inputs to a private folder outside the repository. Preserve a baseline and use a separate, authorized source for the facts that govern the decision. Start with the bundled example below.

~~~sh
python -I -B -S review.py --queue examples/branch-queue.json --slots 1 --at 2026-12-01T15:01:00Z
~~~

Run the final command with zero slots at the same UTC time. The item should be waiting and overdue. Set the clock back to the instant of the deadline and it should still be waiting, with overdue false.

[Follow the input rules](docs/operator-guide.md) · [See the exact commands and exit codes](docs/replay.md)

## Who decides next

The sales operations steward must decide the branch from the underlying records. Record the original reference and view with that decision. Reload the queue after a correction. An exported review slot cannot confer CRM permission.

The queue reader checks shape, owner consistency and time. It cannot authenticate the operator or verify the CRM evidence behind a redacted reference. Use a fresh export from the owner.

## Review a folder

One slot covers the overdue case. The $46,500.01 stays on hold. This is the fictional input for the folder command.

~~~sh
python -I -B -S handoff.py --example
~~~

Expect `HOLD` and exit 3. Confirm the assigned cases with the site steward. Capacity cannot lift a hold.

[Set up your own folder](docs/bring-your-data.md) · [Expected summary](docs/example-decision.json) · [Change one condition](docs/changed-decision.json) · [Command reference](workflow.json)

## In the next review

Track overdue cases without a reviewer at each staffing cutoff, then count held cases released without a decision. A smaller visible queue can hide both problems.

[Compare both results and prepare the owner’s decision note](docs/decision-note.md)

## Scope and feedback

Version 0.3.0. No open-source license is supplied for the original work. After extraction, open [Handbook.html](Handbook.html) to search the guides offline. On GitHub the HTML links display source code. [Safe use](SECURITY.md) · [Report a discrepancy](CONTRIBUTING.md)

[Type and illustration notices](docs/design/README.md)
