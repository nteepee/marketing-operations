# From campaign review to work order

**Node.js · Express · JavaScript**

When a weekly marketing review ends with “improve demand on this route,” somebody still has to decide what to change, who owns it and how the team will judge the result. I built a workspace to keep those decisions connected.

![Marketing OS workflow. Select a unit, approve a plan, then track the result.](assets/workflow.png)

## How it works

Each business unit gets its own dashboard. Once someone selects a unit, the workspace carries that context into reports, tasks and approvals. A manager can review a decision alongside the information that led to it.

I separated the decision from the work order. A proposal can change while it is under review. Once approved, it becomes a set of tasks with a place to record the outcome. That record gives the next review a starting point.

## A scenario I design for

A team might see weak demand on a weekday and propose a creative test. A manager reviews the plan, the campaign owner runs the test, and the team can return to the original decision when the next report arrives.

## The trade-off

The extra approval step adds friction. I use it where the team is about to commit effort or spend, while day-to-day reporting stays easy to browse.

## Related projects

- [Campaign review](https://github.com/nteepee/nteepee/blob/main/projects/campaign-review.md) — Turning a weekly report into a decision
- [Creator booking](https://github.com/nteepee/nteepee/blob/main/projects/creator-booking.md) — Two views of the same campaign
- [Design Studio](https://github.com/nteepee/nteepee/blob/main/projects/design-studio.md) — Keeping a poster editable after the first export

---

[Phil Nguyen](https://github.com/nteepee) · [Next case study · Support AI](https://github.com/nteepee/customer-ai) · [Portfolio](https://profile.philng.name.vn/)
