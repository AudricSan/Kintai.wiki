# Bundles

🌐 **English** · [Français](Modules-bundles) · [日本語](バンドル)

**Who:** the Owner. Kintai's Core covers shifts, users and stores plus the infrastructure (sign-in, languages, notifications, settings, scheduled tasks). Everything else — time clock, leave, swaps, reports, messaging… — is a **bundle**: an optional module with its own code, tables and screens, installed and enabled per instance. See the [catalogue](Bundles-Catalog).

## Market, install, enable

- **Bundle catalog** (**Settings › Bundles › Bundle catalog**): lists the installable bundles from the registries you have (**Bundle registries** tab: add or remove a source). *Install* downloads the tagged GitHub release of the bundle, verifies it (the registry pins the exact commit) and activates it. Kintai never runs `git` for this, so it works on shared hosting. Official bundles (maintained by the Kintai project) are marked; any other is flagged **third-party**.
- **Bundles tab** (**Settings › Bundles**): turn each installed bundle on or off, per instance. Turning one off hides everything it brings — menu entries, widgets, notifications, and the data the Core read through it (without `timeoff`, planning no longer warns about leave) — but its tables and data stay in the database.
- **Updates**: the market shows newer versions; the update channel (alpha / beta / main) decides which ones are offered. A bundle declares the contract versions it needs (`kintai_contract` in `bundle.json`) and is refused if the Core is older.

## Plan and license

Without a license the instance is on the **free plan**: **1 active store, 15 active employees and 4 active bundles at the same time**. A license raises these limits — each license carries its own numbers, a dimension it does not mention being unlimited: enter the key in **Settings › License**, which also shows your plan, expiry date and current usage. The `license-check` [task](Scheduled-Tasks) revalidates it regularly, with a grace period if the license server is unreachable. Bundles chosen beyond the plan during setup wait for a license ([Setup Wizard](Setup-Wizard)).

## Permissions

A bundle declares its own permissions; they appear in [Roles and Permissions](Roles-and-Permissions) as soon as it is enabled. Disabled bundles' permissions disappear from the matrix.

## Writing your own

See [Creating a Bundle](Creating-a-Bundle) and the [Bundle Contract](Bundle-Contract).

---
See also: [Bundles Catalog](Bundles-Catalog), [Backups and Updates](Backups-and-Updates)
