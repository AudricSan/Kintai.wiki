# Troubleshooting

🌐 **English** · [Français](Depannage) · [日本語](トラブルシューティング)

**Who:** whoever hosts Kintai. Always start with the logs: `storage/logs/error.log` and the activity log page.

| Symptom | Likely cause | What to do |
|---|---|---|
| White page / HTTP 500 | PHP error, missing extension, unwritable folder | read `storage/logs/error.log`; check PHP 8.3+, extensions `pdo_sqlite`/`pdo_mysql`, `mbstring`, `gd`, `intl`, `curl`, `openssl`; make `storage/` writable |
| Installer says it is already installed | `storage/installed.lock` exists | expected; to reinstall remove the lock and `config/database.local.php` **only on a disposable instance** |
| New feature missing after an update | migrations not applied | run `php scripts/db-migrate.php`; the update page does it automatically |
| Styles or scripts look stale | browser/service-worker cache | hard-reload once; the app renews its cache at each release |
| E-mails not received | SMTP settings, no public URL, spam | [E-mail and Push Setup](Email-and-Push-Setup); Settings › Notifications shows the channel state; send the test |
| Browser push never arrives | not HTTPS, extension missing, permission refused, iPhone outside installed app | same page; regenerate VAPID keys as a last resort |
| Google Calendar not updating | `calendar-sync` not scheduled, token revoked, project in "Testing" | [Calendars](Calendars-and-iCal); check the profile tab's last sync and error |
| "Invalid client" when testing Google | wrong client ID/secret | copy them again from the Google Cloud console |
| Scheduled task does nothing | wrong path/PHP binary, missing token | run `php scripts/cron.php <task>` by hand and read the output ([Scheduled Tasks](Scheduled-Tasks)) |
| Bundle will not install | no Internet from the server, incompatible contract, plan limit | the market shows the sentence explaining it; update the Core or get a license |
| Bundle listed as "quarantined" in Admin › Bundles | the bundle caused a PHP fatal error while loading (for instance a missing abstract method), so Kintai set it aside instead of failing on every request | install a fixed version of the bundle: the quarantine only applies to the version that failed. Last resort: remove the bundle from `storage/bundles/installed.json` |
| 403 on a page you should see | role not assigned | see [Roles and Permissions](Roles-and-Permissions) (an Owner needs a role assignment, not only the admin flag) |
| Cannot upload images | `upload_max_filesize`, `gd` missing | raise PHP limits; enable `gd` |

Still stuck? Open an issue on GitHub with the log excerpt and your Kintai version (Settings › Update).
