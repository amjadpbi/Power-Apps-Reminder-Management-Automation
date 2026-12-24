# Power Apps Reminder Management & Automation

A reminder management solution built with Microsoft Power Apps, SharePoint, Power Automate, and Outlook.

The app helps users create and manage reminders, while an automated workflow sends scheduled email notifications, increases notification frequency as due dates approach, and escalates reminders that remain open.

> **Project status:** Completed, tested, and submitted.

## Business problem

Managing important follow-ups through manual emails and personal reminders makes it difficult to maintain consistent visibility. People can miss due dates, follow-ups depend on individuals remembering to send messages, and managers may not know when an item remains unresolved.

The solution centralizes reminder records and automates the notification process based on each reminder's dates, importance, and configured email plan.

## Solution overview

- **Power Apps** provides the interface for creating, reviewing, updating, and reporting reminders.
- **SharePoint** stores reminder records and supporting reference/history data.
- **Power Automate** runs scheduled checks, sends notifications, prevents duplicate sends, and applies escalation rules.
- **Outlook** delivers reminder emails to relevant people and copied recipients.

## Main features

### Reminder management
- Create reminders with PSL, reminder type, importance, start date, and due date.
- Assign a relevant person and email recipient.
- Add CC recipients and an optional manager email.
- Add supporting attachments.
- Review existing reminders.
- Edit, close, and reopen reminders.
- Maintain a change history for each reminder.

### Automated notifications
- Send email notifications according to a configured schedule.
- Increase notification frequency as the due date approaches.
- Use different default email plans for High, Medium, and Low importance.
- Configure custom email-plan stages and daily email counts.
- Support daily and monthly notification frequencies.
- Prevent duplicate notification sends.
- Escalate to the manager when a reminder remains open in the final days or becomes overdue.

### Recurring reminders and email actions
- Create the next reminder when a monthly or yearly recurring reminder is closed.
- Allow recipients to mark a reminder as done, snooze it for one day, or open it in the app from the email.
- Confirm close actions and provide an undo option where supported by the email interaction.

### Reporting
- Show total, open, closed, overdue, and high-importance open reminders.
- Filter reminders by PSL, type, importance, and status.
- Display operational details such as days left and emails sent today.

## Application screens

| Screen | Purpose |
|---|---|
| Home | Entry point for Create Reminder, Review Reminder, Change Reminder, and Reminders Report |
| Create Reminder | Capture reminder details, recipients, dates, recurrence, attachments, and notification plan |
| Review Reminder | View existing reminder records |
| Change Reminder | Edit, close, or reopen reminders and inspect their history |
| Reminders Report | Review summary metrics and filter the reminder register |

## Notification logic

The notification plan is configurable. The application provides default plans based on importance, and users can adjust the stages and daily email counts.

| Importance | Default emails per day at plan stages |
|---|---|
| High | 1, 2, 3, 6 |
| Medium | 1, 1, 2, 4 |
| Low | 1, 1, 2, 3 |

The plan stages are associated with the start of the reminder, 14 days remaining, 7 days remaining, and 3 days remaining. A daily cap is applied to avoid excessive email volume.

For monthly frequency, the workflow sends one email each month on the corresponding day until the due date.

Manager escalation is conditional: the manager is notified when the reminder is still open in the final three days or is overdue. CC recipients are copied on reminder emails.

## High-level architecture

```text
                 ┌────────────────────────┐
                 │      Power Apps        │
                 │ Reminder management   │
                 │ Review / Reports      │
                 └───────────┬────────────┘
                             │
                             ▼
                 ┌────────────────────────┐
                 │       SharePoint       │
                 │ Reminder records       │
                 │ Reference data         │
                 │ Change history         │
                 └───────────┬────────────┘
                             │
                  Scheduled data checks
                             │
                             ▼
                 ┌────────────────────────┐
                 │     Power Automate     │
                 │ Schedule evaluation    │
                 │ Duplicate prevention   │
                 │ Escalation logic       │
                 └───────────┬────────────┘
                             │
                             ▼
                 ┌────────────────────────┐
                 │        Outlook         │
                 │ Reminder notifications │
                 │ Manager escalation     │
                 └────────────────────────┘
```

## Technology stack

| Technology | Role |
|---|---|
| Microsoft Power Apps | User interface and reminder management |
| SharePoint | Data storage |
| Microsoft Power Automate | Scheduled workflow and notification automation |
| Microsoft Outlook | Email notifications and escalation |

## Project delivery

The solution was completed, tested, and submitted. The project documentation describes the delivered functionality. The screenshots folder is provided for adding the available application screenshots and visual evidence.

## Screenshots

The repository currently includes four application screenshots covering reminder setup, notification configuration, reminder management, and change history.

### Create Reminder

The form captures the PSL, reminder type, importance, start and due dates, notification frequency, relevant person, CC recipient, optional manager escalation, recurrence, and attachments. The email-plan summary is visible before saving.

![Create Reminder screen](assets/screenshots/1796039636294_image.png)

### Customize Email Plan

Users can set the number of emails sent per day at different stages. This example starts with one email per day and increases the frequency as the due date approaches. Users can add stages or reset the plan.

![Customize email plan screen](assets/screenshots/1795885301870_image.png)

### Change Reminder

The reminder register provides search and filters, and shows each reminder's importance, due date, days left, relevant person, and status. Users can edit, close, or open the reminder's history.

![Change Reminder screen](assets/screenshots/1796183203363_image.png)

### Reminder History

The history view records actions and field-level changes, including the old and new values, the person who made the change, and the date and time.

![Reminder history screen](assets/screenshots/1796183226753_image.png)

Screenshots use masked or sample values. Review any future screenshots for client names, personal email addresses, and other confidential information before publishing.

## Repository structure

```text
Power-Apps-Reminder-Management-Automation/
├── README.md
├── docs/
│   ├── architecture-and-workflow.md
│   └── screenshot-guide.md
└── assets/
    └── screenshots/
        └── README.md
```

## Notes

This repository documents the solution and its workflow. It does not contain the original Power Apps application package, Power Automate flow export, or client data unless those assets are separately added and cleared for public sharing.
