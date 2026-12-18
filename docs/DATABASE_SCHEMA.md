# Proposed Database Schema

## Storage assumptions

- SQLite is the local source of truth for the MVP.
- Store IDs as stable UUID strings; use UTC ISO-8601 timestamps for instants.
- Store an IANA time-zone name alongside schedules whose meaning depends on local wall-clock time.
- Enable foreign keys and use explicit migrations.
- The schema is a proposal, not a migration applied to the current starter repository.

## Relationship diagram

```mermaid
erDiagram
  LISTS ||--o{ TASKS : contains
  TASKS ||--o| RECURRENCE_RULES : repeats_by
  TASKS ||--o{ REMINDERS : has
  TASKS ||--o{ TASK_COMPLETIONS : records
  TASKS ||--o{ TASK_TAGS : labeled
  TAGS ||--o{ TASK_TAGS : applied_to
  LISTS ||--o| SETTINGS : default_for

  LISTS {
    text id PK
    text name
    text color
    integer position
    text created_at
    text updated_at
    text archived_at
  }
  TASKS {
    text id PK
    text list_id FK
    text title
    text notes
    text priority
    text status
    text due_at
    text timezone
    text created_at
    text updated_at
    text completed_at
    integer position
  }
  RECURRENCE_RULES {
    text id PK
    text task_id FK
    text frequency
    integer interval
    integer weekdays_mask
    integer day_of_month
    text starts_at
    text ends_at
    text timezone
  }
  REMINDERS {
    text id PK
    text task_id FK
    integer minutes_before_due
    text specific_at
    integer enabled
    text delivery_state
    text scheduled_for
    text notification_id
  }
  TASK_COMPLETIONS {
    text id PK
    text task_id FK
    text occurrence_due_at
    text completed_at
  }
  TAGS {
    text id PK
    text name
    text created_at
  }
  TASK_TAGS {
    text task_id PK, FK
    text tag_id PK, FK
  }
  SETTINGS {
    text id PK
    text default_list_id FK
    text preferred_timezone
    text created_at
    text updated_at
  }
```

`SETTINGS` is a singleton row for this local-only MVP. It references the default Inbox list; the diagram shows the optional singleton settings row pointing to its required default list.

## Table contracts

### `lists`

- `id TEXT PRIMARY KEY`
- `name TEXT NOT NULL`
- `color TEXT NULL` (validated palette token or hex value)
- `position INTEGER NOT NULL DEFAULT 0`
- `created_at`, `updated_at TEXT NOT NULL`
- `archived_at TEXT NULL`
- Keep one non-archived Inbox list. Do not archive/delete the default list without first selecting a replacement.

### `tasks`

- `id TEXT PRIMARY KEY`
- `list_id TEXT NOT NULL REFERENCES lists(id) ON DELETE RESTRICT`
- `title TEXT NOT NULL CHECK(length(trim(title)) > 0)`
- `notes TEXT NULL`
- `priority TEXT NOT NULL DEFAULT 'normal' CHECK(priority IN ('low','normal','high'))`
- `status TEXT NOT NULL DEFAULT 'open' CHECK(status IN ('open','completed','archived'))`
- `due_at TEXT NULL` (UTC instant); `timezone TEXT NULL` (IANA zone for user-intended local time)
- `created_at`, `updated_at TEXT NOT NULL`
- `completed_at TEXT NULL`; `position INTEGER NOT NULL DEFAULT 0`
- One-time completion sets `status='completed'` and `completed_at`. Recurring completion inserts history and advances the same open task's `due_at`.

### `recurrence_rules`

- `id TEXT PRIMARY KEY`
- `task_id TEXT NOT NULL UNIQUE REFERENCES tasks(id) ON DELETE CASCADE`
- `frequency TEXT NOT NULL CHECK(frequency IN ('daily','weekly','monthly','yearly'))`
- `interval INTEGER NOT NULL DEFAULT 1 CHECK(interval > 0)`
- `weekdays_mask INTEGER NULL CHECK(weekdays_mask BETWEEN 1 AND 127)` (bit mask for weekly selection)
- `day_of_month INTEGER NULL CHECK(day_of_month BETWEEN 1 AND 31)`
- `starts_at TEXT NOT NULL`; `ends_at TEXT NULL`
- `timezone TEXT NOT NULL` (IANA zone)
- Rules are evaluated in the schedule's time zone. Missing monthly dates resolve to the month's final day. Rule validation rejects incompatible frequency-specific fields.

### `reminders`

- `id TEXT PRIMARY KEY`
- `task_id TEXT NOT NULL REFERENCES tasks(id) ON DELETE CASCADE`
- `minutes_before_due INTEGER NULL CHECK(minutes_before_due >= 0)`
- `specific_at TEXT NULL` (UTC instant for reminders not anchored to a due date)
- Exactly one of `minutes_before_due` or `specific_at` is set.
- `enabled INTEGER NOT NULL DEFAULT 1 CHECK(enabled IN (0,1))`
- `delivery_state TEXT NOT NULL CHECK(delivery_state IN ('pending','scheduled','permission_denied','failed','cancelled'))`
- `scheduled_for TEXT NULL`, `notification_id TEXT NULL`
- The persisted rule is authoritative; `notification_id` is an OS schedule handle and is disposable/reconciled.

### `task_completions`

- `id TEXT PRIMARY KEY`
- `task_id TEXT NOT NULL REFERENCES tasks(id) ON DELETE CASCADE`
- `occurrence_due_at TEXT NULL` (due instant for the completed occurrence)
- `completed_at TEXT NOT NULL`
- Each completion event is append-only in normal task operation. A uniqueness/idempotency policy should prevent duplicate records for the same task occurrence.

### `tags` and `task_tags`

- `tags`: `id TEXT PRIMARY KEY`, `name TEXT NOT NULL COLLATE NOCASE UNIQUE`, `created_at TEXT NOT NULL`.
- `task_tags`: `task_id TEXT NOT NULL REFERENCES tasks(id) ON DELETE CASCADE`, `tag_id TEXT NOT NULL REFERENCES tags(id) ON DELETE CASCADE`, composite primary key `(task_id, tag_id)`.
- Tags are optional in MVP; the join model is included for a small, normalized follow-up feature.

### `settings`

- `id TEXT PRIMARY KEY CHECK(id='local')`
- `default_list_id TEXT NOT NULL REFERENCES lists(id) ON DELETE RESTRICT`
- `preferred_timezone TEXT NOT NULL`
- `created_at`, `updated_at TEXT NOT NULL`
- Notification permission itself is queried from the OS; do not treat a cached permission bit as authoritative.

## Indexes and query shapes

```sql
CREATE INDEX idx_tasks_list_status_position ON tasks(list_id, status, position);
CREATE INDEX idx_tasks_due_status ON tasks(due_at, status);
CREATE INDEX idx_reminders_task_enabled ON reminders(task_id, enabled);
CREATE INDEX idx_reminders_delivery_due ON reminders(delivery_state, scheduled_for);
CREATE INDEX idx_completions_task_completed ON task_completions(task_id, completed_at DESC);
CREATE INDEX idx_task_tags_tag ON task_tags(tag_id, task_id);
```

Search should use a local full-text index only if platform SQLite support and migration behavior are verified. Otherwise begin with a parameterized, case-insensitive local query and measure before adding FTS.

## Transaction and deletion rules

- Create task plus recurrence/reminder records in a transaction.
- Complete a recurring occurrence by inserting `task_completions`, calculating the next occurrence, updating `tasks.due_at`, and changing reminder delivery state in a transaction.
- OS notification scheduling is outside the database transaction. Persist intent first, reconcile with the OS, then persist the resulting delivery state. Errors remain visible and retryable.
- Deleting a list is restricted while tasks point to it; move tasks to Inbox or confirm their deletion first.
- Deleting a task cascades its recurrence, reminders, completion history, and tag associations after notification cancellation is attempted.
- Export must serialize the relational data consistently; deletion must remove all local rows and pending notification schedules.

## Migration and future sync notes

- Every schema change receives an ordered migration and migration test.
- Preserve unknown/newer schema safety rather than opening a database destructively.
- If sync is added, introduce server IDs/version fields, deletion tombstones, and an outbox with explicit conflict semantics; those are not necessary for the local-only first release.
