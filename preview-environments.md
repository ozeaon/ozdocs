# Preview environments

A preview lets QA exercise an application change before it reaches production. Eligible PRs get a dedicated Worker and a Supabase preview branch. An open PR alone does not guarantee a running preview.

## Find the build

1. Open the PR from the ticket. Compare the source commit with the commit shown on the checks.
2. Open the **PR** workflow and inspect **Detect changed paths** and **Build & Deploy Preview**. Use the preview link posted for that PR. A URL may stay the same after a new revision.
3. Match the deployment to the revision under review. If the run failed, was cancelled or still points at an earlier build, record the gap before testing.
4. Use designated test accounts and synthetic content. Obtain access through the project’s approved channel. Keep credentials, private links and personal records out of public issues and screenshots.

## What should have run?

| Change | What to expect |
| --- | --- |
| Draft | The regular preview path normally waits for review readiness. Look for an explicit preview request. |
| Documentation only | Path detection may skip the build, database and browser suites. Review the rendered content, links and navigation. |
| Application or database change | Inspect the selected jobs and actual preview. A database check can finish before the browser journeys start. |
| Mobile coverage | Check the device projects and cases that executed. Desktop success alone cannot establish mobile behaviour. |

Staging is a separate, on-demand environment. A test on staging has to identify its own deployed revision.

## Run a focused check

For a notification change, start with a personal account. Read one item, reopen the list, switch to an organisation and check the counts again. Return to the personal account in another tab. Record the role and expected list at each step. For email work, use the authorised isolated fixture. A missing provider key alone cannot tell you whether code tried to send.

If an installer timed out, report the failed step and list the tests it prevented. If a browser assertion failed, include the first error and any retry result separately. Avoid treating a successful retry as an explanation.

## Hand back the result

Put the build, browser, role, steps, result and a redacted evidence link on the ticket. Preserve any evidence needed after closure before the preview is removed. Use the [release checklist](release-evidence.md) for changes involving flags, data or multiple services.
