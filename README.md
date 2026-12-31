# Ozeaon team guide

Use [Platform and roadmap](platform-and-roadmap.md) to check what members can do today. Use the guides below to turn a proposed change into a reviewed release.

| I need to… | Start here |
| --- | --- |
| Understand the product or answer a support question | [Current features and roadmap](platform-and-roadmap.md) |
| Define a feature and agree its scope | [New feature process](new-feature-process.md) · [Documentation conventions](documentation-conventions.md) |
| See who acts next | [From design to release](kanban.md) |
| Report a bug or change an approved design | [Change requests](change-requests.md) · [Design omissions](design-omissions.md) |
| Open a PR and check the ticket link | [Pull requests and Task Manager](pr-ticket-rules.md) |
| Test a specific build | [Preview environments](preview-environments.md) |
| Decide whether a change is ready | [Release evidence and handoff template](release-evidence.md) |

## Where to record work

Keep the owner, current decision and evidence on the [Task Manager](https://task.ozeaon.net/) ticket. Use the pull request for the code change and its checks. The [Ozeaon Wiki](https://ozeaon.github.io/ozeaon-wiki/) explains the application’s design, and the [application repository (team access)](https://github.com/ozeaon/ozeaon-v2) holds the implementation.

For example, saving notification preferences, delivering an email and allowing a member to cancel deletion are separate user journeys. Document them independently so a completed settings change cannot be mistaken for an email or account rollout.

When a release changes what people can do, update the status guide and the relevant Wiki pages. Keep these public documents free of test logins, customer records and private operational evidence.
