# Backups and Updates

🌐 **English** · [Français](fr/Backups-and-Updates) · [日本語](ja/Backups-and-Updates)

The Backups and Updates admin pages were split into two separate tabs: **Backups** (`/admin/backup`, create/restore/delete) and **Updates** (`/admin/update`, the self-update UI).

## Backups

`BackupService`:
- **Create** — zips either `storage/app/database.sqlite` (SQLite) or a hand-rolled MySQL dump (`SHOW TABLES`/`SHOW CREATE TABLE`/`INSERT INTO ... VALUES`, not `mysqldump`), plus `storage/uploads` and a metadata file, into `storage/backups/backup_<timestamp>.zip`.
- **Retention** — `enforceRetention()` deletes the oldest backups beyond the configured `backup_max_keep` (see [App Settings](Activity-Log-and-Settings#app-settings)).
- **Restore** — automatically creates a safety backup first, then extracts and replays the target zip (DB + uploads).
- **Code snapshot** — separately, `createCodeSnapshot()` zips the whole app tree (excluding `storage/`, `vendor/`, `.git/`) as a pre-update safety net.

## Self-update

`GithubUpdateService` orchestrates updates from GitHub Releases (see [Releasing a Version](Releasing-a-Version) for the publishing side):

1. `checkLatestRelease()` compares the latest GitHub Release tag against the installed version (`config/app.php`).
2. `applyUpdate()`: create safety backup + code snapshot → download the release zipball → extract → sync files (copying new/changed files, deleting files removed from the release, while **never touching** `storage/`, `vendor/`, `.git/`, `config/database.local.php`, or `.env`) → run pending migrations → conditionally run `composer install` if `composer.lock` changed (best-effort; failure is treated as non-fatal, working around a documented Windows/Apache `proc_open` instability).
3. Progress is streamed to the admin UI; a manifest file tracks what was installed so a future update knows what to clean up if a file disappears from the release.

## Scheduled jobs

- **`auto-validate`** — the only cron job actually wired to a live HTTP route today: `GET /cron/auto-validate`, authenticated by a simple `?token=SECRET` query param matched against the `CRON_SECRET` env var (not Bearer/API-token auth). Runs `DailyReportAutoValidateService` — see [Daily Reports](Daily-Reports-and-HR-Documents#daily-reports-bundle).
- **`backup`** — a more modern `CronRunner`/`CronJobInterface`/`CronToken` mechanism exists in code (`BackupJob` fully implemented, supports Bearer-style token auth against a dedicated `cron_tokens` table, job-scoped and expiring tokens) — **but it is not currently wired to any route**. There is no live `/cron/backup` (or `/api/v1/cron/...`) endpoint; only unit tests exercise `CronRunner` directly. If you need scheduled backups today, trigger them through the authenticated admin UI or automate the `admin.backup.create` web route instead.

---
See also: [Releasing a Version](Releasing-a-Version), [Database Strategy](Database-Strategy)
