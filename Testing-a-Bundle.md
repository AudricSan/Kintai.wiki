# Testing a Bundle

🌐 **English** · [Français](Tester-un-bundle) · [日本語](バンドルのテスト)

**Who:** bundle authors. How to run your bundle in a real Kintai, test it, and find out why it doesn't work.

## Try it in Kintai: `dev-bundle.php`

Run these from the Kintai folder, with the path of your bundle:

| Command | Effect |
|---|---|
| `php scripts/dev-bundle.php ../kintai-bundle-my-feature` | Installs or updates the bundle, then enables it |
| `… --watch` | Does it again each time you save a file |
| `… --fresh` | First deletes the bundle's tables **and their data**, then recreates them |

It copies your folder into `storage/bundles/` with the same installer as the catalog: the manifest is checked, migrations run, and on the first install the Manager role receives your permissions. Always edit your own folder, never the copy.

**Migrations.** A migration runs once. `--watch` therefore pauses when a file in `database/migrations` changes, so that a half-written migration doesn't run. When it is ready, stop with Ctrl+C and start again. If the migration you edited had already run, add `--fresh`.

**New permissions.** They are granted to managers on the first install only. After adding one, tick it on the **Roles** page, or test as Owner.

## Run the tests

From your bundle's folder:

```bash
php ../Kintai/vendor/bin/phpunit
```

Your tests use Kintai's real classes, not copies, and Kintai's PHPUnit: the bundle has nothing to install. `tests/bootstrap.php` looks for Kintai in the `KINTAI_PATH` environment variable, then in the `.kintai-path` file written by the generator, then in a neighbouring `Kintai` folder.

`tests/ContractTest.php` is generated for you. It checks that:

- the manifest is valid and agrees with your entry class;
- you only use classes and functions of the contract;
- every route is protected;
- your translation keys exist in the three languages, with your prefix.

A route that must be open without signing in has to be listed by name: `RouteProtectionChecker::violations($file, ['my_feature.public'])`.

For your own tests, start from the example's: [a repository on an in-memory database](https://github.com/AudricSan/Kintai/blob/develop/examples/kintai-bundle-coffee-fund/tests/Repositories/DatabaseContributionRepositoryTest.php) and [a controller](https://github.com/AudricSan/Kintai/blob/develop/examples/kintai-bundle-coffee-fund/tests/Controllers/CoffeeFundControllerTest.php).

On GitHub, the generated `.github/workflows/tests.yml` runs these tests on each push to `main` and each pull request. It also looks for inline scripts and styles in your views.

## It doesn't work

| What you see | Likely cause |
|---|---|
| The bundle isn't in the menu | It is not enabled in `/admin/bundles`, or your account doesn't have the permission of the menu entry's route |
| "the plan's bundle limit is reached" | The free plan allows 4 active bundles. Set `LICENSE_BYPASS=true` in your development `.env` |
| `/admin/bundles` says it is incompatible | `kintai_contract` in `bundle.json` asks for a newer contract than your Kintai provides |
| A button does nothing, no error | An `onclick` blocked by the browser: see [Bundle Security](Bundle-Security) |
| Colors or widths are ignored | A `style="…"` attribute: use your CSS file or `style_class()` |
| Submitting the form sends you to the sign-in page ("session expired") | `csrf_field()` is missing from the form |
| A translation shows its key | The key is missing from `lang/`. `ContractTest` lists the missing ones |
| A manager sees no store, or every store | `managed_store_ids` is misread: see [Bundle Security](Bundle-Security) |
| Error 500 | Read `storage/logs/error.log` in the Kintai folder |

If your bundle stops Kintai from starting at all, fix the file and run `dev-bundle.php` again: it doesn't load the broken copy.

---
See also: [Bundle Security](Bundle-Security), [Troubleshooting](Troubleshooting)
