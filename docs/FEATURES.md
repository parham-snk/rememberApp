# Feature Specification

This document defines the proposed product behavior. It is not a description of functionality already implemented in the repository, which is currently an Expo starter scaffold.

## Priorities

- **P0 — MVP:** required for a useful and trustworthy first release.
- **P1 — Follow-up:** valuable after core behavior and reliability are validated.
- **Later:** intentionally deferred.

## P0: MVP

| Feature | Behavior and acceptance criteria |
| --- | --- |
| Quick capture | A title-only task can be saved from Today or any list. Save is available from the keyboard. The new item appears immediately and persists after restart. |
| Task details | A task can have a title, optional notes, list, due date/time, priority, and reminder. Validation prevents blank titles and invalid date/time combinations. |
| Inbox and lists | New tasks default to Inbox. Users can create, rename, reorder, and archive lists. The Inbox cannot be accidentally removed. |
| Today | Shows overdue tasks first, then tasks due today, ordered by due time and user order. Undated tasks remain discoverable in Inbox/list views. Empty state offers capture. |
| Upcoming | Shows dated tasks grouped by local day and allows date changes. |
| Complete and undo | A one-time task can be completed and restored with an undo affordance. A recurring task completion is recorded as an occurrence and advances to the next due date in one database transaction. |
| Reminders | A user can select a reminder time relative to a due date or a specific time. Permission is requested only after the user opts into reminders. The app displays whether notifications are enabled and offers a route to system settings when permission is unavailable. |
| Snooze | A delivered notification can open the task and offer a small set of snooze choices. Snoozing reschedules the reminder and does not change the due date. |
| Recurrence | Daily, weekly, monthly, and yearly rules support an interval, time zone, optional weekdays for weekly rules, and optional end date. Monthly dates that do not exist in a month resolve to that month's last day. |
| Search | Searches task titles and notes on device; results can open the task. Search does not require network access. |
| Local persistence | Core data is stored in a local relational database. Creating, editing, completing, and deleting tasks works offline. |
| Empty, loading, and error states | Each main view has explicit empty and recoverable error states; storage or notification errors are not represented as successful saves. |
| Accessibility | Primary actions have accessible labels and roles; controls support large text, screen readers, keyboard navigation where available, and at least 44pt/48dp touch targets. |
| Privacy controls | Users can export their local data in a documented format and permanently delete it from the device after confirmation. |

## P1: After core validation

- Home-screen widgets and quick actions.
- Calendar visualization and optional calendar integration, with explicit conflict rules.
- Cross-device sync and encrypted backup after authentication, conflict handling, retention, and recovery are designed.
- Optional smart lists (for example, priority and due-date filters).
- Richer recurrence controls (selected weekdays, nth weekday, skip occurrence).
- Import from a supported task export format.
- Localization beyond the initial launch language.

## Later / intentionally excluded

- Shared lists, assignments, comments, and team administration.
- Location-based triggers.
- AI-generated tasks or automatic changes to user schedules.
- Social features, streaks, and competitive productivity scores.
- Advertising or sale of task data.

## Core task state

One-time tasks transition through `open → completed` or `open → archived`; deletion is a separate confirmed action. Recurring tasks remain an editable schedule. Completing one records a completion occurrence, calculates the next due instant, and updates the task atomically; it does not erase the completion record. A user can edit or pause a recurring series from its task detail.

## Reminder behavior

1. A reminder is an explicit user choice, not an automatic side effect of assigning a due date.
2. If notification permission is not granted, the reminder configuration is saved locally and its delivery state is shown as unavailable until permission is granted.
3. On task date/time changes, active local notification schedules are cancelled and rebuilt from the stored reminder rule.
4. On completion, archive, or deletion, outstanding notifications are cancelled.
5. On app launch/resume, the scheduler reconciles expected reminder schedules against OS pending notifications.
6. A notification deep link opens the task detail. If the task is missing or archived, show a safe fallback instead of a blank route.
7. Platform delivery can be delayed by OS policy; the UI must not promise exact delivery.

## Definition of done for an MVP feature

- Product behavior and edge cases are represented in `USER_FLOWS.md` and `DATABASE_SCHEMA.md`.
- The feature works offline where applicable and survives restart.
- Permission denial, storage errors, and invalid input have explicit feedback.
- Screen-reader labels and large-text layouts are reviewed.
- Unit/integration tests cover state transitions and scheduling calculations.
- No task content is sent to analytics or a remote service in the local-only release.
