# Architecture and Workflow

## Components

### Power Apps
Provides the user-facing screens for creating, reviewing, changing, and reporting reminders. Users can configure reminder details, recipients, recurrence, attachments, and email plans.

### SharePoint
Stores reminder records and supporting reference and history data. The main `Reminders` list includes reminder details, recipients, dates, importance, frequency, recurrence, status, notification-plan configuration, and notification tracking fields.

### Power Automate
Runs on a scheduled basis to evaluate reminders and determine whether an email should be sent. The workflow evaluates the configured plan, tracks sent notifications, avoids duplicate sends, and applies manager escalation rules.

### Outlook
Delivers reminder notifications to the relevant person, copies CC recipients, and sends conditional escalation messages to managers.

## Workflow

1. A user creates a reminder in Power Apps.
2. The reminder details are stored in SharePoint.
3. Power Automate runs on its schedule and checks reminders that are eligible for notification.
4. The workflow evaluates the reminder's frequency, dates, importance, and configured email plan.
5. If an email is due and the duplicate guard allows it, Outlook sends the notification.
6. Notification tracking fields are updated.
7. If the reminder remains open in the final three days or becomes overdue, the manager escalation condition is evaluated.
8. When a reminder is closed, its regular notifications stop.
9. If recurrence is configured, closing the reminder creates the next monthly or yearly occurrence with shifted dates.

## Data model notes

The documented SharePoint structure includes:

- `Reminders`: primary reminder records, including `PSLName`, `ReminderType`, `StartDate`, `DueDate`, `Importance`, `Frequency`, recipient fields, `Repeat`, `Status`, `PlanJson`, `EmailsSentToday`, and `LastEmailSent`.
- Small supporting lists for PSLs and reminder types.
- A history list for recording reminder changes.

SharePoint's built-in attachment support is used for reminder attachments.

## Notification plan

Default daily email counts by importance:

| Importance | Stage 1 | Stage 2 | Stage 3 | Stage 4 |
|---|---:|---:|---:|---:|
| High | 1 | 2 | 3 | 6 |
| Medium | 1 | 1 | 2 | 4 |
| Low | 1 | 1 | 2 | 3 |

The four stages correspond to the start of the reminder, 14 days remaining, 7 days remaining, and 3 days remaining. The plan can be customized. A daily cap is used to limit email volume.

For monthly frequency, one email is sent monthly on the corresponding day until the due date.

## Escalation and recipient rules

- The relevant person receives the reminder email.
- CC recipients are copied on reminder emails.
- The manager is notified only when the reminder remains open in the final three days or is overdue.
- Closing a reminder stops further reminder emails.
- The creator/admin can close a reminder through the app.
