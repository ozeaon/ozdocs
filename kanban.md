# From design to release

Use [Ozeaon Task Manager](https://task.ozeaon.net/) to find the owner, decision and evidence for a change. Boards can group stages differently. Keep review and QA as separate decisions even when a board combines them.

## Design

| Stage | What the next person needs |
| --- | --- |
| 1. Specs Pending | The business analyst (BA) and project manager (PM) describe the problem, users, roles and expected behaviour. |
| 2. Ready for Design | The designer has a reviewed specification and knows which flows to cover. |
| 3. Design in Progress | Designer and BA resolve missing states together, including errors, empty results and mobile layouts. |
| 4. Design Review | The decision maker signs off the experience. Record any changes to the specification. |
| 5. Create Dev Tickets | Split broad areas into testable changes. Link the design and specification to each ticket. |
| 6. Design Done | The reference design is frozen. Use a [change request](change-requests.md) for subsequent changes. |

A small copy correction can stay on one ticket. A settings redesign usually needs several. Saving an email preference and delivering an email have different success criteria and can be reviewed separately.

## Delivery

| Stage | Who acts next | Exit evidence |
| --- | --- | --- |
| 7. Ready for Dev | Developer | Scope, prerequisites and acceptance cases are clear. |
| 8. Dev In Progress | Developer | A focused PR names its deliverable and describes how to verify it. |
| 9. Code Review | Reviewer | The reviewer checks the actual diff, required checks and effects on adjacent features. |
| 10. QA | QA reviewer | The result names the tested revision, environment, roles and any cases left open. |
| 11. Done | Delivery owner | The change merged. Link the result and list any remaining deployment, verification or activation work separately. |

A review change can invalidate preview evidence. Check the revision before handing it to QA. If QA finds a defect, return it to the developer with the smallest reproducible case, then review the correction. Keep a blocked ticket with a named next action and the evidence needed to resume it.

## Shared dependencies

If two PRs change the same workflow, schema or permission check, agree which goes first. Prepare the second change while waiting. After the first merges, confirm its actual revision, compare the shared paths again and repeat the affected checks. See [Release evidence](release-evidence.md).
