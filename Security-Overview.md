# Security Overview

🌐 **English** · [Français](fr/Security-Overview) · [日本語](ja/Security-Overview)

> Source of truth: [`docs/security-overview.md`](https://github.com/AudricSan/Kintai/blob/main/docs/security-overview.md) in the repo (also translated to [FR](https://github.com/AudricSan/Kintai/blob/main/docs/i18n/security-overview.fr.md)/[JA](https://github.com/AudricSan/Kintai/blob/main/docs/i18n/security-overview.ja.md)).

## Security by Architecture
- **Tenant Isolation:** the "one instance per owner" model prevents cross-tenant data leaks by design — see [Multi-Tenancy](Multi-Tenancy).
- **Minimal Dependencies:** reducing external packages minimizes the attack surface.
- **Physical Separation:** databases are logically or physically separated, reducing the impact of a single database compromise.

## Core Protections
- **Authentication:** session-based for the web (`SessionMiddleware`), Bearer tokens for the API (`ApiAuthMiddleware`) — see [API Reference](API-Reference#authentication).
- **Authorization:** fully dynamic role-based access control (RBAC): roles and their permission grants live in the database and are managed by the Owner at `/admin/roles`; `PermissionMiddleware` (web) and `ApiPermissionMiddleware` (API v1) enforce a per-route permission key with per-store scoping — see [API Reference](API-Reference#authorization-rbac).
- **Encryption:** secure password hashing (bcrypt, cost 12) and encrypted sensitive configuration.
- **CSRF & XSS:** built-in `CsrfMiddleware` and strict view-level escaping.
- **Audit Logs:** every sensitive action (shift change, settings update, user creation) is logged with the user ID, timestamp, and IP address — see [Activity Log](Activity-Log-and-Settings#activity-log).

## Network & Infrastructure
- **SSL/TLS:** mandatory HTTPS for all SaaS instances.
- **Security Headers:** HSTS, Content Security Policy, X-Frame-Options — enabled by default via `SecurityHeadersMiddleware`.
- **Rate Limiting:** `RateLimiterMiddleware` protects login and sensitive API endpoints from brute-force attacks.

## Secret Management
- **Instance Secrets:** managed by the SaaS orchestrator during provisioning.
- **Environment Isolation:** secrets are never committed to version control and are stored in isolated `.env` files or secure secret stores (e.g. Vault).

## Compliance
- **GDPR Readiness:** data portability, right to be forgotten, and physical isolation simplify GDPR compliance for the SaaS.
- **Local Labor Law:** architecture allows for the strict tracking of hours and breaks as required by local regulations.

## Known gaps (tracked, not aspirational)
- The Messaging and DailyReport bundles' `/api/v1/*` routes previously lacked `ApiAuthMiddleware` — **fixed**; see the [Changelog](https://github.com/AudricSan/Kintai/blob/main/CHANGELOG.md) for details and the regression test in `tests/Unit/Bundles/BundleApiRoutesAuthTest.php`.
- The `backup` cron job (`CronRunner` + `BackupJob`) is fully implemented but not wired to any HTTP route today — see [Backups and Updates](Backups-and-Updates#scheduled-jobs).

---
See also: [Multi-Tenancy](Multi-Tenancy), [Architecture](Architecture)
