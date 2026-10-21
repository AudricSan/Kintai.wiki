# Bundles

🌐 **English** · [Français](fr/Bundles) · [日本語](ja/Bundles)

**Who:** the Owner. Kintai's Core covers shifts, users and stores plus the infrastructure (sign-in, languages, notifications, settings, scheduled tasks). Everything else — time clock, leave, swaps, reports, messaging… — is a **bundle**: an optional module with its own code, tables and screens, installed and enabled per instance. See the [catalogue](Bundles-Catalog).

## Market, install, enable

- **Bundle market** (`/admin/bundles/market`): lists the installable bundles from a registry. *Install* downloads the tagged GitHub release of the bundle, verifies it (the registry pins the exact commit) and activates it. Kintai never runs `git` for this, so it works on shared hosting. Official bundles (maintained by the Kintai project) are marked; any other is flagged **third-party**.
- **Bundles page** (`/admin/bundles`): turn each installed bundle on or off, per instance. Turning one off hides everything it brings — menu entries, widgets, notifications, and the data the Core read through it (without `timeoff`, planning no longer warns about leave) — but its tables and data stay in the database.
- **Updates**: the market shows newer versions; the update channel (alpha / beta / main) decides which ones are offered. A bundle declares the contract versions it needs (`kintai_contract` in `bundle.json`) and is refused if the Core is older.

## Plan and license

The **free plan allows 4 active bundles**. A license (entered at `/admin/license`, revalidated by the `license-check` task, 14 days of grace if the server is unreachable) lifts the limit. Bundles chosen beyond the plan during setup wait for a license ([Setup Wizard](Setup-Wizard)).

## Permissions

A bundle declares its own permissions; they appear in [Roles and Permissions](Roles-and-Permissions) as soon as it is enabled. Disabled bundles' permissions disappear from the matrix.

## Writing your own

See [Creating a Bundle](Creating-a-Bundle) and the [Bundle Contract](Bundle-Contract).

---
See also: [Bundles Catalog](Bundles-Catalog), [Backups and Updates](Backups-and-Updates)
