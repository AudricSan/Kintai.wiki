# Setup Wizard

🌐 **English** · [Français](fr/Assistant-d-installation) · [日本語](ja/セットアップアシスタント)

**Who:** the Owner, right after the [web installer](Installation). **Where:** `/admin/setup`. Until it is finished or skipped, a **"Finish setup"** banner stays visible.

The wizard walks through eight steps. Each can be done, **skipped** or revisited from the progress bar.

1. **Organisation** — company name, support e-mail, public address of the instance (needed for links in e-mails and for [Google Calendar](Calendars-and-iCal)).
2. **First store** — name, time zone, address.
3. **E-mail** — `mail()` or SMTP; the settings are written to the environment file and a **test e-mail is sent before saving**.
4. **Notifications** — state of each channel and a test notification ([Notifications](Notifications)).
5. **Operations** — automatic backup, update channel (alpha / beta / main) and the **cron commands ready to copy** ([Scheduled Tasks](Scheduled-Tasks)).
6. **Bundles** — a short questionnaire in business language ("Do your employees clock their hours?"…) recommends bundles; a guided selection (cards grouped by theme with icon, description and benefit, instant search, recommended ones pre-ticked, prerequisites ticked for you) lets you adjust. The full list stays available.
7. **License** — optional. Without one, the **free plan allows 4 active bundles**.
8. **Summary.**

## Bundles beyond the free plan

Choosing more bundles than the plan allows is not refused: the first ones (in the questionnaire's priority order) are installed, a message explains why a license is needed, and the others are remembered as **"waiting for a license"** and installed automatically, in order, as soon as a license is activated — from the wizard or from the License page. A bundle that cannot be installed (no Internet, incompatible version) never blocks the setup; it is listed so you can retry from the [catalogue](Bundles).

A fresh install starts with **no active bundle** (not all of them); `scripts/provision.php` does the same.

---
See also: [Installation](Installation), [Bundles](Bundles), [Bundles Catalog](Bundles-Catalog)
