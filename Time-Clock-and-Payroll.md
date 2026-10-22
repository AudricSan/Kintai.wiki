# Time Clock and Payroll

🌐 **English** · [Français](fr/Pointage-et-paie) · [日本語](ja/打刻と給与)

## Clocking in and out

**Requires:** the `timeclock` bundle. **Where:** employees — menu **Schedule › Timeclock** and the dashboard; managers — **Schedule › Time Clocks**.

### As an employee

1. Open **My timeclock**. It shows your state — *Not clocked in yet*, or *On duty* with "Clocked in since…" — and **this week's** entries.
2. Choose the store if you work in several, then click **Clock In** when you start.
3. Click **Clock Out** when you finish. The duration is calculated for you.

You cannot clock in twice: Kintai says "A clock-in is already active — clock out before starting a new one". Clocking out with nothing running says there is no active clock-in.

**No connection?** On a phone with the [installed app](Install-the-App), the tap is **queued** ("Action queued (offline)") and sent automatically when the connection returns; the page shows how many entries are waiting. If one cannot be synced it is retried at the next page load.

### As a manager

**Time Clocks** lists every entry (person, store, in, out, duration, running or finished) and a count of people currently clocked in. You can **edit** an entry's start and end (leave the end empty if the person is still working) or **delete** it. Permissions: *Time clock › view / update / delete*.

## How a shift is priced

The estimated pay of a shift is the same everywhere it is displayed — staff list, employee dashboard, statistics, reports — because one calculation is used. For each shift:

- **Rate:** the rate typed on the shift ([manual adjustment](Shift-Scheduling#manual-adjustment)) → the employee's **personal rate** for that shift type → the **shift type's** default rate → otherwise none ("no rate configured").
- **Hours:** the active minutes typed on the shift, otherwise the duration minus the break.

Rates are set in [Managing Employees](Managing-Employees#hourly-rates) and [Shift Scheduling](Shift-Scheduling#shift-types).

## Statistics per store and per person

**Reports › Employee report** (needs *Payroll › view*) shows, for 7 days, 30 days, 3, 6 or 12 months: active employees, shifts analysed, gross and net hours, total estimated cost, average cost per hour, absence days, swaps and the longest run of consecutive days, with a table per person and charts (hours and cost per employee). **Export PDF** prints it. Opening a person gives their monthly hours, hours by shift type and by day of the week, and recent shifts. The same data is available from a store's **statistics** and **profitability** pages.

## Salary reports

**Requires:** the `salary-report` bundle · permission *Payroll › generate*. **Where:** **Reports › Salary Reports**, or the 💰 shortcut on an employee in **HR › Staff**.

A salary report summarises one month (or a **custom date range**) for a store or for one employee, pre-filled from the shifts and the [daily reports](Daily-Reports-and-HR-Documents).

1. **New report**, then choose *Store-wide report* or *Per employee*.
2. Pick the **month** (or a *Custom range*: from / to). Hours, pay and deductions are calculated as soon as the period changes.
3. Review the sections: **Basic information**, **Staff summary** (active employees, man-hours, average hourly wage), **Financial summary**, **Deductions** (withholding tax, residence tax, other), **Payout split** (bank transfer / hand-delivered), **Staff movements** (new hires, resignations) and **Notes**. A per-employee report only covers that person and hides the store-wide fields.
4. **View calculation detail** opens the breakdown: per employee for a store report, and **every shift of the period** (day, type, schedule, gross / break / net hours, rate, amount) for an employee report. *Breakdown by shift type* is also available.
5. Save. **PDF** exports the report (Japanese fonts included).

**Recalculate** re-sums the shifts and asks before overwriting what you saved; it never replaces a rate or minutes you typed by hand on a shift.

### Deductions

If the store has **Enable deductions on pay slips** ticked ([Managing Stores](Managing-Stores#social-contributions)) and the employee's membership has deductions on, health insurance, pension, employment insurance and income tax are taken as percentages of gross pay, plus the fixed monthly resident tax. The result is gross pay, total deductions and **net pay**. Individual rates can override the store's ([Managing Employees](Managing-Employees#deduction-overrides)).

> The figures are **estimates** and do not replace a legal pay slip.

---
See also: [Managing Employees](Managing-Employees), [Managing Stores](Managing-Stores), [Shift Scheduling](Shift-Scheduling), [Daily Reports and HR Documents](Daily-Reports-and-HR-Documents)
