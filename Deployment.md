# Deployment

🌐 **English** · [Français](fr/Deploiement) · [日本語](ja/デプロイ)

**Who:** whoever hosts Kintai. This page lists what you can configure and where. Most people only touch `.env`.

## Web server

Point the document root at `public/`. Everything else (`src/`, `config/`, `storage/`, `vendor/`) must not be reachable from the Internet. The root `.htaccess` and `public/.htaccess` already handle Apache rewriting; for Nginx, send every request that is not a real file to `public/index.php`.

Use **HTTPS** in production: browser push, the installable app and Google Calendar need it, and the session cookie becomes `Secure` automatically on HTTPS requests.

## Configuration files

| File | Controls | Edited by |
|---|---|---|
| `.env` | everything environment-specific (see below) | you |
| `config/database.local.php` | live database driver and credentials, written by the installer | the installer — never commit it |
| `config/database.php` | default connections (`sqlite` in `storage/app/database.sqlite`, `mysql` from `.env`) | developers |
| `config/app.php` | name, debug flag, time zone, default language, public URL, version | `.env` for all but the version |
| `config/session.php` | session cookie name, lifetime (2 h by default), flags | `.env` |
| `config/mail.php` | mail driver and SMTP settings | `.env` |
| `config/push.php` | mobile push (Firebase Cloud Messaging) | `.env` |
| `config/license.php` | bundles enabled by default until the Owner chooses in **Bundles** | developers |
| `config/official-bundles.php` | slugs of the bundles maintained by the Kintai project | developers |
| `config/middleware.php`, `config/routes.php` | request pipeline and route table | developers |

The Core version lives in `config/app.php` and is rewritten by the self-update; do not edit it.

## Environment variables (`.env`)

Copy `.env.example` to `.env`. The installer creates the file if it is missing.

| Group | Variables |
|---|---|
| Application | `APP_NAME`, `APP_ENV`, `APP_DEBUG` (keep `false` in production), `APP_URL` (public address; wins over the one saved in the settings), `APP_TIMEZONE` (default `Asia/Tokyo`), `APP_LOCALE` (default language) |
| E-mail | `MAIL_DRIVER` (`smtp` or `native`), `MAIL_FROM_ADDRESS`, `MAIL_FROM_NAME`, `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD`, `MAIL_ENCRYPTION` — see [E-mail and Push Setup](Email-and-Push-Setup) |
| Database | `DB_DRIVER` (`sqlite`/`mysql`), `DB_CONNECTION`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`, `DB_CHARSET`, `DB_COLLATION`, `DB_PREFIX` |
| Session | `SESSION_NAME`, `SESSION_LIFETIME` (seconds), `SESSION_SECURE`, `SESSION_HTTPONLY`, `SESSION_SAMESITE` |
| Mobile push | `PUSH_FCM_ENABLED`, `PUSH_FCM_PROJECT_ID`, `PUSH_FCM_CREDENTIALS_PATH` (a file inside `storage/`) |
| Updates | `GITHUB_UPDATE_REPO` (default `AudricSan/Kintai`), `GITHUB_UPDATE_TOKEN` (only for a private repository or to raise API limits), `GITHUB_ISSUES_TOKEN` |
| License server | `LICENSE_SERVER_URL`, `LICENSE_SERVER_API_KEY`, `LICENSE_SERVER_PUBLIC_KEY_B64`, `LICENSE_SERVER_CHECK_INTERVAL_HOURS`, `LICENSE_SERVER_GRACE_PERIOD_DAYS` |
| Other | `KINTAI_STORAGE_PATH` (move `storage/` outside the web tree) |

`.env` is not touched by the self-update, so your settings survive upgrades.

## Folders to protect and back up

`storage/` holds the database (SQLite), uploads, bundles, logs and backups; `config/database.local.php` and `.env` hold your credentials. Back all three up — the in-app [backups](Backups-and-Updates) cover `storage/` and the database.

## Hosting several customers

Kintai's managed offer runs **one instance and one database per customer** — see [Multi-Tenancy](Multi-Tenancy).

---
See also: [Installation](Installation), [Scheduled Tasks](Scheduled-Tasks), [Backups and Updates](Backups-and-Updates)
