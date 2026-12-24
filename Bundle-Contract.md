# Bundle Contract

🌐 **English** · [Français](Contrat-de-bundle) · [日本語](バンドルコントラクト)

The **contract** (`kintai\Contract`, current version **1.30.0**) is the only door between the Core and a bundle. It has its own semver version, independent of the Core's:

- **minor** = something is added (a class, an optional method, an extension point, a field with a default);
- **major** = a stable entry is removed or changed — announced in the CHANGELOG ("Bundle contract").

A bundle states what it needs in `bundle.json`: `"kintai_contract": "^1.19"`. The installer refuses it if the Core's contract is older. The machine-readable snapshot `contract.snapshot.json` (`php scripts/export-contract.php --write`) lists the class surface, global functions, translation keys and `Bundle` signatures; CI fails when it differs from the real contract.

## What a bundle can declare (extension points)

navigation, permissions, per-store features, dashboard widgets and stat cards, view variables, action links, shift form sections, profile sections, notification types, scheduled jobs, event listeners, page overlays — and the **providers** the Core reads data from: pending requests, absences, clock-ins, sales, shift swaps. The Core keeps no fallback for a bundle that declares nothing.

## What the Core announces (events)

`EmployeeCreated` (1.13), `OpenShiftClosed` (1.17), `ShiftSaved` / `ShiftDeleted` (1.28, on every shift write whatever the path).

## Rules for bundle authors

- Use only `kintai\Contract\…` classes, the declared global functions (`src/Contract/functions.php`) and the declared translation keys; a bundle's own keys carry its slug prefix.
- No inline scripts or styles (CSP with a nonce); see the guide.
- Run the generated `tests/ContractTest.php` in CI.

Full detail and examples: [Creating a Bundle](Creating-a-Bundle).

## History (minor versions)

| Version | Added |
|---|---|
| 1.30 | exportable datasets (`exportDatasets()`) |
| 1.29 | employee picker (`UserPicker`, `UserSelection`) |
| 1.28 | `ShiftSaved`, `ShiftDeleted` events |
| 1.27 | page overlays (`pageOverlays()`) |
| 1.26 | dashboard widget sizes (12-column grid) and refresh interval |
| 1.25 | translations: usable Core keys, explicit overrides, key prefix |
| 1.24 | declared global functions |
| 1.23 | enriched notification types, automatic "read" |
| 1.22 | dynamic styles without `style=""` |
| 1.21 | account anonymiser |
| 1.20 | scheduled-job labels by convention |
| 1.19 | dashboard stat cards (employee) |
| 1.18 | shift swap provider |
| 1.17 | shift form sections, `OpenShiftClosed` |
| 1.16 | Japanese PDF font |
| 1.15 | e-mail sending |
| 1.14 | sales provider |
| 1.13 | event listeners, `EmployeeCreated` |
| 1.12 | profile sections |
| 1.11 – 1.9 | attendance, absence and pending-request providers |
| 1.8 | scheduled jobs |
| 1.7 – 1.1 | notification types, action links, view variables, dashboard widgets, store features, permissions, navigation |
