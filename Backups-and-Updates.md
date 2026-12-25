# Backups and Updates

🌐 **English** · [Français](Sauvegardes-et-mises-a-jour) · [日本語](バックアップとアップデート)

**Who:** the Owner. **Where:** **System › Settings**, tabs **Backups** and **Updates**.

## Backups

### What a backup contains

A backup is one `.zip` file in `storage/backups/` with:

- the **database** (the SQLite file, or a SQL export for MySQL);
- every **uploaded file** (`storage/uploads/`: photos, documents…);
- a small note file with the date, your comment and the database type.

It does **not** contain the program files, your `.env`, `config/database.local.php`, or the bundles installed under `storage/bundles/`. Keep those separately (see [Deployment](Deployment)).

### Create, download, delete

- **Create a backup** — optionally type a note first. The list shows file, date, size, note.
- **Download** a file to keep a copy off the server. Do this regularly: a backup stored only on the same server does not protect you from losing the server.
- **Delete** one file, or **delete all**.

### Automatic backups

Tick **Automatic backup (cron)** and choose **Max backups to keep** (`0` = unlimited; the oldest are removed automatically). Backups are made by the `backup` [scheduled task](Scheduled-Tasks), so that task must be scheduled. If the last automatic backup failed or is more than two days old, the Owners receive a system [notification](Notifications).

The retention limit only concerns files named `backup_…`. The "code before update" archives created during updates (below) are never removed automatically — delete them from time to time, they can be large.

**Low storage banner.** When the server's free disk space falls under 1 GB or under 10 % of the disk, a banner at the top of every page tells the **Owner only** that storage is running low: free space, total, the space taken by backups, and a **Manage backups** link. It disappears by itself once space is freed, and only informs — nothing is deleted. Download the backups you want to keep, then delete the old ones, in particular the "code before update" archives.

### Off-server copy

Backups stay on the same server as Kintai: if the server is lost, so are they. To keep a copy elsewhere without storing any third-party storage secret on the server, a script on **your Windows PC** downloads the latest backup every day.

1. On the server, create a token reserved for this task: `php scripts/create-cron-token.php --user-id=1 --job=backup-download`. A token made for "all tasks" (such as one kept at an external scheduler) is **refused** by this task.
2. On your PC, store the token in a user environment variable (never in a script or a file): `[Environment]::SetEnvironmentVariable('KINTAI_BACKUP_TOKEN', '<token>', 'User')`.
3. Schedule `scripts/fetch-backup.ps1 -Url https://your-site -Destination D:\KintaiBackups [-Keep 14]` once a day (the script header gives a `Register-ScheduledTask` example). It works with Windows PowerShell 5.1 and PowerShell 7.

The script sends the token in an `Authorization: Bearer` header, downloads only when there is something new, checks that the file is a readable archive, then keeps the `-Keep` newest copies. The **Backups** page shows the date of the last off-server copy; once a first copy has been made, the Owners receive a system [notification](Notifications) if none has been fetched for more than two days.

The ZIP contains personal data (database and uploads): keep the destination folder private. To **restore** a copy from your PC, put it back in `storage/backups/` (FTP on shared hosting), then use **Restore** on the page.

### Restore

Click **Restore** on a file and confirm. Restoring **overwrites the current database and uploads**; Kintai first makes a new backup marked `[auto]` so you can go back.

### Reset the application

At the bottom of the Backups tab, **Application reset** wipes data. A full backup is always created and offered for download first. Two levels:

- **Reset data** — empties the business data. You choose what to keep: *Stores, teams and related settings*, *Shift types and hourly rates*, *Display preferences*.
- **Full reset (factory)** — also deletes your account and the installation; you go through the [web installer](Installation) again.

Use these on a test instance only.

## Updates

**Where:** tab **Updates**. Kintai updates itself from GitHub Releases; nothing to download by hand.

### Update channel

**Update channel** decides which versions are offered:

| Channel | For |
|---|---|
| **Release** | Stable versions — use this in production |
| **Beta** | Features being finalised |
| **Alpha** | Newest changes, may break |

Switching channel asks for confirmation. Details on how versions are numbered: [Releasing a Version](Releasing-a-Version).

### Updating

The tab shows your **current version**, the **latest available version** with its release notes ("View more" opens the full notes), and any **pending migrations**.

1. Click **Update now** and confirm.
2. Kintai turns **maintenance mode** on, makes a full backup (database, files, code), downloads the release archive and **verifies it** (SHA-256 checksum, and that it matches the tag and commit published on GitHub — a release that fails is refused), replaces the program files and the bundled libraries (`vendor/`; Kintai never runs Composer on your server), runs the database migrations and turns maintenance mode off again. A progress bar shows each step.
3. Your `.env`, `config/database.local.php`, `storage/` (database, uploads, backups, bundles) and `vendor/` are **never touched**; files that disappeared from the release are removed. Language files in `lang/` come from the release, so re-apply custom translation edits afterwards.
4. If **bundles are incompatible** with the new version, the tab lists them so you can update them from the [catalog](Bundles).

If new migrations are pending after you copied files yourself, the tab offers **Run migrations**; the same is possible from the command line, see [Installation](Installation#applying-migrations-by-hand).

### If an update fails

Maintenance mode is released, the error is shown and written to the [activity log](Activity-Log-and-Settings). Restore the backup made just before (Backups tab) or the "code before update" archive if the program files are damaged, then retry. See [Troubleshooting](Troubleshooting).

---
See also: [Scheduled Tasks](Scheduled-Tasks), [Releasing a Version](Releasing-a-Version), [Database Strategy](Database-Strategy)
