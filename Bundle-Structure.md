# Bundle Structure

🌐 **English** · [Français](Structure-d-un-bundle) · [日本語](バンドルの構成)

**Who:** bundle authors. The files a bundle contains, its manifest, and the Core classes and functions it may use.

## Required layout

```
your-bundle/
  bundle.json                 # manifest
  src/
    YourBundle.php            # entry class, extends kintai\Contract\Bundle
    Controllers/Web/...
    Controllers/Api/...
  database/migrations/        # tables
  Views/                      # loadViewsFrom()
  public/{css,js}/...         # loadAssetsFrom()
  lang/{en,fr,ja}.json         # optional — bundle-specific translation keys
  routes.php                  # optional — loaded via loadRoutesFrom()
  README.md
  LICENSE
```

Two things are easy to get wrong here:
- **Only your entry class (and anything under the same namespace) goes under `src/`.** `routes.php`, `Views/`, and `lang/` live at the bundle's root, as siblings of `src/` — not inside it. This mirrors `bundle.json`'s `namespace` field, which is a PSR-4 root for `src/` only.
- `Bundle::getPath()` returns the bundle's **root** (the directory containing `bundle.json`), regardless of which of the two directories your class file happens to live in — `loadRoutesFrom($this->getPath() . '/routes.php')` and `loadViewsFrom($this->getPath() . '/Views', 'your-namespace')` both resolve correctly as long as you follow the layout above.

## The stable contract: `kintai\Contract\Bundle`

Your entry class extends this abstract class — the one part of `kintai\Core\*` that follows its own semantic versioning, announced in the CHANGELOG when it changes (adding an optional method is minor; changing or removing one is a documented major change). Nothing else under `kintai\Core\` comes with that guarantee.

```php
abstract class Bundle
{
    abstract public function getName(): string;      // slug — must match bundle.json's "slug"
    abstract public function register(): void;        // wire services, routes, views

    public function getVersion(): string;              // must match bundle.json's "version"
    public function getLabel(): string;                 // shown in /admin/bundles(/market)
    public function getDescription(): string;
    public function boot(): void;                       // runs once every bundle is registered
    public function getPath(): string;                  // bundle root, see above

    protected function loadRoutesFrom(string $path): void;
    protected function loadViewsFrom(string $path, string $namespace): void;
    protected function loadAssetsFrom(string $relativeDir): void;
}
```

The entry class of the [example bundle](https://github.com/AudricSan/Kintai/tree/develop/examples/kintai-bundle-coffee-fund):

```php
<?php

declare(strict_types=1);

namespace kintai\Bundles\Installed\CoffeeFund;

use kintai\Bundles\Installed\CoffeeFund\Repositories\ContributionRepositoryInterface;
use kintai\Bundles\Installed\CoffeeFund\Repositories\DatabaseContributionRepository;
use kintai\Contract\Bundle;
use kintai\Contract\Extension\NavItem;

final class CoffeeFundBundle extends Bundle
{
    public function getName(): string
    {
        return 'coffee-fund';
    }

    public function getVersion(): string
    {
        return '0.1.0';
    }

    public function getLabel(): string
    {
        return __('bundle_coffee_fund');
    }

    public function getDescription(): string
    {
        return __('bundle_coffee_fund_desc');
    }

    public function register(): void
    {
        $this->app->container()->singleton(ContributionRepositoryInterface::class, fn() => new DatabaseContributionRepository());
        $this->loadViewsFrom($this->getPath() . '/Views', 'coffee-fund');
        $this->loadRoutesFrom($this->getPath() . '/routes.php');
        $this->loadAssetsFrom('public');
    }

    /** Menu entry. The label is one of the bundle's translation keys. */
    public function navigation(): array
    {
        return [
            new NavItem('coffee_fund', NavItem::MAIN, 'coffee_fund', 'coffee.fund.index', 'coffee.fund.index', 'clipboard', activePaths: ['/coffee-fund']),
        ];
    }

    /** Declares "coffee_fund.view" and "coffee_fund.manage", used in routes.php and listed on the Roles page. */
    public function permissions(): array
    {
        return ['coffee_fund' => ['view', 'manage']];
    }
}
```

The generator gives your bundle the namespace `kintai\Bundles\Installed\{Name}\`. Keep it.

## The `bundle.json` manifest

Required at the bundle's repository root:

```json
{
    "slug": "coffee-fund",
    "name": "Coffee fund",
    "version": "0.1.0",
    "description": "Who put money in the coffee jar, and how much is left in each store.",
    "author": { "name": "AudricSan", "url": "https://github.com/AudricSan" },
    "kintai_contract": "^1.30",
    "kintai_core": { "min": "0.3.6", "max": "999.999.999" },
    "requires_bundles": {},
    "namespace": "kintai\\Bundles\\Installed\\CoffeeFund",
    "entry_class": "kintai\\Bundles\\Installed\\CoffeeFund\\CoffeeFundBundle",
    "license": "AGPL-3.0-only",
    "homepage": "https://github.com/AudricSan/Kintai/tree/develop/examples/kintai-bundle-coffee-fund"
}
```

| Field | Required | Notes |
|---|---|---|
| `slug` | Yes | Must equal `getName()`'s return value — checked at install time, mismatched slugs are rejected before anything is written to disk. |
| `name` | Yes | Human-readable, shown in the catalog. |
| `version` | Yes | Strict semver (`X.Y.Z`), compared with `version_compare()`. Must equal `getVersion()`'s return value. |
| `namespace` | Yes | PSR-4 root for everything under `src/`. |
| `entry_class` | Yes | Fully-qualified entry class name; its file must exist under `src/` once resolved from `namespace` (checked before activation). |
| `description`, `author`, `license`, `homepage` | No | Informational only. |
| `kintai_contract` | Yes | Semver constraint on the **bundle contract** version (see [Versioned bundle contract](#versioned-bundle-contract)), e.g. `^1.19`. It is the only compatibility check: a bundle without it predates the versioned contract and is refused at install time and never loaded at boot. |
| `kintai_core.min`/`.max` | No — **informational** | Ignored by the compatibility check since the contract became mandatory (bundles published before it declared an open range and broke when the Core removed internal classes). |
| `requires_bundles` | No (defaults `{}`) | Slug → version constraint. **Informational only for now** — see Limitations. |

## Versioned bundle contract

The bundle contract has **its own version**, independent of the Core's: `kintai\Contract\Contract::VERSION`. It follows semver — a minor version only adds things (a class, an optional method, an extension point), a major version removes or changes a signature and is announced in a dedicated "Bundle contract" section of the CHANGELOG.

Declare the contract version your bundle needs in `bundle.json`:

```json
"kintai_contract": "^1.0"
```

Supported constraints (Composer rules): `^1.2` (>= 1.2.0, < 2.0.0), `~1.2` / `~1.2.3`, `>=1.0 <2.0` (space = AND), `^1.0 || ^2.0` (OR), `*`, and an exact version.

The Core checks it **twice**:

- **at install time** (market): an incompatible bundle is refused before anything is written to disk;
- **at boot**: an installed bundle that became incompatible (e.g. after a Core update that raised the contract's major version) is **not loaded**, even if enabled — the application keeps running, the event is logged (`bundle_incompatible_not_loaded`) and the Bundles page shows the reason so the Owner can install a compatible version;
- **before a Core update**: `/admin/update` reads the contract version of the offered release and lists the installed bundles it would no longer load.

`kintai_core.min`/`max` is informational only (see the manifest table above): `kintai_contract` is the only compatibility check.

## The contract surface: `kintai\Contract\…`

A bundle may only use the names below (plus its own classes). Each one is a **stable alias** of the Core class that
implements it today (`src/Contract/surface.php` is the reference list), so the Core can reorganise its own code
without breaking bundles. Import them exactly like any class — type hints, `instanceof`, `catch` and constructor
injection all work, the container resolves an alias to the binding of the class behind it.

```php
use kintai\Contract\Bundle;
use kintai\Contract\Http\Request;
use kintai\Contract\Http\Response;
use kintai\Contract\Exceptions\NotFoundException;
use kintai\Contract\Data\StoreRepositoryInterface;
```

**Stable** names are guaranteed for the whole major version of the contract. **Provisional** names are exposed for
the transition and will be replaced by a later step of the contract plan (see their description); they only go
away with a new major version.

| Name | Status | Role |
|---|---|---|
| `kintai\Contract\Bundle` | stable | Base class of every bundle (entry point). |
| `kintai\Contract\BundleManifest` | stable | Parsed bundle.json. |
| `kintai\Contract\Container` | stable | Dependency container (register your own bindings). |
| `kintai\Contract\Cron\CronJob` | stable | Scheduled job declared by `Bundle::cronJobs()` (contract 1.8). |
| `kintai\Contract\Http\Request` | stable | HTTP request. |
| `kintai\Contract\Http\Response` | stable | HTTP response. |
| `kintai\Contract\Http\Router` | stable | Route declaration (routes.php). |
| `kintai\Contract\Http\Paginator` | stable | API list pagination. |
| `kintai\Contract\Http\Middleware\AuthMiddleware` | stable | Web session required. |
| `kintai\Contract\Http\Middleware\PermissionMiddleware` | stable | Web permission required. |
| `kintai\Contract\Http\Middleware\ApiAuthMiddleware` | stable | API token required. |
| `kintai\Contract\Http\Middleware\ApiPermissionMiddleware` | stable | API permission required. |
| `kintai\Contract\Http\Concerns\HasBaseUrl` | stable | URL prefix (subfolder installs). |
| `kintai\Contract\Http\Concerns\HasAdminAccess` | **provisional** | Manager's store scope; to be replaced by CurrentUser/Gate. |
| `kintai\Contract\Http\Concerns\HasStoreFeatureCheck` | **provisional** | Per-store feature check; to be replaced by the storeFeatures extension point. |
| `kintai\Contract\Http\Concerns\HasStaffReportCrud` | **provisional** | Shared HR-report CRUD; moves into the bundles concerned. |
| `kintai\Contract\Exceptions\NotFoundException` | stable | 404. |
| `kintai\Contract\Exceptions\ForbiddenException` | stable | 403. |
| `kintai\Contract\Exceptions\ValidationException` | stable | 422 with per-field errors. |
| `kintai\Contract\Exceptions\ConflictException` | stable | 409. |
| `kintai\Contract\Auth\PermissionService` | stable | Permission and scope checks. |
| `kintai\Contract\Auth\AuthService` | **provisional** | Session user; to be replaced by CurrentUser. |
| `kintai\Contract\Auth\UserAnonymizer` | stable | Deleting an account: `anonymize($userId)` erases personal data, deactivates the account and revokes its rights and tokens, the history stays attached to "Deleted user" (contract 1.21; never call `UserRepositoryInterface::delete()` for that). |
| `kintai\Contract\Data\UserRepositoryInterface` | stable | Accounts. |
| `kintai\Contract\Data\StoreRepositoryInterface` | stable | Stores. |
| `kintai\Contract\Data\StoreUserRepositoryInterface` | stable | Store memberships. |
| `kintai\Contract\Data\ShiftRepositoryInterface` | stable | Shifts. |
| `kintai\Contract\Data\ShiftTypeRepositoryInterface` | stable | Shift types. |
| `kintai\Contract\Data\UserShiftTypeRateRepositoryInterface` | stable | Per-user hourly rates. |
| `kintai\Contract\Data\AppSettingsRepositoryInterface` | stable | Instance settings. |
| `kintai\Contract\Database\Migration` | stable | Base class of the bundle's migrations. |
| `kintai\Contract\Services\AuditLogger` | stable | Activity log. |
| `kintai\Contract\Services\NotificationService` | stable | Notifications (and push). |
| `kintai\Contract\Services\TranslationService` | stable | Translations. |
| `kintai\Contract\Services\ImageCompressionService` | stable | Image compression. |
| `kintai\Contract\Services\Mailer` | stable | Sends an e-mail through the instance's configured transport: `send($to, $subject, $html, $attachmentPaths)` (contract 1.15). |
| `kintai\Contract\Services\PdfCjkFontResolver` | stable | Japanese font for mPDF documents: `PdfCjkFontResolver::applyTo($mpdfConfig)` (contract 1.16). |
| `kintai\Contract\Services\Sales` | stable | A store's daily sales, read from the sales providers (contract 1.14, see [Bundle Extension Points](Bundle-Extension-Points)). |
| `kintai\Contract\Services\ShiftWageCalculator` | stable | Cost of a shift (single source of the payroll computation). |
| `kintai\Contract\Services\ShiftServiceInterface` | **provisional** | Shift creation; to be replaced by a targeted write API. |
| `kintai\Contract\Services\StoreStatsServiceInterface` | **provisional** | Store statistics; to be replaced by providers. |
| `kintai\Contract\View\ViewRenderer` | stable | Renders the bundle's views. |
| `kintai\Contract\View\Components\Badge` | stable | UI component (`Badge`). |
| `kintai\Contract\View\Components\Button` | stable | UI component (`Button`). |
| `kintai\Contract\View\Components\Card` | stable | UI component (`Card`). |
| `kintai\Contract\View\Components\EmptyState` | stable | UI component (`EmptyState`). |
| `kintai\Contract\View\Components\FilterBar` | stable | UI component (`FilterBar`). |
| `kintai\Contract\View\Components\Flash` | stable | UI component (`Flash`). |
| `kintai\Contract\View\Components\Form` | stable | UI component (`Form`). |
| `kintai\Contract\View\Components\Modal` | stable | UI component (`Modal`). |
| `kintai\Contract\View\Components\Pagination` | stable | UI component (`Pagination`). |
| `kintai\Contract\View\Components\Table` | stable | UI component (`Table`). |
| `kintai\Contract\View\Components\UserPicker` | stable | A list of employees to tick, with search (contract 1.29). |
| `kintai\Contract\Services\UserSelection` | stable | The active employees of a store to offer in a `UserPicker`, and validation of the ones received (contract 1.29). |

## Global functions you may call (contract 1.24)

A bundle may call only the global functions declared in `src/Contract/functions.php` (`__`, `csrf_field`, `csrf_token`,
`csp_nonce`, `route_url`, `base_url`, `back_url`, `safe_redirect_path`, `store_segment`, `employee_segment`,
`route_segment`, `bundle_asset`, `translation_or`, `user_locale`, `month_label`, `date_label`, `format_currency`,
`currency_symbol`, `store_currency_style`, `style_class`, `inline_styles`; provisional: `bundle_asset_path`,
`storage_path`). Every other global function of the Core is internal and may change without notice.
`ContractUsageScanner::functionViolations()` (used by the bundle's `ContractTest`) reports any call to a function that
is neither PHP's, nor declared, nor defined by the bundle. Don't `include` a Core view partial either: ship your own.

---
See also: [Creating a Bundle](Creating-a-Bundle), [Bundle Contract](Bundle-Contract)
