# Proposed Application Architecture

## Status and architectural decision

The current repository is an Expo / React Native starter with Expo Router, Zustand, and NativeWind. The product architecture below is a target design, not existing code. The MVP should be a **single-user, local-first application**: SQLite is the durable source of truth; the OS notification service delivers reminders; no account or backend is required to provide the core value.

This keeps capture, search, completion, and scheduling usable offline. A repository boundary leaves room for future synchronization, but remote sync is explicitly out of scope until backup, authentication, conflict resolution, and privacy guarantees are designed.

## Component architecture

```mermaid
flowchart TB
  UI[Expo Router screens and accessible UI components]
  State[Zustand UI state: filters, drafts, transient feedback]
  UseCases[Task use cases and validation]
  Domain[Domain rules: recurrence, due dates, task state]
  Repos[Typed repository interfaces]
  SQLite[(SQLite local database)]
  Scheduler[Reminder scheduler service]
  ExpoNotif[Expo Notifications / OS]
  Device[Device time zone and app lifecycle]

  UI --> State
  UI --> UseCases
  UseCases --> Domain
  UseCases --> Repos
  Repos --> SQLite
  UseCases --> Scheduler
  Scheduler --> ExpoNotif
  Scheduler --> Device
  SQLite -. observed task changes .-> UI
```

## Layer responsibilities

| Layer | Responsibility | Guardrail |
| --- | --- | --- |
| Presentation | Expo Router screens, forms, task rows, accessible feedback | No SQL and no platform notification calls in screens |
| UI state | Transient UI state and drafts using the existing Zustand pattern | Durable task records are never stored only in Zustand |
| Application | Use cases such as create, reschedule, complete, snooze, export | Validate inputs and coordinate transactional operations |
| Domain | Task state transitions, recurrence calculation, reminder instant calculation | Pure functions where practical; explicit time-zone inputs |
| Data | Typed repositories and SQLite schema/migrations | Database errors propagate to the application layer |
| Platform | Notification permission/scheduling, deep links, app lifecycle, time zone | Platform API failures produce explicit state and telemetry without task content |

## Proposed data and reminder flows

```mermaid
sequenceDiagram
  actor Person
  participant Screen as Task screen
  participant UseCase as Task use case
  participant Repo as SQLite repository
  participant Scheduler as Reminder scheduler
  participant OS as Notification service
  Person->>Screen: Save task with due time and reminder
  Screen->>UseCase: CreateTask(input)
  UseCase->>UseCase: Validate and calculate schedule
  UseCase->>Repo: Insert task and reminder in transaction
  Repo-->>UseCase: Persisted task
  UseCase->>Scheduler: Reconcile reminder
  Scheduler->>OS: Request permission / schedule
  OS-->>Scheduler: Permission and schedule result
  Scheduler->>Repo: Persist delivery state and identifier
  UseCase-->>Screen: Saved task + reminder state
  Screen-->>Person: Show task and scheduled/unavailable status
```

## Data ownership and consistency

- SQLite is the authority for task content, lists, recurrence rules, and reminder intent.
- Zustand contains only short-lived screen state and optimistic presentation state; successful durable changes are confirmed by the repository.
- A reminder rule and an OS pending-notification identifier are different concepts. The rule survives permission denial; the OS identifier is reconciled and may be absent.
- Completion of a recurring task records the occurrence and computes the next due time in a database transaction. OS scheduling is reconciled after persistence. A scheduler error must not roll back a valid completion or masquerade as success.
- Database schema changes use ordered migrations. Back up or export before any destructive migration.
- Use an injectable clock and time-zone-aware date calculations for deterministic recurrence tests.

## Technology direction

| Concern | Proposal | Repository today |
| --- | --- | --- |
| Runtime and UI | Expo + React Native + TypeScript | Present |
| Navigation | Expo Router | Present; current routes are starter placeholders |
| Durable storage | SQLite through Expo SQLite, with migrations and typed repository layer | Not present |
| Notifications | Expo Notifications adapter plus reconciliation service | Not present |
| UI state | Zustand for transient state | Present, currently demo-only |
| Styling | NativeWind / project styling conventions | Present |
| Authentication / API | None in MVP | Not present |
| Testing | Pure domain tests, repository integration tests, device notification checks | Not specified in package scripts |

Dependency versions and platform support must be checked against the installed Expo SDK at implementation time. This document intentionally does not add packages or change manifests.

## Reliability, privacy, and observability

- Show permission state and unscheduled reminders in the product; reconcile after app resume and task changes.
- Keep task titles and notes on device. Aggregate analytics, if introduced, must exclude task content and be opt-in/clearly disclosed as required by policy.
- Request only notification permissions needed for user-selected reminders.
- Handle database and notification failures with actionable messages and retry paths.
- Log technical error categories without storing task content, notification body, or user-entered notes.
- Export and delete local data through explicit user actions.

## Future synchronization boundary

If sync becomes a validated need, add a sync adapter behind repositories, stable identifiers, updated-at/version metadata, deletion tombstones, encryption, authentication, conflict policy, and retryable outbox. Do not equate SQLite backup with secure cross-device sync. Decide conflict behavior before shipping multi-device writes.
