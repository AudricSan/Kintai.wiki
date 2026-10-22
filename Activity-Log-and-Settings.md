# Activity Log and Settings

🌐 **English** · [Français](Journal-d-activite-et-parametres) · [日本語](活動ログと設定)

## Activity Log

**Who:** managers and Owners with the *Stores › view* permission. **Where:** menu **System › Activity Log**.

The log answers "who did what, and when". It records sign-ins (including failed ones), creation and edits of staff and stores, shifts (created, moved, deleted, imported, conflicts resolved), shift types, backups, updates, settings changes, PDF / iCal exports, and API token creation or revocation. Each line shows the date and hour, the person, the action and the item concerned; open a line to see **what changed** (old value → new value) and the technical context.

Filters apply instantly, with no button: **level**, **channel**, **action**, **user**, **store**, **date range** and free-text search. Results are paginated.

- **Export CSV** downloads the filtered lines.
- A second view shows the end of the server error file (`storage/logs/error.log`), handy when something fails. It is separate from the activity log.
- Old lines are purged automatically (see *Log retention* below; the `log-purge` [scheduled task](Scheduled-Tasks) must run).
- **Purge the log** (Owner only): a box above the filters deletes the lines older than 7, 30, 90, 180 or 365 days, or everything, after a confirmation. Disk space is given back right away, which frees space and speeds the page up. Export the CSV first if you want a copy; the purge itself is recorded in the log.

## Settings

**Who:** the Owner only. **Where:** menu **System › Settings**. Settings are organised in tabs:

| Tab | What you do there |
|---|---|
| **Settings** | Organisation identity and instance behaviour (below) |
| **Notifications** | State of each channel (e-mail, browser push, mobile push), test notification, VAPID keys — see [E-mail and Push Setup](Email-and-Push-Setup) |
| **Calendars** | Google Calendar connection for the whole instance — see [Calendars](Calendars-and-iCal) |
| **Backups** | [Backups, restore, reset](Backups-and-Updates) |
| **Updates** | [Updates and channel](Backups-and-Updates#updates) |
| **Languages** | Languages and translations (below) |
| **Bundles** | Enable bundles, catalog, registries — see [Bundles](Bundles) |
| **Roles** | See [Roles and Permissions](Roles-and-Permissions) |
| **License** | Plan and license key — see [Bundles](Bundles#plan-and-license) |

### The Settings tab

| Setting | Effect |
|---|---|
| **Company name** | Shown under "Kintai" in the sidebar and on the sign-in page |
| **Support e-mail** | Contact address shown to users |
| **Sender address and name of e-mails** | Sender of every e-mail Kintai sends (reports, notifications, password reset). Empty = the address of `config/mail.php`. With SMTP, the server must accept this address |
| **Instance language** | Default language for everyone who has not chosen their own |
| **Public URL of this instance** | Used in e-mail links and for Google Calendar. If `APP_URL` is set in `.env` it wins and the field is locked |
| **Appearance** | Mascot (mix, Kitsune or Tanuki), theme colour, dark mode (automatic or manual) |
| **Information message** | Text shown to everybody on the sign-in page; leave empty to show nothing |
| **Maintenance mode** | Blocks every page for everyone except the Owner, with your message. Kintai turns it on by itself during updates |
| **Automatic access log** | Also records every HTTP request in the activity log (channel "access") |
| **Log retention (days)** | Entries older than this are purged; `0` keeps everything |
| **API requests per minute** | Rate limit per API token (per IP without a token); `0` = no limit |

The maintenance banner at the top of the app cannot be dismissed while the mode is on.

### Languages

**Settings › Languages** lists the available languages (French, English and Japanese are built in).

- **Add** a language, **activate / deactivate** it, or **delete** it. You cannot deactivate or delete the default language, nor delete the last active one.
- **Edit translations** opens a searchable list of every text of the interface for that language; changes are saved key by key. Translations are plain files (`lang/xx.json`) that an [update](Backups-and-Updates#updates) replaces with the ones shipped in the release: keep a copy of any text you customised, and re-apply it after updating.

---
See also: [Roles and Permissions](Roles-and-Permissions), [Security Overview](Security-Overview), [Scheduled Tasks](Scheduled-Tasks)
