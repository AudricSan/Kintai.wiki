# Shift Scheduling

🌐 **English** · [Français](fr/Shift-Scheduling) · [日本語](ja/Shift-Scheduling)

## Shift types

`ShiftType`: `name`, `code` (no longer required to be unique per store), default `start_time`/`end_time`, `hourly_rate` (default pay for this type), `color` (hex, default `#3B82F6`), `sort_order`, `is_active`. Managed at `/admin/shift-types*` (`AdminShiftTypeController`). New types default to `08:00`–`16:00`, color `#6366f1`.

A shift type can be **enabled on more than one store**, via a `shift_type_stores` pivot table (a type used to belong to exactly one store). `/admin/shift-types` leads with a store×type matrix — one row per shift type, one column per store, each cell a toggle that instantly enables/disables that type for that store (`admin.shift_types.toggle_store`) — above the classic add/edit/delete list. Disabling the last remaining store for a type is rejected. Creating or editing a shift only offers/accepts shift types actually enabled for that shift's store.

Shift types drive the color shown on calendar/timeline blocks and the default hourly rate used by the wage calculator when no personal `UserShiftTypeRate` override (and no manual per-shift override, see below) applies.

## Creating and viewing shifts

`Shift` fields: `store_id`, `user_id` (nullable = unassigned/open), `shift_date`, `start_time`/`end_time`, `shift_type_id`, `cross_midnight`, `pause_minutes`, `duration_minutes`, `notes`, `estimated_salary`, `wage_breakdown` (JSON), plus the manual-adjustment fields below. Controller: `AdminShiftController` (`/admin/shifts*`).

Views available: list, monthly calendar, week/3-day Gantt-style timeline (with a print-friendly variant), and a day view. Employees see the same timeline for "my planning" plus their own week/calendar views.

- **Drag & drop:** create-by-drag (`quickShift`) and drag-to-reschedule (`moveShift`) — only enabled when the viewer `can_manage` that store.
- **Bulk actions:** delete up to 100 shifts per request.
- **Overlap/conflict detection:** pairwise overlap check per employee (handles `cross_midnight`), plus a "too-short shift" check against the store's `min_shift_minutes`. `resolveNewerConflict()` can auto-delete the older of two overlapping shifts, one at a time or in bulk for a whole month.
- **Time-off guard:** creating/editing/moving a shift onto a date where the employee has an **approved** time-off request is blocked — see [Availability and Time Off](Availability-and-Time-Off).

## Manual shift adjustment

The shift form has an optional "Manual adjustment" section to override, on a single shift, either the hourly rate (`hourly_rate_override`) and/or the active/net minutes (`net_minutes_override`) — without changing its scheduled start/end time. Either field left empty falls back to the normal automatic resolution.

`ShiftWageCalculator::costOf()` (`src/Core/Services/ShiftWageCalculator.php`) is the single resolution point, used consistently by the salary report, the staff list, and the employee dashboard:
- **Rate:** `hourly_rate_override` → personal `UserShiftTypeRate` → the shift type's default `hourly_rate` → 0.
- **Net minutes:** `net_minutes_override` → `duration_minutes - pause_minutes`.

An adjusted shift is marked with a pencil icon in the shifts list and in a salary report's shift-by-shift detail. Recalculating a salary report can never silently overwrite a manual adjustment — the recalculate button only re-sums existing shifts, each already carrying its own override.

## Excel import

Controller: `AdminShiftImportController` (`/admin/shifts/import*`), service: `ExcelShiftImportService`. Three-phase pipeline, tuned per-store via the Excel import settings ([Managing Stores](Managing-Stores#store-settings-separate-tables-same-form)):

1. **Visual detection** — scans cell colors/borders on a Japanese-style grid schedule sheet (columns = time slots, rows = day blocks).
2. **Business qualification** — a confidence score (0–100) per detected segment: valid employee name (+40), top/bottom borders present (+20), duration ≥4h (+10), ≥8h (+10 bonus). Low-confidence segments are flagged as likely absences rather than real shifts.
3. **Deduplication** — removes duplicate detections; short noise segments (<30 min) are merged or dropped.

Workflow: upload (max 20MB, archived under `storage/uploads/{store}/`, last 5 kept) → parsed rows matched to existing users by exact name or a saved alias, restricted to that store's own members (a name shared with another store's employee never cross-matches) → conflict-flagged (`db_exact_match`/`db_overlap`/`db_duplicate`) → **preview page** where the admin can edit/skip rows or quick-create an unmatched employee inline → **confirm**: computes duration/cross-midnight, applies auto-pause rules, runs the wage calculator, deletes overlapping existing shifts before inserting, and removes now-obsolete shifts inside the imported range. Staff-name → user aliases are saved per store for next time.

## Open shifts and shift claims

See [Open Shifts and Shift Swaps](Open-Shifts-and-Swaps).

---
See also: [Managing Stores](Managing-Stores), [Open Shifts and Shift Swaps](Open-Shifts-and-Swaps), [Time Clock and Payroll](Time-Clock-and-Payroll)
