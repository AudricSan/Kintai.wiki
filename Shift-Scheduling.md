# Shift Scheduling

🌐 **English** · [Français](Planning-des-shifts) · [日本語](シフト計画)

**Who:** managers and Owners with the *Shifts* permissions (view / create / update / delete / import — see [Roles and Permissions](Roles-and-Permissions)). **Where:** menu **Schedule**. Employees see the same data as **My planning**, read-only ([Dashboard](Dashboard)).

A **shift** is one person working in one store on one day, from a start to an end time, with a break and a shift type.

## Shift types

**Schedule › Shift Types** defines the kinds of shift a store uses (opening, closing, full day…).

| Field | Meaning |
|---|---|
| **Code**, **Name** | How the type is called |
| **Start / End** | Default hours proposed when you create a shift of this type |
| **Hourly rate** | Default pay rate for this type |
| **Color** | Colour on the schedule |
| **Status** | Active or inactive |

The page opens with a **store × type grid**: one row per type, one column per store, one switch per cell. A type can be used by several stores; switching a cell enables or disables that type for that store immediately. The last store of a type cannot be switched off. Only enabled types are offered when creating a shift in a store.

A type shared by several stores is **read-only** for people who do not manage all of them: they can enable or disable it for their own store but not edit or delete it.

## Seeing the schedule

Four views, switchable at the top of the Schedule pages:

- **List** — shifts day by day with date, time, duration, break, type and a total of hours; tick several and use **Delete selection**.
- **Calendar** — one month, with people, type colours and any leave.
- **Timeline** — hours across, people down, for **3 days** or a **week**. Bars take the shift type colour. A summary per day shows staff planned, peak and simultaneous headcount, and flags **understaffed** hours. Alerts count scheduling conflicts, short shifts and long shifts.
- **Conflicts** — see below.

Filters (store, person, date, month) apply instantly. **Print timeline** opens an A4 landscape page you can print or save as PDF from the browser.

## Creating and editing shifts

Three ways:

1. **New shift** — fill the form: store, person, date, start, end, break, shift type, notes. Once store and times are known, the form previews the **pay breakdown by time slot**. A shift ending before it starts is treated as **crossing midnight**.
2. **Drag on the timeline** — drag an empty zone ("Drag here to create a shift") to create a shift in a few seconds, then adjust the details.
3. **Excel import** — see below.

On the timeline, **click** a bar for details, **drag** it to move it to another time, day or person (only on stores you manage). When the Time Off bundle is on, you cannot schedule someone on a day of approved leave.

### Manual adjustment

The form's **Manual adjustment** section lets you override, for this shift only, the **hourly rate** and/or the **active minutes** — without changing the displayed hours. Empty means "calculate automatically". An adjusted shift is marked with a pencil, and a value typed here is never overwritten when a salary report is recalculated.

How a shift is priced, and how this feeds payslips: [Time Clock and Payroll](Time-Clock-and-Payroll). Order of rates: [Managing Employees](Managing-Employees#hourly-rates).

### Alerts

Alerts rely on the store's [shift settings](Managing-Stores#shift-settings):

- **Understaffed** — fewer people than the minimum during a covered hour (outside the reduced-staff range).
- **Short / long shifts** — below the minimum or above the maximum duration.
- **Conflicts** — the same person has two overlapping shifts.
- **Automatic break** — shifts longer than the threshold get a break added.
- **Employee unavailable** — the employee marked that weekday as unavailable in **Profile › Availability** ([Availability and Time Off](Availability-and-Time-Off)). When you create a shift, change its person or its date, or drag it onto such a day, a red box asks you to **Cancel** (main action) or **Force the schedule**. It is a warning, never a block, and is not raised when only the hours change.

## Solving conflicts

**Conflicts** lists every pair of overlapping shifts (A and B) for the chosen month and store, plus the shifts under the minimum duration. For each pair Kintai suggests:

- **Keep the newer one** (removes the older shift);
- **Adjust hours** of A or of B;
- **Reassign shift B** to another employee.

**Resolve all month conflicts** applies "keep the newer" to the whole month at once — check the list first.

## Importing a schedule from Excel

**Schedule › Import Excel** turns a spreadsheet grid (time slots in columns, people in rows, cells coloured where someone works) into shifts.

1. Choose the **destination store** and the **Excel file**, then **Analyze file**. The layout must match the store's [Excel import settings](Managing-Stores#excel-import-settings); **Download Excel template** on the store form gives a model.
2. A **preview** lists every detected shift with date, name as written in Excel, start, end, duration, the person matched, and a status: new, **Identical** to an existing shift, **Replaces old** (overlaps one that will be removed), or **Excel duplicate**. Use the **Show:** filter and **Ignore** rows you do not want.
3. Names are matched to the store's staff by exact name or an alias saved from earlier imports. A name not found can be created on the spot with **Quick create**; unmatched rows with no person are ignored.
4. Confirm to create the shifts. Existing shifts that overlap the imported ones are replaced.

Imports are recorded in the [Activity Log](Activity-Log-and-Settings).

## Open shifts

Shifts with no person assigned can be published for employees to apply — see [Open Shifts and Swaps](Open-Shifts-and-Swaps).

---
See also: [Managing Stores](Managing-Stores), [Planning Check](Planning-Check), [Open Shifts and Swaps](Open-Shifts-and-Swaps), [Time Clock and Payroll](Time-Clock-and-Payroll)
