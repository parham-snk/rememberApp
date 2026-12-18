# Development Roadmap

The roadmap is organized around validated product outcomes rather than fixed dates. Each phase has a gate; later work should not start by default if the preceding trust and usability criteria are unmet.

## Phase 0 — Product and technical foundation

**Outcome:** agree on MVP behavior and make the starter project safe to extend.

- Validate the primary user jobs and first-run disclosure.
- Confirm supported Expo SDK / iOS / Android versions and dependency compatibility.
- Decide local database migration approach, notification permission UX, and supported recurrence subset.
- Replace starter demo naming and establish route, domain, data, and test conventions.
- Create an accessibility baseline, error-state patterns, and local-data privacy statement.

**Exit gate:** product scope and schema reviewed; no implied cloud backup or sync; test/device matrix defined.

## Phase 1 — Local task foundation

**Outcome:** a user can reliably capture, find, edit, and complete personal tasks offline.

- Add SQLite database initialization and versioned migrations.
- Implement list and task repositories with typed boundaries.
- Implement task domain rules and create/edit/complete/archive/delete use cases.
- Build Today, Upcoming, Inbox/list, quick-add, task detail, and search screens.
- Add empty, validation, loading, database failure, and undo states.
- Test persistence across restart and airplane-mode operation.

**Exit gate:** CRUD and one-time completion survive restart; failures never appear as successful saves; primary accessibility review passes.

## Phase 2 — Reminders and recurrence

**Outcome:** selected reminders and recurring tasks behave predictably across app lifecycle events.

- Add recurrence calculation with explicit time-zone semantics.
- Add reminder rules, permission education, scheduler adapter, and OS schedule reconciliation.
- Add notification deep links, snooze, permission-revoked handling, and scheduling error states.
- Add recurring completion history and atomic next-occurrence advancement.
- Test permission denial/grant/revocation, app restart, DST transitions, month-end, duplicate callbacks, and stale notification links on physical devices.

**Exit gate:** supported reminder scenarios pass on target devices; no task occurrence or completion history is lost; documented platform delivery limitations are visible.

## Phase 3 — Private beta and quality hardening

**Outcome:** validate whether Remember is dependable and calm for real personal workloads.

- Run moderated usability sessions for first task, daily review, and reminder setup.
- Measure activation, capture time, notification opt-out, reminder reliability, and crash/error rates using privacy-safe aggregate events.
- Add export and permanent local-data deletion flows.
- Improve performance, localization readiness, large-text layouts, VoiceOver/TalkBack, and keyboard navigation.
- Fix observed reliability/usability gaps before adding scope.

**Exit gate:** activation and reliability targets from `PRODUCT_STRATEGY.md` are measured and acceptable; privacy and platform disclosures are complete.

## Phase 4 — Focused follow-up

**Outcome:** expand only in response to validated user needs.

Candidate order:

1. Widgets and quick actions if repeated capture latency is a demonstrated issue.
2. Smart lists and richer recurrence if users need more planning control.
3. Import and localization based on audience demand.
4. Cross-device sync only after explicit demand, threat model, backup/recovery UX, authentication choice, encryption, conflict semantics, and operational ownership are approved.

**Exit gate:** each candidate has a problem statement, measurable success criterion, privacy review, and support/maintenance plan.

## Workstream dependencies

```mermaid
flowchart LR
  Product[Product decisions] --> Data[Schema and domain rules]
  Product --> UX[Navigation and wireframes]
  Data --> Persistence[SQLite and repositories]
  UX --> Screens[Accessible screens]
  Persistence --> Screens
  Persistence --> Reminders[Reminder scheduler]
  Domain[Recurrence and time-zone rules] --> Reminders
  Screens --> Beta[Private beta]
  Reminders --> Beta
  Beta --> FollowUp[Evidence-led follow-up]
```

## Release checklist

- [ ] First-run and local-only data disclosure reviewed.
- [ ] Core CRUD and search work offline and persist after process restart.
- [ ] Recurrence edge cases and time-zone changes have automated tests.
- [ ] Notification permission denied/revoked and scheduling failure paths are understandable.
- [ ] Deletion cancels pending reminders and removes dependent local records.
- [ ] Screen reader, large text, touch target, and keyboard checks cover primary flows.
- [ ] Crash/error handling does not leak task content.
- [ ] Export and data deletion are verified, or their omission is clearly documented for the release.
- [ ] Device testing covers supported iOS and Android versions.
