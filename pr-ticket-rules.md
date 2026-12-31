# Pull requests and Task Manager

These instructions apply to [ozeaon-v2](https://github.com/ozeaon/ozeaon-v2). Start with the deliverable in [Task Manager](https://task.ozeaon.net/). Record what the user should be able to do and how a reviewer can check it.

## Link the work

Put the real ticket on a line of its own in the pull request description. For example, if the PR completes ticket OZN-123, the raw line would be

```text
Closes OZN-123
```

Copy the text inside the example without the code fence. Leave off bullets, prefixes, backticks and punctuation. Repeat the keyword on a separate line for every deliverable the PR actually completes.

- **One ticket, several PRs.** Reference the ticket in earlier descriptions without a closing keyword. Close it in the final PR. If an earlier change is independently deliverable, use its own ticket.
- **Several programmes.** Describe the dependency. Keep the corresponding product decision and verification with the owning team.
- **Standalone documentation or maintenance.** If the change genuinely has no ticket, explain why and use the repository’s `no-ticket` label. A feature with unfinished work still needs correct tracking.
- **Drafts.** Prepare the description while drafting. A status may appear only after the PR becomes ready.

## Before requesting a merge

1. Check the raw description, the files changed and the target branch. A branch name or commit footer alone cannot link the PR.
2. On the current PR head, verify **Ticket ID** and **Migration permission lint**. Resolve missing or failed checks. Check the repository’s live review rules for the changed paths.
3. Link the relevant [preview](preview-environments.md), QA record and outstanding risks. Give skipped or unrun cases their own entry.
4. Recheck the head and base before merging. Record the resulting commit and [release evidence](release-evidence.md) on the ticket.

The application’s [workflow guide (team access)](https://github.com/ozeaon/ozeaon-v2/blob/main/docs/workflows.md#task-manager-tickets) explains the ticket integration. Old examples using Monday board identifiers predate the current application workflow.
