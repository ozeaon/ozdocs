# Platform and roadmap

Use this guide to decide what to promise a member, what to test in a preview and what still needs release evidence. **Reviewed 31 December 2026** against the application code and release plan. Release settings can differ between environments.

## What people can do today

| Start here | Available journey | Boundary to remember |
| --- | --- | --- |
| [Home](https://app.ozeaon.com/) and [Global View](https://app.ozeaon.com/global-view) | Explore published work and public profiles by place, layer or result. Open Upcoming for project dates and article embargo dates. | A missing map pin can mean a record has no usable public location. Check the list too. |
| [Network](https://app.ozeaon.com/network) and [Organisations](https://app.ozeaon.com/organizations) | Find people and teams. Members can create an organisation, invite people or respond to a join request where permitted. | Membership alone does not grant publishing or ownership rights. |
| [Community](https://app.ozeaon.com/posts) | Share field updates, links and images. Comment, reply, like or repost as an eligible signed-in account. | Check the active identity before posting or sharing. |
| [Articles](https://app.ozeaon.com/articles) | Read research, publish text or a paper PDF, credit authors and connect work to projects. Eligible readers can comment, review or rate. | Article type, publisher settings and the reader’s relationship to the work affect the available actions. |
| [Projects](https://app.ozeaon.com/projects) | Draft, publish and maintain an initiative with team members, goals, dates and supporting material. | A published page and a private draft have different audiences. |
| [Notifications](https://app.ozeaon.com/settings/notifications) | Open unread activity from the bell. Filter history, change read status or delete notices. | The bell acts on its loaded batch. The full page can mark all notices for the active account as read. |
| [Email settings](https://app.ozeaon.com/settings/email-settings) | Keep personal preferences separate from the organisation’s settings. Manage categories where authorised. | Activity delivery remains off. Verification and password recovery follow separate rules. |

**Deletion is permanent in the current production flow.** Members should check the impact on owned work and organisations before confirming. Do not rely on the proposed cancellation period or transfer options when deleting a real account.

## Delivery priorities

| Work | Intended outcome | What to verify before announcing it |
| --- | --- | --- |
| Image delivery, Home and Community | Shorter waits for pictures, the globe and feed content. | Measure page, image and map loading separately. Preserve private-image decisions, retry and the reader’s position. |
| Email recovery and preview isolation | Recover safely from a lost reply. Prevent a preview from contacting real users. | Check the committed outcome before recovery. Record actual attempts, dispatches and receipts separately. |
| Activity email | Notify opted-in members about eligible reviews, comments on their reviews and replies to post comments. | Verify recipient, account, opt-out and unsubscribe handling. A star rating alone sends no email. Mention delivery is still pending. |
| Essential and account email | Keep urgent messages timely and prevent duplicates during retries. | Measure delivery under load, reconcile late replies and agree the rules for restoration, guests and record retention. |
| Notification consistency | Retain only the notices an account is entitled to see. | Exercise first load, scrolling, both bulk actions, account changes, permission withdrawal and a returning tab. |
| Scheduled deletion | Allow cancellation within a proposed 30-day window, followed by a fresh sign-in. | Check expiry, repeated requests, restoration, two tabs and an editor with unsaved changes. A different user must never inherit the draft. |
| Handover during deletion | Offer eligible articles to co-authors and projects to team members. | Check acceptance, expiry, cancellation and the outcome for work nobody accepts. Preserve authorship and licences. |
| Independent transfers | Offer an organisation, project or article without deleting the owner’s account. | Verify both orders of simultaneous decisions, one final owner and safe recovery after a lost reply. |

## Other planned capabilities

- **Social features** include following, connections, audience controls and blocking. The existing public directory can operate independently.
- **Payments and Portfolio** cover funding, earnings and account activity. Verify financial permissions and notice visibility before rollout.
- **Learning and onboarding** include a browsable resource catalogue and guided first steps. Publishing resources and accessing them are separate permissions.
- **Longer-term ideas** include saved notes and bookmarks, educational quizzes, events, messaging and community governance. These have no release date here.

## Example for a support reply

A member asks why switching on **Reviews & Ratings** did not send an email after a rating. Explain that the preference is saved for the selected account. A rating by itself does not trigger a message, and the optional Activity delivery service is still off. Direct the member to notification history to check in-app activity.

Update the affected row when a rollout changes. Record the date, audience and observable behaviour. Keep deployment logs, test identities and individual approvals in the team’s private work records.

Use [Release evidence](release-evidence.md) to record the checks behind a change.
