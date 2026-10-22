# Daily Reports and HR Documents

🌐 **English** · [Français](Rapports-journaliers-et-documents-RH) · [日本語](日報と人事書類)

Four [bundles](Bundles-Catalog) cover the paperwork of a store: **Daily Reports**, **Hiring Reports**, **Resignation Reports** and **Salary Reports**. Each is optional and has its own permissions ([Roles and Permissions](Roles-and-Permissions)).

## Daily Reports

**Requires:** the `daily-report` bundle. **Where:** menu **Reports › Daily Reports** (all stores) or a store's own list.

A daily report records the day's figures for one store: **sales**, **customers**, **labour cost**, **waste / loss**, and notes to share with the team. There is one report per store and day, and you cannot create one for a past date. The report also shows the shifts of the day.

### The workflow

1. **Draft** — anybody who works in the store can create and fill **their own** report: **New report**, enter the figures, save.
2. **Submitted** — **Submit** sends it for validation. People who can validate are notified ("Report awaiting validation").
3. **Validated** — someone with the *approve* permission clicks **Validate**; the **PDF** is generated and the author is notified. A validated report is locked.

You can also **edit** and **delete** reports according to the *update* / *delete* permissions, **download the PDF**, and **Send by mail** to the store's recipients (the PDF is attached).

The list can be viewed **by day** or **by store**, and filtered by month, year and store.

### Settings of a store

Open **Settings** on a store's daily reports:

| Setting | Effect |
|---|---|
| **Feature enabled** | Turns daily reports on or off for this store |
| **Calculation mode** | *Per day* (each report is one day), *Cumulative, automatic* (Kintai adds the previous days), or *Cumulative, entered* (you type totals that already include the previous days) |
| **Mail recipients** | One e-mail per line. Without any, sending by mail is disabled |
| **Auto-send** | Sends the e-mail automatically when a report is validated |
| **Schedule columns** | Which columns appear in the "next-day shifts" preview of the form |
| **Automatic validation** | Time of day (empty = off): at that hour, the previous day's report is validated if nobody did. Needs the hourly `auto-validate` task |
| **Reminder** | From this time, if today's report is not created yet, a reminder appears on the list (15:00 by default) |
| **"No report" time** | From this time the reminder stops and a day without a report shows as "No report" (18:00 by default) |

Who can create, submit, validate or delete reports is decided per role, not here.

### Automatic validation and reminders

The `auto-validate` [scheduled task](Scheduled-Tasks) validates reports left unvalidated, at the **Automatic validation** time set in the store's settings (nothing happens while that time is empty), then sends the PDF if auto-send is on. Between the **Reminder** and **"No report"** times, if today's report has not been created, the list shows "Today's daily report has not been submitted yet" with a button to create it.

## Hiring Reports

**Requires:** the `hiring-report` bundle. **Where:** **Reports › Hiring Reports**.

The new-hire paperwork (採用報告書) of an employee: identity, contact, guarantor and employment data (hire date, hired by, tax class Kou/Otsu). While the bundle is on, a report is **created automatically** each time you add an employee ([Managing Employees](Managing-Employees)); you can then browse, edit, delete and print it as a PDF.
## Resignation Reports

**Requires:** the `resignation-report` bundle. **Where:** **Reports › Resignation Reports**, or the **Resignation report** shortcut on an employee's page.

Records a departure (退職報告書): **resignation date**, **person in charge**, **resignation notice**. The employee's account is **deactivated on the resignation date** (immediately if that date is today or past) by the `resignation-deactivate` scheduled task or when you save.

Deleting a report offers two choices: **reactivate the employee and delete the report**, or **permanently delete the employee and the report**. An employee can also be **reactivated** later from the report.

## Salary Reports

**Requires:** the `salary-report` bundle. **Where:** **Reports › Salary Reports**, or **Salary report** on an employee's page. Needs the *Payroll › generate* permission.

A monthly payroll summary per store or per employee, pre-filled from shifts and daily reports and exported as a PDF (給与報告書). Full explanation in [Time Clock and Payroll](Time-Clock-and-Payroll#salary-reports).

All these documents are PDFs with Japanese fonts included, ready to print or archive.

---
See also: [Time Clock and Payroll](Time-Clock-and-Payroll), [Store Photos](Store-Photos), [Notifications](Notifications)
