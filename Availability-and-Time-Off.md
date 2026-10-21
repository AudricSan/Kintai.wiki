# Availability and Time Off

🌐 **English** · [Français](fr/Availability-and-Time-Off) · [日本語](ja/Availability-and-Time-Off)

## Weekly availability

`Availability`: `user_id`, `store_id`, `day_of_week` (0–6), `start_time`, `end_time`, `is_available`.

There is **no dedicated admin controller** for editing an employee's availability — it's self-service only, from the employee's own profile page (`POST /employee/profile/availability`). Saving replaces all existing rows for that store: one row per day-of-week, either `is_available = 1` with the chosen times, or a placeholder `00:00–23:59`/`is_available = 0` row. A REST API (`AvailabilityController`) exists for programmatic CRUD if you need admin-side tooling — see [API Reference](API-Reference#availabilities).

## Time-off requests

`TimeoffRequest`: `user_id`, `store_id`, `start_date`, `end_date`, `type` (`vacation`/`sick`/`personal`/`unpaid`/`other`), `status` (default `pending`), `reason`, `admin_note`, `processed_by`/`processed_at`.

- **Employees** submit a request (`/employee/timeoff`, stays `pending`) and can cancel it while still pending.
- **Admins** (`/admin/timeoff`) can approve or refuse a pending request (notifies the employee either way), or create a time-off **directly as approved** on behalf of an employee (e.g. imposed leave/sick note) — bypassing the request stage entirely. Deleting a time-off entry works regardless of its status, useful for pulling an approved leave back off the calendar.

Approved time-off blocks creating a shift for that employee on the same date — see [Shift Scheduling](Shift-Scheduling#creating-and-viewing-shifts).

---
See also: [Shift Scheduling](Shift-Scheduling), [Open Shifts and Shift Swaps](Open-Shifts-and-Swaps)
