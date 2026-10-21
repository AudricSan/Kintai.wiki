# Architecture

🌐 **English** · [Français](fr/Architecture) · [日本語](ja/Architecture)

> Source of truth: [`docs/architecture.md`](https://github.com/AudricSan/Kintai/blob/main/docs/architecture.md) in the repo (also translated to [FR](https://github.com/AudricSan/Kintai/blob/main/docs/i18n/architecture.fr.md)/[JA](https://github.com/AudricSan/Kintai/blob/main/docs/i18n/architecture.ja.md)).

## High-Level Design
Kintai follows a modular MVC architecture, designed for extreme portability and isolation.

### 1. The "Orchestrated Single-Tenant" Model
Kintai is not a shared-infrastructure SaaS.
- **Data Plane:** each Owner (tenant) has a dedicated instance of the application and a dedicated database.
- **Control Plane:** a central orchestration layer (Kintai SaaS) manages the lifecycle of these instances (provisioning, updates, backups).

### 2. Core Components
- **Core Application:** custom PHP 8.3 framework using PSR-12 and SOLID principles.
- **Router:** custom regex-based router handling Web, API, and Cron routes (`src/Core/Router.php`).
- **Container:** lightweight DI container for service management (`src/Core/Container.php`), auto-resolving constructor dependencies by type-hint.
- **Middleware:** a pipeline for cross-cutting concerns (Auth, i18n, Security) — see `config/middleware.php`.

## Request lifecycle
`public/index.php` is the single front controller. It builds `kintai\Core\Application`, which:
1. Instantiates the `Container` and `Router`.
2. Registers core service providers in order: `DatabaseServiceProvider`, `RepositoryServiceProvider`, `AuthServiceProvider`, `AppServiceProvider`, `LicenseServiceProvider`, `BundleServiceProvider`.
3. Loads `config/app.php`, `config/middleware.php`, and `config/routes.php`.
4. Boots providers, then boots the `BundleManager`.
5. On each request: resolves the matched `Route`, runs `globalMiddleware + route-specific middleware` through `MiddlewarePipeline`, dispatches to `[ControllerClass, method]` resolved out of the container.
6. Exceptions are centrally translated to responses in `Application::handleException()` — see [API Reference](API-Reference#error-format) for the exact JSON shapes.

## Data Layer
See [Database Strategy](Database-Strategy) for the full picture — Eloquent-only, repository pattern, SQLite/MySQL.

## Modular Bundles
Features are split into **Core** (always on) and **Bundles** (`src/Bundles/*/`) — both are part of this AGPL-3.0 repository, nothing is gated behind a separate license. Any feature beyond the always-on core ships as a bundle: Messaging, Daily Reports, Store Photos, Time Off, Shift Swaps, Open Shifts (shift claims), Resignation Report, Salary Report, Hiring Report, Feedback, and Timeclock — Core is down to Shift, User, and Store plus cross-cutting infrastructure (auth, i18n, notifications, settings, cron, ...).

- **Discovery:** `BundleDiscoveryService` scans `src/Bundles/*/` at boot time and finds every `{Name}\{Name}Bundle` class that extends `Bundle` — nothing is hardcoded in a registry (`config/bundles.php` no longer exists), so a third-party bundle only needs to be dropped into `src/Bundles/` (same PSR-4 convention: `kintai\Bundles\{Name}\{Name}Bundle`) to be picked up.
- **Feature Flags:** whether a discovered bundle actually loads is decided by `FeatureManager`, fed by `LicenseServiceProvider` — a deployment concern, not a licensing one. Owners toggle bundles per-instance from **`/admin/bundles`** (stored in `app_settings.enabled_bundles`), falling back to `config/license.php`'s `enabled_features` when unset. See [Feature Flags and Bundles](Activity-Log-and-Settings#feature-flags-and-bundles).
- **Official vs. third-party:** `config/official-bundles.php` lists the slugs of bundles actually developed and maintained by the Kintai project — the only source of truth for that distinction. `/admin/bundles` flags anything discovered but absent from that list as third-party, with a warning that it isn't maintained by the main project.
- **Hook System:** the Core provides extension points for bundles to inject UI elements, API routes, and logic (`Bundle::loadRoutesFrom()`, `loadViewsFrom()`).

## Multi-Tenancy
Achieved at the **deployment level**, not the code level — see [Multi-Tenancy](Multi-Tenancy).

## Frontend Strategy
- **Server-Side Rendering:** native PHP views (`src/UI/View/`), rendered via `kintai\UI\ViewRenderer`.
- **Vanilla JS & CSS:** no build step, no frontend framework — `public/assets/css/src/{components,features}/` and `public/assets/js/modules/`.
- **Mobile First:** responsive design for employees checking schedules on the go.

## API & Integrations
- **API V1:** a RESTful API (`/api/v1/*`) allowing integration with third-party tools — see the full [API Reference](API-Reference).
- **iCal:** personal calendars for employees, secured via per-store tokens — see [iCal Feed](iCal-and-Store-Photos#ical-feed).

---
See also: [Database Strategy](Database-Strategy), [Multi-Tenancy](Multi-Tenancy), [Security Overview](Security-Overview)
