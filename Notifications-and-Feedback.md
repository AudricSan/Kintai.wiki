# Notifications and Feedback

🌐 **English** · [Français](fr/Notifications-and-Feedback) · [日本語](ja/Notifications-and-Feedback)

## Notifications

`Notification` model + `NotificationService`. Triggered by: shift assignment, time-off decisions (added-to-schedule / approved / refused), shift swap events (applied / accepted / refused / cancelled), and new messages.

`NotificationMiddleware` runs on every authenticated request and shares three view variables: the unread badge count, a short list of "recent" notifications (for toast pop-ups, since the last check), and the latest 10 for the bell dropdown.

Viewing/clearing: `/notifications` (full list), `/notifications/{id}/read`, `/notifications/read-all`, and a `/notifications/poll` endpoint hit every 15 seconds by the frontend for real-time toasts.

### Preferences and quiet hours

Each user chooses, in **Profile › Notifications**, which push notifications and e-mails they get for each notification type (one row per active type, grouped by category; only the differences from the type's defaults are stored in `notification_preferences`). The in-app bell is never switched off, so it keeps the full history. Optionally the user sets **quiet hours** (e.g. 22:00 → 07:00, instance time zone, may cross midnight): during that range push notifications still arrive but without sound or vibration (depending on the browser or device), and e-mails are sent as usual. Nothing is held back, so nothing needs to be replayed. The same settings are available through `GET|PUT /api/v1/users/{user_id}/notification-preferences` ([API Reference](API-Reference)).

## Feedback

`Feedback` model (table `employee_feedbacks`) — an employee-facing feedback widget (a footer modal). Categories: `shift`, `schedule`, `app`, `other`. Employees submit a 1–5 star rating, free-text message, optional anonymity, and can optionally tie feedback to a specific past shift they worked.

Admins list feedback (filterable by store, scoped to what they manage) and can delete entries.

Routes: employee `/employee/feedback`, `/employee/feedback/past-shifts`; admin `/admin/feedbacks`, `/admin/feedbacks/{id}/delete`; API mirror for both — see [API Reference](API-Reference).

---
See also: [Messaging](Messaging), [Activity Log and Settings](Activity-Log-and-Settings)
