# Tomorrow's Schedule Check

🌐 **English** · [Français](fr/Validation-du-planning-de-demain) · [日本語](ja/翌日シフトの確認)

**Who:** store managers (submit), approvers (validate), Owners · **Requires:** the `planning-check` bundle (contract `^1.27`) · **Permissions:** `planning_check.view`, `.submit`, `.approve`, `.settings`, all store-scoped.

Before a daily deadline, a window asks the manager whether tomorrow's shifts are correct. Once an approver validates, a PDF of the schedule is sent to the store's recipients (typically the boss).

## The flow

1. **Submit** — from 6:00 (default) a window shows a preview of tomorrow's shifts. The manager answers **"Yes, the schedule is correct"** (the first manager who submits is enough). With no shift at all, they must explicitly confirm "no shifts tomorrow". **"No, edit the schedule"** opens tomorrow's planning and shrinks the window to a bar at the bottom of the page ("Back to validation").
2. **Validate** — a user holding `planning_check.approve` approves: the **PDF is generated and e-mailed** to the store's recipients. They can also **refuse with a reason**; it goes back to the submitter, who corrects and submits again.
3. **Deadline** — with no submission by the deadline (12:00 by default), approvers and Owners are notified (`planning_check_overdue`). Nothing is sent automatically and the window stays visible, marked "late". Without a scheduled task, the first page loaded after the deadline triggers the escalation; with the `planning-check-escalate` task it happens on time (see [Scheduled Tasks](Scheduled-Tasks)).
4. **Resend** — if the schedule changes after sending, the history offers "Resend an updated version" (the PDF is marked "updated version"; the sending history is kept). A failed send can be retried.

## Per-store settings

Enable the check, window start time, deadline, days concerned (tomorrow must be one of them), PDF recipients (10 at most), include unassigned open shifts, and a test PDF sent to yourself. Grant the permissions to roles from [Roles and Permissions](Roles-and-Permissions).

## Notifications

`planning_check_submitted` (to approvers), `planning_check_validated` / `_rejected` (to the submitter), `planning_check_overdue` (approvers and Owners), `planning_check_failed` (PDF sending failed). Push is on by default, e-mail off; each opens the history and is marked read automatically. See [Notifications](Notifications).

---
See also: [Shift Scheduling](Shift-Scheduling), [Bundles Catalog](Bundles-Catalog)
