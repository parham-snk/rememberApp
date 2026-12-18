# Product Strategy

## Product

**Working name:** Remember

**Category:** Personal reminders and task management

**Product shape:** Mobile-first, single-user, offline-capable application for iOS and Android, with a web build available as the project matures.

Remember helps people turn an intention into a clear next action and trust that the right reminder will reach them at the right time. It combines fast capture with a calm, reliable view of what needs attention today.

## Problem

People collect commitments across conversations, notes, calendars, and memory. Existing task tools can make capture feel expensive, bury the next action under configuration, or create notification noise. The result is missed commitments and a system users stop trusting.

Remember should make three moments dependable:

1. Capture an action before it is forgotten.
2. Decide when and where it belongs with minimal effort.
3. See and act on it at the right time, including when offline.

## Target users

### Primary: the overloaded individual

Has personal, household, and work tasks but does not need a team project-management system. Values quick entry, a predictable daily list, and reminders that work without a network connection.

### Secondary: the routine builder

Repeats errands, self-care, or administrative work. Needs recurring tasks that advance predictably without losing a record of completed occurrences.

### Jobs to be done

- “When I remember something, let me save it in seconds so I can return to what I was doing.”
- “When a deadline approaches, remind me reliably and let me snooze without rebuilding the task.”
- “When I plan my day, show me overdue and due items together so I can choose what to do next.”
- “When a task repeats, create the next occurrence without erasing the last completion.”

## Product principles

1. **Capture before configuration.** Title is the only required input; list, date, and reminder are optional.
2. **Trust is a feature.** A scheduled reminder has explicit permission, schedule, and delivery state; failures are surfaced rather than silently ignored.
3. **Offline is normal.** Core task viewing and editing works without a connection. Local data is the source of truth for the initial release.
4. **Calm by default.** Do not use streak pressure, noisy badges, or unnecessary notifications.
5. **Make time unambiguous.** Show local time, retain a time-zone identifier for schedules, and explain daylight-saving behavior.
6. **Accessible and forgiving.** Support screen readers, large text, adequate touch targets, undo for destructive actions, and clear empty states.

## Value proposition and positioning

**Value proposition:** A dependable personal reminder system that is quick to capture into and easy to trust every day.

Position Remember between a plain notes app and a heavyweight project manager: more structured and time-aware than notes, but intentionally simpler than team planning software. The differentiator is the combination of low-friction capture, local-first reliability, and transparent reminder behavior.

## Goals and measures

| Goal | Measure | Initial success signal |
| --- | --- | --- |
| Users reach value quickly | Activation: first task created and first Today review within 24 hours | At least 60% of new users activate |
| Capture stays easy | Median time from opening quick-add to saved task | Under 10 seconds for a title-only task |
| Reminders are trusted | Scheduled reminders that fire or are explicitly cancelled/rescheduled | At least 99% under supported OS conditions |
| Daily planning is useful | Weekly active users who complete or reschedule a task | Improve month over month without increasing notification opt-outs |
| Product remains calm | Notification opt-out rate and user-reported interruption | No sustained rise after reminder feature releases |

These are launch hypotheses, not current measurements. Instrument only privacy-respecting aggregate events; do not send task titles, notes, or reminder contents to analytics.

## Product scope

### Initial release

- Local, private personal task lists and inbox.
- Fast task capture, editing, completion, deletion, and undo.
- Due date and time, optional reminder, and recurring schedules.
- Today, Upcoming, and list views with overdue and completed states.
- Search and basic priority.
- Local notifications with permission education, rescheduling, and snooze.
- Offline persistence and a clear local-data export / delete path.

### Not in the initial release

- Team workspaces, task assignment, comments, or shared lists.
- Calendar read/write integration.
- Cross-device account sync or cloud backup.
- AI task generation or automatic prioritization.
- Location-triggered reminders.
- Billing, subscriptions, or advertising.

These exclusions keep the first product focused and avoid implying that a local-only device database is a backup or collaboration service.

## Risks and mitigations

| Risk | Mitigation |
| --- | --- |
| OS notification permissions are denied or revoked | Ask in context, show permission state, retain in-app due dates, and provide a settings route to OS settings |
| Battery or OS policies delay delivery | Explain platform limitations, test on real devices, reconcile pending notifications on app resume, and avoid promising exact delivery |
| Time-zone or DST changes shift reminders | Store UTC instants and IANA time zones; define recurrence calculations and test DST boundaries |
| Local-only data can be lost with device loss or reinstall | Clearly disclose no sync/backup in MVP; provide export and deletion guidance; plan opt-in sync only after security design |
| Feature scope grows into a project-management suite | Gate roadmap items against the primary jobs and usability metrics |
| Users mistake recurring task state for a one-time completed task | Keep completion history and show the next scheduled occurrence explicitly |

## Product decisions to validate

- Whether the default landing view should be Today or Inbox.
- Whether a reminder without a due date should be allowed (recommended: yes, as a one-time reminder time).
- How much recurrence flexibility is necessary at launch (recommended: daily, weekly, monthly, and yearly with a small set of interval controls).
- Whether first-run should request notification permission immediately (recommended: no; request after the user creates a reminder).

## Launch readiness

Do not launch until task data survives app restarts and offline use, reminder permission states are understandable, recurring completion is lossless, accessibility checks pass for primary journeys, and the product clearly communicates local-only storage.
