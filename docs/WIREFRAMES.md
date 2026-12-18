# Wireframes

These are product-level, low-fidelity mobile wireframes. They establish hierarchy and interaction intent, not final visual styling or pixel-perfect layouts.

## Visual assets

- [Today dashboard and quick-add sheet](wireframes/today-and-quick-add.svg)
- [Task detail and recurrence state](wireframes/task-detail.svg)

The SVGs are self-contained and can be opened in a browser or design tool. They are illustrative; confirm platform-specific safe areas and native picker behavior during implementation.

## Today dashboard

**Purpose:** expose what needs attention now and keep capture one action away.

- Header includes the current date and a search affordance.
- Overdue items are distinct from due-today items without relying on color alone.
- Each task row has a large completion target, title, and optional due time / list metadata.
- A persistent add action opens quick capture.
- Empty state offers a direct way to create a task.
- Tab bar supports Today, Upcoming, Lists, and Settings.

## Quick add

- Title is the first and only required field.
- Optional controls set list, date/time, and reminder.
- Keyboard submit saves; dismissing the sheet is non-destructive.
- A reminder choice is accompanied by permission context when system permission is unavailable.
- After save, the sheet closes and the originating screen shows the new task.

## Task detail

- Title and notes are editable.
- Due date/time, list, priority, recurrence, and reminder are grouped by intent.
- Recurring work is labeled as a series and shows the next occurrence plus recent completion history.
- Completing a recurring task confirms/communicates that the next occurrence is scheduled.
- Delete and archive are separate actions with safe recovery expectations.

## Interaction and accessibility constraints

- Keep the primary action visible without scrolling on common phone sizes.
- Never communicate overdue state using color only; include text or an icon with an accessible label.
- Use native date/time pickers where practical, with a clearly stated time zone.
- Maintain logical focus order and return focus to the invoking control after dismissal.
- Support dynamic type / large text by allowing content to scroll rather than clipping.
