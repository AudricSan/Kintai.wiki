# Database Strategy

🌐 **English** · [Français](fr/Strategie-base-de-donnees) · [日本語](ja/データベース戦略)

**Who:** developers.

## Overview

Kintai uses **Eloquent** (`illuminate/database`) as its only data layer. It runs on **SQLite** (the default, nothing to install, one file) or **MySQL / MariaDB** (more write concurrency, existing hosting), chosen by `config/database.php` and `config/database.local.php`. The code is driver-agnostic.

## Models

`src/Domain/Eloquent/` holds the Core's `final` models (38 files, including `Casts/`). They all follow the same pattern: `$guarded = []`, `$timestamps = false`, and nothing but relationships and casts. They cover:

- **People and places:** `User`, `Store`, `StoreUser`, `RouteSlug`
- **Roles:** `Role`, `RoleAssignment`, `RolePermission`
- **Scheduling:** `Shift`, `ShiftType`, `ShiftTypeStore`, `ShiftDeletionLog`, `Availability`
- **Pay:** `UserShiftTypeRate`, `StoreDeductionSetting`
- **Store settings:** `StoreFeature`, `StoreImportSetting`, `ImportAlias`
- **Dashboard and navigation:** `UserDashboardPref`, `UserDashboardLayout`, `RoleDashboardLayout`, `UserNavPref`
- **Notifications:** `Notification`, `NotificationPreference`, `WebPushSubscription`, `DevicePushToken`
- **Calendars:** `IcalToken`, `CalendarConnection`, `CalendarEventLink`, `CalendarSyncQueueItem`
- **Access and system:** `ActivityEntry`, `AppSetting`, `ApiToken`, `CronToken`, `PasswordResetToken`, `RememberToken`
- **Bundles:** `InstalledBundle`, `BundleRegistry`

`ls src/Domain/Eloquent/` is always the up-to-date list. **Each bundle owns its own models, repositories and tables**; they live in the bundle, not here. Translations are not in the database: they are read from `lang/*.json` ([Activity Log and Settings](Activity-Log-and-Settings#languages)).

## Repositories

`src/Core/Repositories/` has 31 interfaces, bound to `Database*Repository` implementations in `RepositoryServiceProvider` (a bundle binds its own in its own provider). Controllers and services depend on the **interface only** and never use a model or a concrete repository directly. When you add a feature that stores data: write the interface, the implementation, bind it.

## Migrations

PHP files, **one file for both drivers** — no raw SQL, no duplicates per driver.

- **Where:** `database/migrations/php/` (101 files). Bundles carry their own migrations, run by `BundleMigrationRunner`.
- **Format:** `return new class(...) extends kintai\Core\Database\Migration` with `up()` and `down()`.
- **Idempotent:** guard with `hasTable()` / `hasColumn()` so re-running is harmless.
- **Run:** `php scripts/db-migrate.php` (apply) or `--dry-run` (list pending Core and bundle migrations). The web installer, the provisioner and the in-app update run them too. `MigrationRunner` records applied files in a `migrations` table.

New instances should be correct from their creation: fix the schema in the creating migration first, and add an aligning migration only for instances that already exist.

## SQLite and cascades

SQLite does **not** enforce `ON DELETE CASCADE` here. Repositories delete dependent rows explicitly, so behaviour is the same on both drivers. When you write a repository that deletes a parent row, delete its children yourself.

## Backup and portability

`BackupService` makes a zip of the database (SQLite file, or a SQL export for MySQL) plus uploads — see [Backups and Updates](Backups-and-Updates). Each customer being one self-contained database, moving to self-hosting is the dump plus the Kintai files.

---
See also: [Architecture](Architecture), [Multi-Tenancy](Multi-Tenancy), [Installation](Installation)
