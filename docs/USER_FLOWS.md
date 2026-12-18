# User Flows

Flows describe intended behavior for the local-first MVP. Error and permission branches are first-class outcomes, not exceptions to ignore.

## First run and first task

```mermaid
flowchart TD
  Start([Open app]) --> HasData{Local profile exists?}
  HasData -- No --> Welcome[Explain local storage and product value]
  Welcome --> Continue[Continue without account]
  Continue --> Init[Create local database and default Inbox]
  HasData -- Yes --> Today[Open Today]
  Init --> Today
  Today --> Empty{Any open tasks?}
  Empty -- No --> Prompt[Show calm empty state and Add task]
  Empty -- Yes --> Review[Review overdue and due-today tasks]
  Prompt --> Add[Open quick add]
  Review --> Add
  Add --> Title[Enter required title]
  Title --> Optional[Optionally choose list, date, and reminder]
  Optional --> Valid{Title valid?}
  Valid -- No --> InlineError[Show inline validation; preserve entered values]
  InlineError --> Title
  Valid -- Yes --> Save[Save transaction to local database]
  Save --> Saved{Save succeeded?}
  Saved -- No --> SaveError[Show error and keep draft for retry]
  SaveError --> Save
  Saved -- Yes --> Return[Return to originating view and show task]
```

## Create a reminder and handle permission

```mermaid
flowchart TD
  Start([User edits or creates task]) --> Choose[Choose reminder time]
  Choose --> Due{Due date/time available?}
  Due -- Yes --> Compute[Calculate fire instant from reminder rule]
  Due -- No --> Specific[Ask for a specific reminder time]
  Specific --> Compute
  Compute --> Permission{OS notification permission granted?}
  Permission -- Yes --> Schedule[Schedule local notification]
  Schedule --> Result{OS accepted schedule?}
  Result -- Yes --> Persist[Persist reminder and schedule identifier]
  Result -- No --> ScheduleError[Show scheduling issue; retain reminder rule as unscheduled]
  Permission -- No --> Explain[Explain why permission is needed]
  Explain --> Choice{User grants permission?}
  Choice -- Yes --> Request[Request OS permission]
  Request --> Recheck{Permission granted?}
  Recheck -- Yes --> Schedule
  Recheck -- No --> Unavailable[Save rule as unavailable and offer system settings]
  Choice -- No --> Unavailable
  Persist --> Done([Show scheduled state])
  ScheduleError --> Done
  Unavailable --> Done
```

## Complete or snooze a task

```mermaid
flowchart TD
  Notification([Reminder delivered]) --> Open[Open notification]
  Open --> Resolve{Task still exists and is active?}
  Resolve -- No --> Fallback[Open Today and explain task is no longer available]
  Resolve -- Yes --> Detail[Open task detail]
  Detail --> Action{Choose action}
  Action -- Snooze --> Pick[Snooze duration]
  Pick --> Reschedule[Cancel old schedule and schedule snoozed reminder]
  Reschedule --> Ack[Confirm snooze or surface scheduling failure]
  Action -- Complete --> IsRecurring{Recurring task?}
  IsRecurring -- No --> CompleteOne[Mark task completed and record timestamp]
  IsRecurring -- Yes --> Record[Record completed occurrence]
  Record --> Next[Calculate next occurrence in task time zone]
  Next --> Update[Update next due time and reschedule reminder atomically]
  CompleteOne --> Undo[Offer brief undo]
  Update --> Undo
  Undo --> End([Return to prior context])
  Ack --> End
  Fallback --> End
```

## Edit, reschedule, and delete behavior

- **Edit schedule:** save the new due/repeat/reminder rule first; reconcile OS schedules; if scheduling fails, retain the task and show an explicit unscheduled state.
- **Complete one-time task:** persist completion and cancel pending notification; offer undo. Undo restores open state and reconciles the reminder.
- **Complete recurring occurrence:** insert completion history, advance the next due instant, and reconcile its reminder in a single transaction boundary. If schedule reconciliation fails after the database transaction, the task remains valid and the reminder is visibly unscheduled.
- **Delete:** ask for confirmation, cancel notifications, delete task and dependent records transactionally, and provide undo only if the product can restore all dependent data safely.
- **Permission revoked in system settings:** on app resume, detect unavailable permission, mark affected reminders unscheduled, and show a non-blocking status message.

## Key edge cases to test

- Device is offline during create, edit, complete, and search.
- App is killed or restarted while a reminder is pending.
- Reminder permission is denied, later granted, or revoked.
- Task is moved to another time zone or the device crosses daylight-saving time.
- A monthly recurrence falls on a day absent from the next month.
- A notification opens after its task has been deleted or archived.
- Database save fails; form values remain available for retry and the UI does not claim success.
- Duplicate notification callbacks do not create duplicate completion records.
