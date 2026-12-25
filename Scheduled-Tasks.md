# Scheduled Tasks

🌐 **English** · [Français](Taches-planifiees) · [日本語](定期タスク)

**Who:** the person who hosts Kintai. Some features only work "on time" if a scheduler calls Kintai regularly; the others still work, just less promptly.

## Available tasks

| Task | What it does | Suggested schedule |
|---|---|---|
| `backup` | automatic backup (also retention) | daily, e.g. `0 3 * * *` |
| `backup-download` | serves the latest backup to your PC's `fetch-backup.ps1` script (off-server copy); **HTTP only, with a token created for this task** (`--job=backup-download`), never a "all tasks" token | called by the PC script, daily |
| `log-purge` | removes old activity-log entries | daily |
| `license-check` | revalidates the license | daily |
| `notification-purge` | deletes read notifications past the retention delay and dead push subscriptions | daily |
| `system-notifications` | alerts Owners (update, migrations, backup, channels, quota) | every hour |
| `calendar-sync` | pushes shift changes to linked Google calendars (queue + reconciliation, retries with back-off) | **every minute** |
| `auto-validate` | *daily-report bundle*: automatic validation of daily reports | hourly |
| `photo-retention` | *store-photos bundle*: archives then deletes old photo submissions | daily |
| `resignation-deactivate` | *resignation-report bundle*: deactivates accounts on their resignation date | daily |
| `planning-check-escalate` | *planning-check bundle*: warns approvers at the deadline | every 5 minutes |

Bundles can add tasks; the list on your instance is what `php scripts/cron.php` prints. Names of Core tasks are reserved.

## With SSH access (crontab)

```bash
* * * * * php /var/www/kintai/scripts/cron.php calendar-sync >> /var/log/kintai-cron.log 2>&1
0 3 * * * php /var/www/kintai/scripts/cron.php backup        >> /var/log/kintai-cron.log 2>&1
```

`php scripts/cron.php` alone lists the tasks; extra parameters are passed as `--key=value`. The exit code is 0 on success. The script needs no token. The setup assistant ([Setup Wizard](Setup-Wizard)) prints these lines ready to copy for your path.

## Shared hosting (no SSH)

Ask the host's scheduler to call a URL with a cron token:

```
https://your-site.example/cron/run/<task>?token=YOUR_TOKEN
```

Create a token with `php scripts/create-cron-token.php --job=<task>` (or from the administration pages). Tokens are scoped to a task and can expire; the token travels in the URL, so use HTTPS.

## What if nothing is scheduled?

Kintai still works. Without `calendar-sync` the Google calendars are not updated; without `system-notifications` Owners get the alerts at their next navigation (at most once an hour); without `planning-check-escalate` the late alert fires on the first page loaded after the deadline.

---
See also: [Installation](Installation), [Backups and Updates](Backups-and-Updates), [Troubleshooting](Troubleshooting)
