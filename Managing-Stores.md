# Managing Stores

🌐 **English** · [Français](fr/Managing-Stores) · [日本語](ja/Managing-Stores)

Only a **global Owner** (`users.is_admin = 1`) can create or delete stores — store managers get a `ForbiddenException` if they try. Controller: `AdminStoreController` (`src/UI/Controller/Web/Staff/AdminStoreController.php`), business logic in `StoreService`.

## Creating / editing a store

Route group: `/admin/stores*`. A store has:

| Field | Notes |
| --- | --- |
| `name`, `code` | `code` is unique |
| `type` | default `retail` |
| `timezone`, `currency`, `locale` | default `UTC`, `EUR`. For JPY, a separate "Yen symbol style" setting picks kanji (円, the historical default) or the international symbol (¥) for display everywhere amounts are shown |
| `address_street/city/postal/country`, `phone`, `email` | |
| `break_settings` (JSON) | default `{"min_shift_hours":6,"break_minutes":60}` |
| `opening_hours` (JSON) | |
| `low_staff_hour_start/end`, `min_staff_per_day` | used for understaffing warnings |
| `min_shift_minutes` / `max_shift_minutes` | default 120 / 480 — enforced when creating shifts |
| `week_start_day` | default 1 (Monday) |

The edit-store form has tabs for general info, scheduling limits, Excel import mapping, payroll deduction rates, and feature toggles — all saved together.

## Store settings (separate tables, same form)

- **Deduction settings** (`store_deduction_settings`, one row per store): `enabled`, `health_insurance_rate` (4.99%), `pension_rate` (9.15%), `employment_insurance_rate` (0.60%), `income_tax_rate`, `resident_tax_monthly` — used for the payslip deduction math in [Time Clock and Payroll](Time-Clock-and-Payroll).
- **Excel import settings** (`store_import_settings`): `col_start/col_end`, `base_hour`, `minutes_per_col`, `block_size`, `shift_rows`, `sheet_filter_pattern`, `auto_pause_after_minutes`, `auto_pause_minutes` — consumed by the Excel shift importer, see [Shift Scheduling](Shift-Scheduling#excel-import).
- **Feature toggles** (`store_features`, composite key `store_id`+`feature_key`): per-store on/off switches for `shifts`, `timeclock`, `timeoff`, `swaps`, `open_shifts`, `messages`, `daily_reports`. If no rows exist for a store, **all features are treated as enabled by default**. This is a finer-grained toggle than the global bundle flags in [Feature Flags and Bundles](Activity-Log-and-Settings#feature-flags-and-bundles) — it lets one store disable, say, messaging for its employees even while the Messaging bundle is globally enabled.

## Store membership

A user joins a store via the `store_user` pivot table (see [Managing Employees](Managing-Employees) for rates and membership details, and [Roles and Permissions](Roles-and-Permissions) for what the role dropdown actually assigns). Membership routes: `/admin/stores/{id}/members` (add/change role/remove), and per-member deduction overrides at `/admin/stores/{id}/members/{mid}/deductions`.

## Stats, profitability, payslips

`AdminStoreController` also exposes store-level stats, profitability, and per-employee payslip views/PDF export — see [Time Clock and Payroll](Time-Clock-and-Payroll#payslips) for the calculation details.

---
See also: [Managing Employees](Managing-Employees), [Roles and Permissions](Roles-and-Permissions), [Shift Scheduling](Shift-Scheduling)
