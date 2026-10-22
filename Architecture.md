# Architecture

🌐 **English** · [Français](Architecture-technique) · [日本語](アーキテクチャ)

**Who:** developers and curious hosts. This page explains how Kintai is put together. For the pieces in depth see [Database Strategy](Database-Strategy), [Security Overview](Security-Overview), [Bundle Contract](Bundle-Contract) and [Creating a Bundle](Creating-a-Bundle).

## In one sentence

Kintai is a **custom PHP 8.3 MVC framework** — no Laravel, no Symfony. The only framework package is `illuminate/database` (Eloquent), used purely as an ORM. Pages are server-rendered PHP views with modular vanilla CSS and JavaScript: **no bundler, no build step**.

## One instance, one customer

Kintai is not a shared SaaS. Each Owner has **their own instance and their own database**; a central orchestrator provisions, updates and backs those instances up. Several stores of one Owner share the database, so cross-store reporting is native. See [Multi-Tenancy](Multi-Tenancy).

## Request lifecycle

`public/index.php` is the single front controller. It builds `kintai\Core\Application`, which:

1. creates the dependency-injection `Container` and the `Router`;
2. registers the core service providers, in order: `DatabaseServiceProvider`, `RepositoryServiceProvider`, `AuthServiceProvider`, `AppServiceProvider`, `LicenseServiceProvider`, `BundleServiceProvider`;
3. loads `config/app.php`, `config/middleware.php` and `config/routes.php` (the route table, built with the injected `$router` and `$container`);
4. boots the providers, then the `BundleManager`;
5. for each request, finds the matching route, runs the global middleware plus the route's own through the `MiddlewarePipeline`, then calls `[ControllerClass, method]`, resolved from the container with its constructor dependencies;
6. translates exceptions into responses in `Application::handleException()`: validation → 422, method not allowed → 405 (with an `Allow` header), any `HttpException` → its own status, everything else → 500 and a line in `storage/logs/error.log` and the database log. JSON or HTML output depends on `Request::wantsJson()`.

The global middleware, in order: session, remember-me, security headers, API rate limit, language, CSRF, application settings, maintenance mode, password reminder, bundle view data, notifications.

## Layers

| Layer | Where | Rule |
|---|---|---|
| Controllers | `src/UI/Controller/Web/…` (HTML, by domain), `src/UI/Controller/Api/V1/` (JSON) | `final class`, constructor injection, `method(Request $request): Response`; route parameters read with `$request->param('name')` |
| Views | `src/UI/View/` | PHP templates rendered by `kintai\UI\ViewRenderer`; no inline `style` or event handlers |
| Services | `src/Core/Services/` | Cross-cutting business logic: mail, PDF, iCal, notifications, audit log, wages, Excel import, statistics, backups, updates |
| Repositories | `src/Core/Repositories/*Interface.php` + `Database*Repository` | The **only** door to the database; bound in `RepositoryServiceProvider` |
| Models | `src/Domain/Eloquent/` | `final`, `$guarded = []`, no timestamps, relationships and casts only |

Controllers and services depend on repository **interfaces**, never on concrete repositories or models.

## Readable URLs

Stores and employees are addressed by a readable segment, not an id: `/admin/stores/<name or slug>/edit`, `/admin/users/<employee number>/edit`. Routes declare typed parameters (`{id:store}`, `{uid:employee}`); the router converts the segment back to the id *before* route middleware, so controllers still read a numeric id. Old ids and previous slugs resolve and are redirected (301) to the canonical address; unknown segments are answered only after authorisation checks, so nothing leaks to visitors. The API, iCal URLs and query strings are unaffected.

## Bundles

The Core covers **shifts, users and stores** plus the shared infrastructure: authentication, languages, notifications, settings, scheduled tasks. Everything else is a [bundle](Bundles-Catalog), living in **its own Git repository** (`kintai-bundle-{slug}`), versioned on its own, and installed from the bundle catalog. The Core carries no code of any official bundle.

- **Contract.** A bundle extends `kintai\Core\BundleContract\Bundle` and talks to the Core only through the versioned `kintai\Contract` namespace: it *declares* what it brings (menu entries, permission groups, per-store features, dashboard widgets, actions, shift-form sections, notification types, scheduled tasks, event listeners, page overlays) and *implements providers* the Core reads (pending requests, absences, clock-ins, sales, swaps). A breaking change of the contract is a documented event. See [Bundle Contract](Bundle-Contract).
- **Discovery.** At boot, `BundleDiscoveryService` merges bundles installed under `storage/bundles/{slug}/{version}/` (from each `bundle.json`) with a legacy scan of `src/Bundles/` (empty here, kept for a third-party bundle dropped in by hand).
- **Installing.** An Owner adds one or more **registries** (a URL to a static `registry.json`); `BundleInstallerService` downloads the tagged GitHub release of a bundle, checks its manifest and the pinned commit, then activates it. Kintai never runs `git` for this, so it works on shared hosting.
- **Enabling.** `FeatureManager` decides whether a discovered bundle loads. Owners toggle bundles in **Settings › Bundles** (stored in `app_settings.enabled_bundles`), falling back to `config/license.php` when nothing is stored. Each store can then switch individual features off. Views check `BundleManager::isActive()`, never the stored flag alone, so a flag left behind for an uninstalled bundle cannot break pages.
- **Official or not.** `config/official-bundles.php` is the only source for "maintained by the project"; anything else is flagged third-party.
- **Isolation.** `ExtensionRegistry` collects the contributions of active bundles; a failing bundle only loses its own, and the error is logged.
- **Consequence.** Disabling or uninstalling a bundle removes everything it brings, including the data the Core read through its providers: without Time Off, planning no longer warns about leave; without Time Clock, the Core sees no clock-in. Its tables and data stay in the database.

## Plan limits

The free plan is enforced locally, with no network call: **1 active store, 15 active employees, 4 active bundles** (`PlanLimitService`). Creating a store or an employee beyond the limit raises a 403; a bundle installed beyond it is installed but disabled. A paid license carries its own limits (per dimension; a missing value means unlimited) and is checked by `LicenseClientService`, which contacts the license server only once an Owner has entered a key. See [Bundles](Bundles#plan-and-license).

## Front end

Server-rendered PHP views; CSS in `public/assets/css/src/{components,features}` imported from `app.css`; JavaScript modules in `public/assets/js/modules/`. The cache-busting version of assets is computed automatically from file dates, and `no-cache` headers make browsers revalidate. Kintai is an installable **PWA** (offline page, service worker served by a route at `/sw.js`). Scripts need the per-request nonce: see [Security Overview](Security-Overview).

## API and integrations

`/api/v1/*` is a stateless, versioned REST API with Bearer tokens — see [API Reference](API-Reference). Employees get personal **iCal** feeds secured by tokens and can link Google Calendar ([Calendars](Calendars-and-iCal)). Scheduled work runs through `scripts/cron.php` or token-protected URLs ([Scheduled Tasks](Scheduled-Tasks)).

## Command-line scripts

All boot the full application and run headless: `db-migrate.php`, `cron.php`, `create-cron-token.php`, `provision.php`, `seed-demo-data.php`, `check-translations.php`, `check-wiki.php`, `new-bundle.php` (bundle generator), `export-contract.php`, `set-release-version.php`, and the smoke tests in `scripts/ci/`.

---
See also: [Database Strategy](Database-Strategy), [Security Overview](Security-Overview), [Multi-Tenancy](Multi-Tenancy)
