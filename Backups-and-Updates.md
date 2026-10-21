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

Automatic backups and the other recurring jobs run through the scheduled tasks (`backup`, `log-purge`, `license-check`, `notification-purge`, `system-notifications`, `calendar-sync`, plus those of bundles such as `auto-validate`). Called with `php scripts/cron.php <task>` or `/cron/run/<task>?token=…`: see [Scheduled Tasks](Scheduled-Tasks). A failed or stale automatic backup (more than 2 days) raises a system alert for the Owners ([Notifications](Notifications)).

---
See also: [Releasing a Version](Releasing-a-Version), [Database Strategy](Database-Strategy)
