# Installation

🌐 **English** · [Français](fr/Installation) · [日本語](ja/Installation)

Kintai can be installed two ways: the **web installer** (self-hosted, point-and-click) or the **CLI provisioner** (scriptable, e.g. for a new SaaS tenant). Both converge on the same steps: create/configure the database, run migrations, create the admin account, write a lock file.

## Prerequisites

The web installer **checks these requirements before it starts** and lists what is missing in plain words (PHP version, extensions, writable folders):
- PHP 8.3+
- Composer 2.x
- PHP extensions: `pdo_sqlite` and/or `pdo_mysql`, `mbstring`, `gd`, `intl`
- Either SQLite (zero-config) or MySQL/MariaDB

## Web installer (`public/install.php`)

1. Visit the app URL — if `storage/installed.lock` already exists, you're redirected to `/` immediately (the installer refuses to run twice).
2. Fill the form: admin first/last name, email, password (min. 8 characters), database driver (`sqlite` or `mysql`), and — for MySQL — host/port/database/user/password. A "run seed data" checkbox is also available.
3. On submit:
   - **MySQL only**: the installer connects without selecting a database and runs `CREATE DATABASE IF NOT EXISTS ... utf8mb4/utf8mb4_unicode_ci`.
   - Writes `config/database.local.php` — a plain PHP array (via `var_export`) with the chosen driver and connection details. This file is **never committed** to the repo (see [Database Strategy](Database-Strategy)).
   - **SQLite only**: creates `storage/app/` and an empty `database.sqlite` file if missing (Eloquent refuses to connect to a SQLite file that doesn't exist yet).
   - Boots the framework and runs every pending migration (`MigrationRunner::run()`).
   - If seeding was requested, executes every `*.sql` file under `database/seeds/{driver}/` in sorted order.
   - Creates the admin user (bcrypt, cost 12), `is_admin = 1`.
   - Writes `storage/installed.lock` (a random 64-char hex token) — this is what future requests check to refuse re-running the installer.
4. On success you're redirected to `/` after 2 seconds.
5. On any exception, the installer rolls back by deleting `config/database.local.php` and `storage/installed.lock`, so you can safely retry.

## CLI provisioner (`scripts/provision.php`)

Scriptable equivalent of the web installer — used for automated tenant provisioning (SaaS orchestration) or headless self-hosted setups.

```bash
php scripts/provision.php \
    --admin-email=admin@example.com \
    --admin-password=secret \
    [--admin-first-name=Admin] \
    [--admin-last-name=Demo] \
    [--db-driver=sqlite|mysql] \
    [--db-host=127.0.0.1] \
    [--db-port=3306] \
    [--db-name=kintai] \
    [--db-user=root] \
    [--db-pass=] \
    [--db-prefix=kt_] \
    [--seed] \
    [--force]
```

Every option also has an environment-variable fallback (same name, uppercase, e.g. `ADMIN_EMAIL`, `DB_DRIVER`). `--admin-email`/`--admin-password` are required (script exits 1 if missing); `--force` allows re-provisioning over an existing `installed.lock`.

Steps: create `storage/{app,logs,backups}` → (MySQL) create the database → write `config/database.local.php` → boot + migrate → optional seed → create admin (bcrypt cost 12) → write `storage/app/version.json` (`version`, `installed_at`, `updated_at`) → write `storage/installed.lock`.

## After the installer

You are signed in as the Owner and taken to the [Setup Wizard](Setup-Wizard) (organisation, first store, e-mail, notifications, backups, bundles, license). Then schedule the [tasks](Scheduled-Tasks).

## Running migrations manually

```bash
php scripts/db-migrate.php
```

Boots the framework and calls `MigrationRunner::run()`. It scans `database/migrations/php/*.php` alphabetically, skips migrations already recorded in the `migrations` table, and runs the rest. Each migration file `return`s an anonymous class extending `kintai\Core\Database\Migration` with `up()`/`down()` methods, guarded with `hasTable()` checks so re-running is safe.

> **Note:** older docs (and this script's own historical usage examples) mention a `--dry-run` flag. As of the current codebase, `scripts/db-migrate.php` takes **no CLI arguments at all** — the flag is not implemented. Preview pending migrations by reading `database/migrations/php/` and comparing against the `migrations` table instead.

## What gets written to disk

| Path | Written by | Committed to git? |
| --- | --- | --- |
| `config/database.local.php` | Installer / provisioner | No — generated at install time |
| `storage/app/database.sqlite` | Installer (SQLite driver only) | No |
| `storage/installed.lock` | Installer / provisioner | No |
| `storage/app/version.json` | Provisioner / self-update process | No |

See [Configuration Reference](Deployment#configuration-files) for the full list of `config/*.php` files and what each controls.
