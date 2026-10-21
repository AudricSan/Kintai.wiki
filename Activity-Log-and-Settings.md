# Activity Log and Settings

🌐 **English** · [Français](fr/Activity-Log-and-Settings) · [日本語](ja/Activity-Log-and-Settings)

## Activity Log

`ActivityEntry` model (table `activity_log`), viewed at `/admin/activity` — filterable by level, channel, action, resource type, user, store, date range, and free text, paginated 100/page. A separate tab tails the raw `storage/logs/error.log` file directly (distinct from the DB-backed activity log).

Logged actions span nearly every write operation in the app: daily reports, HR reports, messages, feedback, store photos, language/translation edits, iCal token regeneration, PDF/iCal exports, Excel shift imports, owner settings changes, and more.

## App Settings

Despite the underlying model being named `AppSetting` (a generic string-keyed key/value table), the actual admin page is **Owner Settings** (`/admin/owner-settings`, `is_admin`-gated). Configurable today: `app_subtitle` (company name shown under the "Kintai" branding), `app_login_notice` (message on the login page), `app_support_email`, `backup_max_keep` (0–365), `backup_auto_enabled`. The same key-value store also backs feature-specific settings elsewhere (e.g. `photo_retention_days`/`photo_cleanup_delay` for [store photos](iCal-and-Store-Photos#store-photos)).

## Languages / translations

`/admin/languages` (`is_admin`-gated) manages the list of configured languages (add/set default/toggle active/delete — you can't deactivate or delete the current default, nor delete the last active language).

Actual **translation editing is JSON-file based**, not a database table: `JsonTranslationRepository` reads/writes `lang/{locale}.json` (plus `lang/languages.json` for the language list), pretty-printed with sorted keys. The "edit" page paginates/searches translation keys for a language and lets you upsert or delete a single key via AJAX (validated against `^[a-z0-9_.]+$`).

## Feature Flags and Bundles

Bundles are auto-discovered (`BundleDiscoveryService` scans `src/Bundles/*/` — no config file lists them by hand). Whether a discovered bundle actually loads is a separate question, decided by `FeatureManager`: at boot, `LicenseServiceProvider` loads `enabled_features` into it, falling back to `config/license.php`'s `enabled_features` array when nothing is set for the instance, and `BundleServiceProvider` only mounts a bundle's routes/services if its feature key is enabled there.

**Owners toggle bundles in-app at `/admin/bundles`** (`BundleSettingsController`), stored per-instance in `app_settings.enabled_bundles` — no config-file edit or restart needed for a normal (official) bundle. `config/official-bundles.php` lists the bundle slugs actually maintained by the Kintai project; anything discovered but absent from that list shows up on `/admin/bundles` flagged as third-party, with a warning that it isn't maintained by the main project. This is a different, coarser-grained switch than the [per-store feature toggles](Managing-Stores#store-settings-separate-tables-same-form), which let one store disable a feature (e.g. "messages") even while its bundle is globally enabled.

---
See also: [Architecture](Architecture#modular-bundles), [Security Overview](Security-Overview)
