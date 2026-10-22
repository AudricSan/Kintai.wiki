# Managing Employees

🌐 **English** · [Français](fr/Gerer-les-employes) · [日本語](ja/従業員の管理)

**Who:** managers and Owners with the *Employees* permissions (view / create / update / delete — see [Roles and Permissions](Roles-and-Permissions)). **Where:** menu **HR › Staff**.

## The staff list

The list shows each person with their store(s), role, status, **hours per month**, average hours per week and **estimated pay** (or "no rate configured").

- **Search** by name. It also understands readings: typing a romanised name finds someone whose name is written in kana or kanji, using the furigana fields.
- **Filter** by store, including *Without store*. Filters apply instantly, there is no filter button.
- **Export** the list as **PDF** or **JSON** (respects the store filter).
- **Employee statistics** opens the detailed hours and pay figures of a person.

Managers only see the people of the stores they manage.

## Adding an employee

1. **New user** (top right).
2. Fill the form, in cards:
   - **Identity** — last name, first name and their **furigana** (both required), optional display name (left empty it becomes "Last name First name"), gender, birth date, tax class (甲乙), education.
   - **Contact** — e-mail, phone, mobile, postal code, address.
   - **Guarantor** — name and phone.
   - **Employee** — employee code (optional, unique; the person can sign in with their code and the store code), **identification colour** (used in the schedule), *Visible on the schedule*, status.
   - **Password** — see below.
   - **Store and role** — choose the store and the role. Choosing the Owner role hides the store, since Owner covers the whole organisation.
3. Save. The e-mail and employee code are checked while you type: if one is already used, the form says so before you submit.

If the [Hiring Reports](Bundles-Catalog) bundle is on, a hiring report is created automatically.

### Passwords

No e-mail invitation is sent. If you leave the password empty, the account gets the default password **`0000`**, and the person is asked to change it. Tell them in person.

Anyone still using `0000` (or any password under 8 characters) sees a reminder banner on every page and a pop-up at each sign-in until they choose a new one; they can still use the app, but cannot get an API token. **Reset password** on the employee page sets `0000` again.

## The employee page

Click a person to open them. With only the *view* permission the page is read-only; with *update*, **every change saves by itself** as you edit (a Save button remains as a fallback).

- **Identity, contact, guarantor, employee info** — same cards as the creation form. This is also where you switch the **Owner account** on or off (full access to the whole organisation) and **reset the password**.
- **Stores table** — one row per store the person belongs to: store, role, **social deductions** (on/off), shift type, **base rate** and **personal rate**. Click a row to change the role, toggle deductions or remove the person from the store. **Assign to store** adds another store.
- **Reports** — shortcuts to start a salary or resignation report for the person, per store (when those bundles are on).

### Hourly rates

The pay of a shift is worked out in this order: a rate typed on the **shift** itself → the person's **personal rate** for that shift type → the **shift type's** default rate. Set a personal rate in the Stores table; override a single shift in the shift form ([Shift Scheduling](Shift-Scheduling#manual-adjustment)). The same calculation feeds the staff list, statistics, payslips and salary reports ([Time Clock and Payroll](Time-Clock-and-Payroll)).

### Deduction overrides

By default a person uses their store's social contribution rates ([Managing Stores](Managing-Stores#social-contributions)). Open **Deduction overrides** on a store membership to set different rates for this person only; **blank means the store rate**.

## Several stores

One person can belong to several stores with a different role, rate and status in each. To stop someone working without losing their record, set their status to *Inactive* rather than deleting them. When the Resignation Reports bundle is on, a resignation report records the departure and lets you reactivate the account later.

---
See also: [Roles and Permissions](Roles-and-Permissions), [Managing Stores](Managing-Stores), [Time Clock and Payroll](Time-Clock-and-Payroll)
