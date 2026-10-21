# Roles and Permissions

🌐 **English** · [Français](fr/Roles-and-Permissions) · [日本語](ja/Roles-and-Permissions)

Kintai's authorization model is a dynamic RBAC system: instead of a hardcoded `staff`/`manager`/`admin` role string, permissions are granted to **roles** (created and edited by the Owner), and roles are **assigned** to users, either globally or scoped to a specific store.

## The three tables

- **`roles`** — `name`, `slug` (auto-generated, unique), `color`, `description`, `is_system`. There is exactly one system role: **Owner**, seeded at install, read-only (can't be edited or deleted), and implicitly granted every permission everywhere.
- **`role_permissions`** — which permission keys (e.g. `employees.view`, `payroll.generate`) a given role grants. Keys are `category.action` pairs defined in `PermissionCatalog` (`src/Core/Auth/PermissionCatalog.php`) — see the categories table below.
- **`role_assignments`** — who holds which role, and where: `user_id`, `role_id`, `scope_type` (`global` or `store`), `scope_id` (store ID, `null` for global). A user can hold different roles on different stores, plus a separate global assignment.

Enforcement is `PermissionService::can($user, $permissionKey, $storeId)` (`src/Core/Auth/PermissionService.php`) — true if any of the user's role assignments, scoped correctly, grants that key. Consumed by `PermissionMiddleware` (web) and `ApiPermissionMiddleware` (API), which read the route → permission-key mapping from `config/permissions.php` / `config/api-permissions.php`.

## Managing roles — `/admin/roles`

Owner-only (`AdminRoleController`, `src/UI/Controller/Web/System/AdminRoleController.php`).

- **List** (`/admin/roles`) — every role with a holder count.
- **Create/edit** (`/admin/roles/create`, `/admin/roles/{id}/edit`) — name, color, description, and a permission matrix: one card per category, each permission as a toggle, with a per-category granted/total counter and "select all"/"deselect all". The Owner role is shown read-only (no permissions to edit — it has everything by construction).
- **Delete** — blocked while the role still has any holder (`role_assignments` row); remove all assignments first.
- **Category visibility** — a category tied to a disabled bundle (see [Feature Flags and Bundles](Activity-Log-and-Settings#feature-flags-and-bundles)) is hidden from the matrix, but any permission keys a role already had in that category are preserved untouched on save and reappear if the bundle is re-enabled later.

## Permission categories

| Category | Actions |
| --- | --- |
| `employees` | view, create, update, delete |
| `shifts` | view, create, update, delete, import, export, validate |
| `stores` | view, create, update, delete |
| `payroll` | view, generate, export |
| `documents` | view, create, update, delete |
| `settings` | update |
| `timeoff` | view, create, update, approve, delete |
| `swaps` | view, create, update, approve, delete |
| `timeclock` | view, update, delete |
| `open_shifts` | view, publish, approve |
| `feedbacks` | view, update, delete |
| `daily_reports` | view, create, update, submit, approve, delete |

The full, always-current list lives in `PermissionCatalog::CATEGORIES`. A newly-created role starts with nothing granted.

## Assigning a role to a user

There's no standalone "assign role" screen — assignment happens where you already manage store membership and employees:

- **Adding a member to a store** (`/admin/stores/{id}/members`, or from the employee edit page's "Assign to store" modal) — the role dropdown lists every non-system role (`RoleAssignmentSyncService::assignableStoreRoles()`), creating a `store`-scoped assignment.
- **Changing a member's role** — same dropdown, on the store's member table / the employee edit page's Stores table (see [Managing Employees](Managing-Employees#the-employee-edit-page)).
- **Owner account** — the "Owner account" toggle on the user create/edit form creates (or removes) a `global`-scoped assignment to the system Owner role, instead of a plain `is_admin` flag flip. The user creation form's unified "Role" selector lists Owner alongside every dynamic role in one list.

## Scoping behavior

- A **store-scoped** assignment only grants the permission for that specific store — `PermissionMiddleware` narrows `managed_store_ids` to the stores where the checked key is actually granted, and controllers filter their data by that list.
- A **global-scoped** assignment (any role, not just Owner) grants the permission everywhere, no store restriction.
- A user can accumulate several assignments (e.g. `manager` role on Store A, a custom `cashier` role on Store B) — permissions are the union of everything currently granted.

## Self-service exceptions

A few actions bypass the permission system entirely for "your own" data, regardless of role: clocking yourself in/out, requesting your own time off, creating/submitting your own daily report, submitting your own feedback. See [API Reference](API-Reference#authorization-rbac) for the exact self/membership rules on the API side.

---
See also: [Managing Employees](Managing-Employees), [Managing Stores](Managing-Stores), [Security Overview](Security-Overview), [API Reference](API-Reference#authorization-rbac)
