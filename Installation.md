# Installation

🌐 **English** · [Français](fr/Installation) · [日本語](ja/インストール)

**Who:** whoever hosts Kintai. Two ways to install, with the same result: the **web installer** (point-and-click) or the **command-line provisioner** (scripted).

## Before you start

You need a web server (Apache or Nginx, or XAMPP on a workstation) serving the `public/` folder, and:

| Requirement | Detail |
|---|---|
| PHP | 8.3 or newer |
| Required extensions | `pdo`, `mbstring`, and at least one database driver: `pdo_sqlite` or `pdo_mysql` |
| Recommended extensions | `openssl`, `zip`, `curl`, `gd` — without them the installer still works, but some features degrade (bundle download, push, image upload) |
| Writable folders | `config/`, `storage/`, and the `.env` file (or the project root so it can be created) |
| Database | SQLite (nothing to set up) or MySQL / MariaDB |

The release archive already contains the `vendor/` folder. Composer is only needed when you install from the Git repository: run `composer install` first.

The installer checks all of this when it opens. It lists each point with a tick or a cross; a blocking cross ("Missing requirements: installation is not possible") disables the install button until you fix it.

## Web installer

1. Open `https://your-site.example/install.php`. If Kintai is already installed you are sent to the home page instead — the installer never runs twice.
2. Choose the **language** of the instance. It becomes the default language for everybody until they pick their own. Changing it only redisplays the page.
3. Fill in the **Owner account**: first name, last name, e-mail, password (8 characters minimum) and its confirmation. The Owner has every permission.
4. Choose the **database**:
   - **SQLite** — nothing else to fill in; the file is created in `storage/app/`.
   - **MySQL / MariaDB** — host, port, database name (letters, digits, `_` and `$`, 64 characters max), user and password. The database is created if it does not exist.
5. Optionally tick **Add demo data** (2 stores, 6 accounts, 2 weeks of schedule). The accounts are listed at the end of the installation, all with the same publicly known password shown on the page. For trying Kintai only — never on a real instance.
6. Click **Install Kintai**.

What happens next, in this order: the language is saved in `.env`; the database is prepared; `config/database.local.php` is written; every migration runs; demo data is added if requested; the Owner is created; the public address of the site is recorded (it is used in e-mail links); the installation marker `storage/installed.lock` is written.

If anything fails, the installer **undoes everything it wrote** and shows an explained error; the technical detail goes to `storage/logs/error.log`. You can fix the cause and retry. A SQLite file that already contains tables is refused rather than overwritten.

On success you are signed in as the Owner and redirected to the [Setup Wizard](Setup-Wizard) after a few seconds (immediately available through the link when demo accounts are shown).

## Command-line provisioner

For scripted or headless installs (and for provisioning a tenant, see [Multi-Tenancy](Multi-Tenancy)):

```bash
php scripts/provision.php \
    --admin-email=admin@example.com \
    --admin-password='a-long-password' \
    [--admin-first-name=Admin] [--admin-last-name=Owner] \
    [--app-url=https://kintai.example.com] \
    [--locale=en|fr|ja] \
    [--db-driver=sqlite|mysql] \
    [--db-host=127.0.0.1] [--db-port=3306] [--db-name=kintai] \
    [--db-user=root] [--db-pass=] [--db-prefix=kt_] \
    [--seed] [--force]
```

- `--admin-email` and `--admin-password` are required; the password follows the same 8-character rule.
- Every option can also come from an environment variable (`ADMIN_EMAIL`, `ADMIN_PASSWORD`, `APP_URL`, `APP_LOCALE`, `DB_DRIVER`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`, `DB_PREFIX`…).
- `--seed` adds the demo data; `--force` allows running over an existing installation marker.

## After installing

1. Complete the [Setup Wizard](Setup-Wizard) (organisation, first store, e-mail, notifications, backups, license, bundles).
2. Put the [scheduled tasks](Scheduled-Tasks) in place.
3. Configure [e-mail and push](Email-and-Push-Setup).
4. Change the default `0000` password of any account you create from the staff list — Kintai reminds people until they do.

## Applying migrations by hand

After copying new files yourself (the in-app [update](Backups-and-Updates) does it for you):

```bash
php scripts/db-migrate.php --dry-run   # lists pending Core and bundle migrations, changes nothing
php scripts/db-migrate.php             # applies them
```

## What the installation leaves on disk

| Path | Content | In Git? |
|---|---|---|
| `config/database.local.php` | database driver and credentials | no |
| `.env` | at least the instance language (`APP_LOCALE`) | no |
| `storage/app/database.sqlite` | the database (SQLite only) | no |
| `storage/installed.lock` | installation marker | no |

See [Deployment](Deployment) for configuration files and environment variables, and [Troubleshooting](Troubleshooting) if something fails.
