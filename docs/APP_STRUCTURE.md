# Application Structure

## Current repository baseline

The repository is an Expo SDK 56 / React Native starter using Expo Router, TypeScript, NativeWind, and Zustand. It currently has two placeholder tabs, a generic modal, and a Zustand bear-counter example. There is no task domain, database, authentication, or notification implementation. This blueprint proposes the following product structure without changing application code.

## Application sitemap

```mermaid
flowchart TD
  App[Remember]
  App --> Onboarding[Welcome / first-run]
  Onboarding --> Today
  App --> Main[Main tab shell]
  Main --> Today[Today]
  Main --> Upcoming[Upcoming]
  Main --> Lists[Lists]
  Main --> Settings[Settings]
  Lists --> Inbox[Inbox]
  Lists --> ListDetail[List detail]
  Today --> QuickAdd[Quick add sheet]
  Upcoming --> QuickAdd
  ListDetail --> QuickAdd
  Today --> Search[Search]
  Upcoming --> Search
  ListDetail --> Search
  Today --> TaskDetail[Task detail]
  Upcoming --> TaskDetail
  ListDetail --> TaskDetail
  QuickAdd --> TaskDetail
  TaskDetail --> EditTask[Edit task]
  Settings --> NotificationSettings[Notification preferences]
  Settings --> DataControls[Export / delete local data]
  Settings --> About[About / privacy]
```

## Proposed Expo Router routes

| Route / file | Screen | Presentation |
| --- | --- | --- |
| `app/_layout.tsx` | Root providers and navigation stack | Root |
| `app/(onboarding)/index.tsx` | Welcome and local-storage disclosure | Full screen; only first run |
| `app/(tabs)/_layout.tsx` | Main tab bar | Tabs |
| `app/(tabs)/today.tsx` | Overdue and due-today tasks | Tab |
| `app/(tabs)/upcoming.tsx` | Dated task agenda | Tab |
| `app/(tabs)/lists.tsx` | Inbox and user lists | Tab |
| `app/(tabs)/settings.tsx` | Preferences and data controls | Tab or pushed screen |
| `app/lists/[listId].tsx` | Tasks in a list | Pushed screen |
| `app/tasks/new.tsx` | Quick-add / task creation | Bottom sheet or modal |
| `app/tasks/[taskId].tsx` | Task detail and edit entry point | Pushed screen |
| `app/search.tsx` | Local task search | Pushed screen |
| `app/settings/notifications.tsx` | Permission and reminder status | Pushed screen |
| `app/settings/data.tsx` | Export and delete local data | Pushed screen |

Routes are illustrative. Expo Router file names and typed links should be confirmed during implementation; current starter routes should be migrated intentionally rather than silently treated as product screens.

## Screen responsibilities

- **Today:** decide what to do now; show overdue and due-today work with quick completion and capture.
- **Upcoming:** plan future work by date; move or inspect due items.
- **Lists:** organize work without making list setup a prerequisite for capture.
- **Task detail:** edit task content, schedule, recurrence, reminder, and history.
- **Settings:** manage notification state, local data export/deletion, and product disclosures.

## Navigation and interaction conventions

- The primary tab bar remains visible in Today, Upcoming, Lists, and Settings.
- Task detail is opened from any task row and supports a consistent back action.
- Quick add is reachable from all task-list screens and returns to the originating context after save or cancel.
- Deep links from a notification open the matching task; stale or invalid links return to Today with a clear message.
- Destructive actions use confirmation or undo; no task is silently discarded.

## Reusable UI component areas

- `components/tasks`: task row, priority marker, due-time label, completion control.
- `components/lists`: list selector, list row, list color indicator.
- `components/reminders`: reminder picker, permission state, snooze actions.
- `components/forms`: title input, date/time picker adapter, validation messages.
- `components/navigation`: tab shell, screen header, modal/sheet primitives.
- `components/feedback`: empty state, inline error, undo toast, loading state.

Components should be organized around reusable product concepts, not mirror every route one-to-one.
