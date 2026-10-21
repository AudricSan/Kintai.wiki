# Managing Employees

🌐 **English** · [Français](fr/Managing-Employees) · [日本語](ja/Managing-Employees)

Controller: `AdminUserController` (`src/UI/Controller/Web/Staff/AdminUserController.php`).

## Roles

Authorization is dynamic RBAC, not a hardcoded role string — see [Roles and Permissions](Roles-and-Permissions) for the full model (roles, permission categories, assignments, scoping). In short: a user's access comes from their **role assignments** (`role_assignments`), each either global (Owner-style, unrestricted) or scoped to a specific store, and each role grants a configurable set of permissions edited at `/admin/roles`. There is no more hardcoded `staff`/`manager`/`admin` selector in the UI.

Enforced by `PermissionMiddleware` (web): a global assignment → unrestricted; a store-scoped assignment → `managed_store_ids` narrowed to the stores where the relevant permission is granted; neither → redirected to `/employee` (`AdminMiddleware`) or `403 Forbidden` for a specific action the viewer's role doesn't cover.

## Creating an employee

Route: `POST /admin/users` (`storeUser()`). Fields include name, email, phone, `employee_code` (unique), plus HR fields — `furigana_last_name`/`furigana_first_name` are **required** (not just `last_name`/`first_name`), gender, tax classification, birth date, address, guarantor, etc. Email and employee code are checked for availability live as you type (`user-form-live-check.js`, debounced AJAX against `/admin/users/check-email` / `/admin/users/check-employee-code`).

**No email invite is sent.** If the password field is left blank, a temporary password is auto-generated from the lastname+firstname+employee-code (transliterated to ASCII) — communicate it to the employee out of band. `resetPassword()` simply sets the password to the literal `'0000'`, also with no email. Whoever signs in with `0000` (or any password under 8 characters) sees a reminder banner on every page and a pop-up at each login until they choose a new one (`PasswordReminderMiddleware`); the app stays usable, but the API refuses to issue them a token.. The Excel-import flow has its own `quickCreateUser()` shortcut that auto-generates a `@kintai.local` placeholder email if none is given.

The creation form's **Role** selector lists every dynamic role — Owner included — in one list (see [Roles and Permissions](Roles-and-Permissions#assigning-a-role-to-a-user)); picking Owner hides the store selector since that role applies organization-wide.

## The employee edit page

`/admin/users/{id}/edit` (`editUser()`/`updateUser()`). Reachable with just `employees.view`; actually saving requires `employees.update` — a viewer with only `employees.view` sees the page in **read-only mode** (fields disabled, a notice banner, no autosave) rather than a form that would reject their save.

- **Identity/contact/HR info** — a grid of cards (identity, personal details, contact, guarantor, employee info incl. status/Owner toggle/password reset). Saves in the background as you edit (autosave on every field change, `user-form-autosave.js`) — the visible "Save"/"Cancel" pair at the bottom of the page is an explicit fallback, not the only way to save.
- **Stores table** — one row per store × shift-type combination the employee is assigned to: store, role, social deductions (inline toggle, auto-saves), shift type, base rate, custom rate (inline input, auto-saves). Clicking a row opens a popup to change that membership's role, toggle deductions, or remove the member. "Assign to store" opens a picker modal instead of an always-visible inline form.
- **Reports** — quick links to start a resignation or salary report for this employee, per store they belong to.

## Search

`/admin/users` supports name search including **kana/romaji-aware matching** against the furigana fields (`kana-search.js`) — typing a romanized name still matches an employee whose name is stored in katakana.

## Store membership

A user can belong to **multiple stores** (multiple `store_user` rows), each with its own role assignment, `staff_code`, `hire_date`, `contract_type`, `hourly_rates`, `is_active` flag, and `deduction_overrides`.

## Per-store hourly rates

`UserShiftTypeRate` lets you set a personal hourly rate for a given employee + shift type combination (unique per user/shift-type pair), overriding that shift type's own default rate. Set/removed inline from the Stores table on the edit-user page (see above; `setUserRate()`/`deleteUserRate()`), or overridden per-shift — see [Shift Scheduling](Shift-Scheduling#manual-shift-adjustment). Used throughout stats and payslip calculations — see [Time Clock and Payroll](Time-Clock-and-Payroll).

---
See also: [Roles and Permissions](Roles-and-Permissions), [Managing Stores](Managing-Stores), [Time Clock and Payroll](Time-Clock-and-Payroll)
