# Daily Reports and HR Documents

🌐 **English** · [Français](fr/Daily-Reports-and-HR-Documents) · [日本語](ja/Daily-Reports-and-HR-Documents)

## Daily Reports (bundle)

Bundle: `src/Bundles/DailyReport/`, feature key `daily-report` (see [Feature Flags and Bundles](Activity-Log-and-Settings#feature-flags-and-bundles)).

Each report tracks per-store, per-day KPIs: `sales_total`, `customer_count`, `labor_cost`, `waste_total`, free-text notes, plus a JSON `data` bag for anything else. One report per store/day (enforced by a unique constraint).

**Workflow: draft → submitted → validated**, governed by `DailyReportPermissionService`, which now reads the dynamic RBAC permission catalog (`daily_reports.*` — see [Security Overview](Security-Overview#authorization-rbac)) instead of the legacy `store_user.role` string. Per-store JSON settings (`daily_report_settings`) still cover everything that isn't an authorization concern: mail recipients, `auto_send_on_validate`, `auto_validate_time`, reminder time, "no report" alert time, displayed columns, cumulative mode.

- Creating and submitting your **own** report is always self-service — any store member can do it once the feature is enabled for that store, no permission required (same self-service pattern as clocking yourself in or requesting your own time off).
- Editing, validating, sending the mail, or deleting **any** report (or someone else's) requires the matching permission (`daily_reports.update`/`.approve`/`.delete`) granted through a role — global or store-scoped — from `/admin/roles`.
- Viewing the report list/detail requires `daily_reports.view`, or falls back to self-service (your own reports only) for plain store members.
- Once validated, the report can be emailed — and if `auto_send_on_validate` is set, this happens automatically.

**PDF export:** `DailyReportPdfService` renders the report through mPDF (locale resolved from author → store → French default).

**Email delivery:** `DailyReportMailService` builds an inline HTML summary, attaches the PDF, sends via the app's mailer — only if `mail_recipients` is configured.

**Scheduled auto-validation:** `DailyReportAutoValidateService`, invoked by `scripts/auto-validate-reports.php`, meant to run hourly via cron (or the `/cron/auto-validate` endpoint — see [Backups and Updates](Backups-and-Updates#scheduled-jobs)). For each active store, if the current hour matches `auto_validate_time` and yesterday's report isn't validated yet, it validates it and — if configured — generates the PDF and emails it.

Routes: `/admin/stores/{id}/daily-reports*` (create/show/edit/submit/validate/send-mail/pdf/delete/settings), a global "all reports" view at `/admin/daily-reports`, and a full API mirror under `/api/v1/daily-reports*`.

## HR Documents (each its own bundle)

`HiringReport`, `ResignationReport`, and `SalaryReport` each live in their own bundle (`src/Bundles/HiringReport/`, `src/Bundles/ResignationReport/`, `src/Bundles/SalaryReport/`) — despite the naming similarity, none of them are part of the DailyReport bundle. They used to share one generic Core controller (`AdminReportController`, with an internal `repo(string $type)` dispatch); that controller is gone, replaced by three bundle controllers (`AdminHiringReportController`, `AdminResignationReportController`, `AdminSalaryReportController`) sharing their CRUD/PDF logic via a reusable `HasStaffReportCrud` trait. Access is governed by the standard [Roles and Permissions](Roles-and-Permissions) system (`documents.*` for hiring/resignation, `payroll.*` for salary).

- **Hiring report** (採用報告書): new-hire paperwork — name, furigana, birth date, address, guarantor, etc. Core still auto-generates one on every employee creation (standard form and Excel quick-create) regardless of whether this bundle is enabled — disabling it only removes the browse/edit/PDF UI, not that generation or the underlying data.
- **Resignation report** (退職報告書): also **deactivates the user account** on save (and can reactivate them later, or permanently delete the account together with the report).
- **Salary report** (給与報告書): a payroll summary — see [Time Clock and Payroll](Time-Clock-and-Payroll#salary-reports) for the custom date range, calculation-detail modal, and employee-scoped reports. Its create-form preset reads the DailyReport bundle's data to pre-fill the month's sales total — a bundle-to-bundle dependency, so salary-report creation assumes DailyReport stays enabled.

PDF export for these three uses its own mPDF setup with **explicit CJK font detection** (bundled `NotoSansJP-Regular.ttf`, falling back to Windows-installed Japanese fonts) — a more robust CJK path than the DailyReport bundle's PDF service.

Routes: `/admin/stores/{id}/reports/{hiring|resignation|salary}` (CRUD + PDF), plus global `/reports/resignation` and `/reports/salary` (all stores).

---
See also: [Time Clock and Payroll](Time-Clock-and-Payroll), [Activity Log and Settings](Activity-Log-and-Settings)
