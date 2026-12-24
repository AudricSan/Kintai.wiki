# Bundle Data and Views

🌐 **English** · [Français](Donnees-et-vues-d-un-bundle) · [日本語](バンドルのデータとビュー)

**Who:** bundle authors. Tables, readable URLs, CSS and JavaScript files, and translations.

## Database migrations

A bundle can own its own table(s) — a dedicated PR against Kintai's own repository is **not** required just to create a schema anymore. Drop an optional `database/migrations/` directory at your bundle's root (a sibling of `src/`, same rule as `Views/`/`routes.php`), containing files in the **exact same format** as Kintai's own Core migrations (`database/migrations/php/*.php`):

```php
<?php

declare(strict_types=1);

namespace kintai\Database\Migrations;

use kintai\Contract\Database\Migration;
use Illuminate\Database\Schema\Blueprint;

return new class($this->capsule) extends Migration {
    public function up(): void
    {
        if ($this->schema()->hasTable('your_bundle_table')) {
            return;
        }
        $this->schema()->create('your_bundle_table', function (Blueprint $table) {
            $table->increments('id');
            // ...
        });
    }

    public function down(): void
    {
        $this->schema()->dropIfExists('your_bundle_table');
    }
};
```

Name files `YYYY_MM_DD_NNNNNN_description.php` — alphabetical sort is execution order, exactly like Core migrations. Always guard `up()` with `hasTable()`/`hasColumn()` (as above): migrations must be idempotent, since they can be replayed by a manual re-sync (see below). Always go through `$this->schema()`: it gives your tables the same portable schema as the Core's under SQLite and MySQL (signed primary keys matching the `integer()` columns that reference them). A default value on a `text()` column must use `$this->textDefault('…')` — MySQL refuses a plain literal there.

**When they run**: automatically, right after your bundle's files land on disk during install or update from `/admin/bundles/market` (`BundleInstallerService::activate()`) — before the bundle is marked active, so a failing migration aborts the whole install/update rather than activating a bundle with an incomplete schema. They can also be re-synced manually, for every installed bundle at once, with `php scripts/db-migrate.php` (`--dry-run` previews what's pending, same flag as for Core migrations).

**Tracking**: applied bundle migrations are recorded in a `bundle_migrations` table (`bundle_slug` + `migration` name, unique together) — separate from Core's own `migrations` table, so two different bundles can never collide on a migration file name, and so `BundleMigrationRunner::forgetBundle()` can clear just your bundle's tracking rows on uninstall. Business tables themselves are **not** dropped on uninstall (see [Publishing a Bundle](Publishing-a-Bundle)) — only the tracking rows are, so a later reinstall replays your `up()` methods cleanly (their `hasTable()` guards make that a no-op if the tables are still there).

Your repository interface, Eloquent model and tables live in your bundle's own namespace, like every official bundle's.

## Readable URLs: typed route parameters

Core's web routes no longer show database ids for stores and employees (`/admin/stores/所沢東町店/edit`, `/admin/users/057/edit`, see [Architecture](Architecture), "Readable URLs"). Your bundle gets the same thing by typing its route parameters — nothing to register:

```php
// routes.php
$r->get('/stores/{id:store}/photos',               [StorePhotoController::class, 'index'], name: 'store_photos.index', permission: 'photos.view');
$r->get('/stores/{id:store}/reports/{uid:employee}', [ReportController::class, 'show'],    name: 'reports.show',       permission: 'reports.view');
```

- **Your controllers don't change:** `$request->param('id')` still returns the numeric id. The segment is resolved before `PermissionMiddleware`, so `store_param` rules and `assertStoreAccess()` keep working unchanged.
- **Generate links with `route_url()`, passing the id** (`route_url('store_photos.index', ['id' => $storeId])`): it emits the readable, encoded segment. For a URL you build by hand, use `store_segment($storeId)` / `employee_segment($userId)` instead of the raw id — never the employee's name.
- **Old links keep working:** a numeric id is resolved and a GET is redirected `301` to the readable URL (a POST is served as is), so bookmarks, e-mails and notifications sent before your bundle migrated are not broken.
- **Only type what designates a store or an employee.** A report, a photo or a membership id stays a plain `{id}`.
- **Requires a Core that ships typed route parameters** (see its CHANGELOG): require a `kintai_contract` that such a Core provides, since an older Core would read `{id:store}` as a literal segment.

## Assets

If your bundle needs its own CSS or JS, don't ask for it to be added to Kintai's own `public/assets/` — that was the situation for every bundle before this mechanism existed, and it defeated the entire point of distributing bundles as separate repositories (a CSS tweak meant a Core PR). Ship it yourself, from your own `public/` directory (a sibling of `src/`, `Views/`, `routes.php` — same rule as everything else in the required layout (see [Bundle Structure](Bundle-Structure))):

```
your-bundle/
  public/
    css/your-bundle.css
    js/your-bundle.js
```

Register it in `register()`, exactly like `loadViewsFrom()`/`loadRoutesFrom()`:

```php
public function register(): void
{
    $this->loadViewsFrom($this->getPath() . '/Views', 'your-namespace');
    $this->loadRoutesFrom($this->getPath() . '/routes.php');
    $this->loadAssetsFrom('public');
}
```

From any of your bundle's views, reference the file through the `bundle_asset()` helper — never a hardcoded path, since the actual filesystem location depends on which version is currently installed:

```php
<?php if ($css = bundle_asset('your-slug', 'css/your-bundle.css')): ?>
<link rel="stylesheet" href="<?= $css ?>">
<?php endif; ?>
```

`bundle_asset()` returns `null` (never throws) when your bundle isn't active — always guard the `<link>`/`<script>` with an `if`, as above, rather than assuming it always resolves. The URL it builds (`GET /bundle-assets/{slug}/{path}?v={version}-{mtime}`) is served by a dedicated, unauthenticated route (`BundleAssetController`) — these are public static files, not gated behind `AuthMiddleware`/`PermissionMiddleware` like your bundle's own pages — confined to your declared `public/` directory and limited to a fixed extension whitelist (`css`, `js`, `svg`, `png`, `webp`). Anything outside that whitelist, or any attempt to traverse above your `public/` directory, is rejected (`403`); a request for a bundle that's inactive, or one that never called `loadAssetsFrom()`, is a plain `404`.

If a view needs the file's **contents** directly rather than a URL — the common case being a PDF export that inlines its stylesheet via `file_get_contents()` — use `bundle_asset_path()` instead, which resolves to the same file's absolute filesystem path (again `null` if inactive):

```php
$css = file_get_contents(bundle_asset_path('your-slug', 'css/pdf-your-bundle.css') ?? '');
```

## Translations: your keys, the Core's keys, overrides (contract 1.25)

- Your own keys carry your slug as a prefix (`daily-report` → `daily_report_title`), plus the reserved conventions
  `bundle_{slug}`, `bundle_{slug}_desc`, `notif_{type}`, `audit_{action}` and `cron_job_{name}`. Provide all three languages
  (`fr`, `en`, `ja`) with the same `:name` parameters.
- You may use the Core keys listed in `src/Contract/translation-keys.php` (`save`, `cancel`, `delete`, month names…) without
  redefining them. Any other Core key is internal.
- To change the wording of a Core key, declare it in `lang/overrides/{locale}.json` (same `:name` parameters). Redefining a
  Core key in `lang/{locale}.json` without declaring it is a collision: reported by `TranslationContractChecker`, ignored by the
  Core in strict mode. The Owner's own edits (Languages screen) win over your override, which wins over the Core.
- `TranslationContractChecker::violations($bundleDir, $slug, $coreLangDir)` returns the violations by rule (`parity`,
  `placeholders`, `prefix`, `collisions`, `overrides`, `unknown`): call it from a test of your bundle.

---
See also: [Bundle Security](Bundle-Security), [Testing a Bundle](Testing-a-Bundle)
