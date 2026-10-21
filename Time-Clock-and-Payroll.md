# Time Clock and Payroll

🌐 **English** · [Français](fr/Time-Clock-and-Payroll) · [日本語](ja/Time-Clock-and-Payroll)

## Clocking in / out

`Timeclock`: `user_id`, `store_id`, `shift_id` (nullable link to a scheduled shift), `shift_date`, `clock_in_time`, `clock_out_time` (nullable while active), `duration_minutes` (nullable while active), `clock_in_ip`/`clock_out_ip`, `notes`.

Employees clock in/out from `/employee/timeclock` — plain session-authenticated endpoints (not the Bearer-token API). Clocking in while already clocked in raises a conflict error; clocking out closes the active entry and computes `duration_minutes`.

Admins can list, manually correct (`clock_in_time`/`clock_out_time`, recomputing duration), or delete timeclock entries at `/admin/timeclocks`.

## Wage estimation

`ShiftWageCalculator::costOf()` (`src/Core/Services/ShiftWageCalculator.php`) is the **single** cost-of-a-shift resolution used consistently everywhere a shift's estimated pay is shown — the admin salary report, the staff list's "Est. pay" column, and the employee dashboard all call the same method, so the same shift always produces the same amount everywhere. Resolution order: manual per-shift `hourly_rate_override` → personal `UserShiftTypeRate` → the shift type's default rate → 0 for the rate; `net_minutes_override` → `duration_minutes - pause_minutes` for net minutes — see [Shift Scheduling](Shift-Scheduling#manual-shift-adjustment). A separate method, `calculate()`, splits a shift's minutes across overlapping shift-type "bands" (handles cross-midnight shifts) — used when confirming an Excel import to populate `shifts.estimated_salary`/`wage_breakdown`.

## Salary reports

Route group `/admin/stores/{id}/reports/salary*` and a global cross-store list at `/admin/reports/salary` (`AdminSalaryReportController`, bundle `src/Bundles/SalaryReport/`).

- **Period:** pick a calendar month, or a **custom date range** — either way, `GET .../reports/salary/calculate` recomputes hours, pay, and deductions live from shifts whenever the period changes, rather than only computing once at page load.
- **Calculation detail:** a "View calculation detail" button opens a modal showing, per employee (whole-store report) or per shift (employee-scoped report), the underlying breakdown — for an employee-scoped report, **every shift in the period** (day, date, type, schedule, gross/pause/net hours, rate, amount, with totals), not just the aggregate gross/deductions/net summary.
- **Employee-scoped reports:** triggered from the 💰 button on `/admin/users`, a report can be scoped to a single employee instead of the whole store — store-wide-only fields (active headcount, new hires, resignations) are hidden in that case.
- **Editing:** recalculating an already-saved report asks for confirmation before overwriting saved values, and never silently discards a shift's manual rate/minutes override (see [Shift Scheduling](Shift-Scheduling#manual-shift-adjustment)) — the recalculate button only re-sums shifts, each already carrying its own adjustment.

## Payslips

If a store's deduction settings are enabled **and** the employee is marked `subject_to_deductions`, the payslip applies health-insurance/pension/employment-insurance/income-tax percentage deductions plus a flat monthly resident tax (rates configured per store — see [Managing Stores](Managing-Stores#store-settings-separate-tables-same-form)), yielding net pay. Rendered as a web view and PDF export from the store's employee page.

---
See also: [Managing Employees](Managing-Employees), [Managing Stores](Managing-Stores), [Shift Scheduling](Shift-Scheduling), [Daily Reports and HR Documents](Daily-Reports-and-HR-Documents)
