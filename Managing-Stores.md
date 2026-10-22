# Managing Stores

🌐 **English** · [Français](fr/Gerer-les-magasins) · [日本語](ja/店舗の管理)

**Who:** people whose role has the *Stores* permissions (view / create / update / delete — see [Roles and Permissions](Roles-and-Permissions)). **Where:** menu **HR › Stores**.

A store is a workplace: it has its own staff, schedule, rules and, through [bundles](Bundles), its own reports and photos. Without a license the free plan allows **one active store** ([Bundles](Bundles#plan-and-license)).

## The stores list

Each store appears with its code, name and status. Open one to edit it. The same list gives access to the **store statistics**, the **profitability** page and the **Employee report** (hours and pay per person) — these need the *Payroll › view* permission.

## Creating or editing a store

Click **New store**, or open an existing one. The form is split in cards, saved together:

### Identity

| Field | Notes |
|---|---|
| **Code** | Short and unique; always upper case. Employees can use it to sign in |
| **Name** | Shown everywhere |
| **URL slug** (optional) | Short romanised name used in the store's web addresses, e.g. `tokorozawa-higashicho` (lower-case letters, digits, hyphens). Empty = the name is used as is. Old addresses keep working after a change |
| **Type** | Free category |
| **Status** | Active or inactive |

### Locale & currency

**Time zone** (required), **locale**, **currency**. For yen, **Yen symbol style** chooses between kanji (円) and the international symbol (¥) everywhere amounts are displayed.

### Contact

Phone, e-mail, street, postal code, city and country.

### Shift settings

| Setting | Effect |
|---|---|
| **Week start day** | First day in the calendar and the weekly timeline |
| **Min. concurrent staff** | Alert when any covered hour has fewer people than this (`0` = off) |
| **Reduced-staff hours** | A range (e.g. 22 → 6) where one person alone is normal: no understaffing alert in it |
| **Min. / Max. shift duration** | Minutes. A shift outside the range raises an alert (`0` = off) |
| **Auto-pause threshold / duration** | A shift longer than the threshold automatically gets a break of the given length (`0` = off) |

### Social contributions

Tick **Enable deductions on pay slips**, then set the employee share, as a percentage of gross pay, for **health insurance**, **pension** and **employment insurance**, the **income tax** (a simplified percentage) and the **resident tax** (a fixed monthly amount). They feed the payslips ([Time Clock and Payroll](Time-Clock-and-Payroll)). Individual employees can have their own rates, see [Managing Employees](Managing-Employees#deduction-overrides).

### Excel import settings

Describe how this store's planning spreadsheet is laid out (first and last column, hour of the first column, minutes per column, rows per block, which sheets to read) so [Shift Scheduling › Excel import](Shift-Scheduling#importing-a-schedule-from-excel) reads it correctly. **Download Excel template** gives a sheet laid out the expected way.

### Features

Switch off what this store does not use — **time clock, leave, swaps, open shifts, messaging, daily reports, photos, notes…** (the list depends on the enabled bundles). The menu entries and pages disappear for this store only. It is finer than turning a bundle off for the whole instance ([Bundles](Bundles)).

## Members

The **Members** card lists who works in the store, with their **role** and status (**Show inactive** reveals the others).

- **Add** — pick a person who is not yet a member and a role, then **Add**.
- **Change role** — choose the role in the list, then **Apply**.
- **Individual deductions** — rates for that person only; see above.
- **Remove** — takes the person out of the store.

## Deleting a store

Needs the *Stores › delete* permission. Prefer setting the store to *inactive* if you may need its history again.

---
See also: [Managing Employees](Managing-Employees), [Roles and Permissions](Roles-and-Permissions), [Shift Scheduling](Shift-Scheduling)
