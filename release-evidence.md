# Release evidence

A reader should be able to tell what changed, who can use it and which evidence supports that claim. A member can already save an email preference while delivery remains off. Treat those as two separate outcomes.

## Evidence by stage

| Stage | Record | Question it answers |
| --- | --- | --- |
| Source review | Base, head, changed files, reviewer and verdict | Does this exact change implement the intended behaviour? |
| CI and preview | Run, attempt, deployed revision, executed cases and skips | Which paths actually passed in isolation? |
| Merge | Final commit and effective file changes | What reached the default branch? |
| Deployment | Environment and deployment result | Which application build is serving traffic? |
| Database change | Applied version or refusal, verified by the authorised owner | Did the target environment accept the change? |
| Activation | Audience, application and database settings, approval and observed behaviour | Who can use the feature now? |

Some changes stop after documentation review. For a feature rollout, list the stages that remain open. A passing build alone cannot confirm the live database or the state of a release switch.

## Checks worth keeping separate

- **Home and images.** Record the first page response, map data, globe rendering and image loads separately. Check a public image and a restricted one under the appropriate roles.
- **Notifications.** Compare a single row, the visible bell batch and the full history. Repeat across accounts and a returning tab. Confirm that withdrawn access stays withdrawn.
- **Email.** Distinguish an event being recorded, an attempted send, provider acceptance and a receipt. Report an unmeasured count as unknown. If an acknowledgement is lost, check the committed result before considering a retry.
- **Deletion.** Separate immediate deletion from a scheduled request and its cancellation. Use disposable fixtures in an approved environment. Test expiry, repeated requests and a fresh sign-in.
- **Ownership.** Compare acceptance with cancellation in either order. Verify one owner, preserved attribution and no duplicate side effects. Keep independent transfers separate from a handover during deletion.

## Example handoff

> **Change** — Notification history after switching accounts.
>
> **Evidence** — The personal and organisation lists stayed separate in a desktop preview. The mobile cases never started because the browser installation timed out.
>
> **Decision** — Keep mobile coverage open. The QA owner will attach the result for the same revision or identify the new build.

## Copy into the ticket

```text
Change and affected roles
PR, base, head and preview revision
Run, attempt and checks that actually ran
First failure, retries, skips and unmeasured items
Review verdict and scope
Deployment, database and activation status where relevant
Remaining action, owner and next decision
Evidence links with sensitive data removed
```

Keep the status record in Task Manager. Use public documentation for repeatable guidance and product behaviour.
