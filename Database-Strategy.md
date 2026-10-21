# Database Strategy

🌐 **English** · [Français](fr/Database-Strategy) · [日本語](ja/Database-Strategy)

> Source of truth: [`docs/database.md`](https://github.com/AudricSan/Kintai/blob/main/docs/database.md) in the repo (also translated to [FR](https://github.com/AudricSan/Kintai/blob/main/docs/i18n/database.fr.md)/[JA](https://github.com/AudricSan/Kintai/blob/main/docs/i18n/database.ja.md)).

## Overview
Kintai uses **Eloquent ORM** (`illuminate/database` ^13.19) as its sole data access layer. Supports SQLite (default, zero-config) and MySQL/MariaDB (production scale) — driver-agnostic, selected via `config/database.php`.

## Eloquent ORM

**Initialization** — bootstrapped by `DatabaseServiceProvider` via `Illuminate\Database\Capsule\Manager`.

**Models** (`src/Domain/Eloquent/`) — 36 `final` Eloquent models, all following the same pattern: `$guarded = []`, `$timestamps = false`, no behavior beyond relationships/casts. Grouped by domain:

- **Tenancy:** `User`, `Store`, `StoreUser`
- **Scheduling:** `Shift`, `ShiftType`, `Availability`, `ShiftClaim`, `ShiftSwapRequest`
- **Time & pay:** `Timeclock`, `TimeoffRequest`, `UserShiftTypeRate`, `StoreDeductionSetting`
- **Daily reports & HR:** `DailyReport`, `HiringReport`, `ResignationReport`, `SalaryReport`, `Feedback`
- **Communication:** `MessageThread`, `ThreadMessage`, `ThreadParticipant`, `Notification`
- **System & settings:** `ActivityEntry`, `AppSetting`, `ApiToken`, `CronToken`, `IcalToken`, `PasswordResetToken`, `ImportAlias`, `StoreFeature`, `StoreImportSetting`, `StorePhotoImage`, `StorePhotoSubmission`, `UserDashboardPref`, `UserNavPref`
- **i18n:** `Language`, `Translation` — legacy models, no longer read at runtime: translations are served from `lang/*.json` via `JsonLanguageRepository`/`JsonTranslationRepository`. Known tech debt, slated for removal.

The full, current list is always the source of truth: `ls src/Domain/Eloquent/`.

**Repository Pattern** — 30 repository interfaces in `src/Core/Repositories/`, bound to their implementation in `RepositoryServiceProvider`. Controllers and services must **never** use Eloquent models directly — only via injected repository interfaces. Almost all implementations wrap Eloquent models; the `Language`/`Translation` interfaces are the exception, bound to JSON-file-backed repositories instead (their `Database*Repository` counterparts still exist on disk but are unused dead code, predating the JSON migration — pending cleanup).

## Migration System
PHP-based, unified — one migration file covers both SQLite and MySQL, no raw SQL and no per-driver duplication.

- **Location:** `database/migrations/php/` (41 migrations)
- **Runner:** `php scripts/db-migrate.php`
- **Base class:** `kintai\Core\Database\Migration`
- **Idempotency:** guarded with `$this->schema()->hasTable()` — safe to run repeatedly

## Supported Drivers
- **SQLite:** default. Zero-config, file-based — good fit for a single-tenant deployment.
- **MySQL/MariaDB:** for higher write concurrency or existing hosting infrastructure.

> **SQLite does not enforce `ON DELETE CASCADE` here** — dependent rows are deleted explicitly in repository code, so behavior stays consistent across both drivers. Keep this in mind if you're adding a new repository that deletes a parent row: delete children explicitly.

## Backup & Portability
- Every instance can trigger a full SQL dump (`BackupService`) covering both database and uploaded files — see [Backups and Updates](Backups-and-Updates).
- Because each tenant is a single, self-contained database, moving to self-hosting is just the DB dump + the Kintai source — no extraction step needed.

---
See also: [Architecture](Architecture), [Multi-Tenancy](Multi-Tenancy)
