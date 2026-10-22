# Security Overview

🌐 **English** · [Français](fr/Vue-d-ensemble-securite) · [日本語](ja/セキュリティ概要)

**Who:** developers and hosts. To report a vulnerability, follow [SECURITY.md](https://github.com/AudricSan/Kintai/blob/main/SECURITY.md).

## By design

- **Isolation.** One instance and one database per customer: no cross-customer leak is possible at the code level ([Multi-Tenancy](Multi-Tenancy)).
- **Few dependencies.** The fewer packages, the smaller the attack surface.
- **No default admin.** The Owner is created by the installer with a password of your choice (8 characters minimum).

## Sign-in and sessions

- **Web:** session cookie (`HttpOnly`, `SameSite=Lax`, `Secure` automatically on HTTPS, 2-hour lifetime by default), plus an optional remember-me token.
- **API:** Bearer tokens checked by `ApiAuthMiddleware`; accounts still on the default or a too-short password cannot obtain a token.
- **Passwords:** bcrypt, cost 12. The minimum length is 8; accounts created by a manager start with the default `0000` and are reminded on every page until they change it.
- **Brute force:** `LoginThrottleMiddleware` locks sign-in after 20 failures per IP or 10 per account within 15 minutes; `RateLimiterMiddleware` limits sensitive endpoints; `ApiRateLimitMiddleware` limits every `/api/*` call per token (or per IP), configurable in **Settings** ([Activity Log and Settings](Activity-Log-and-Settings#the-settings-tab)).

## Authorisation

Dynamic role-based access control: roles and their permissions live in the database; `PermissionMiddleware` (web) and `ApiPermissionMiddleware` (API) check a permission key per route, narrowed to the stores where the user holds it. Owner-only pages use `OwnerOnlyMiddleware`. See [Roles and Permissions](Roles-and-Permissions) and [API Reference](API-Reference#authorization-rbac).

## Browser protections

- **CSRF** — every state-changing request carries a token (`CsrfMiddleware`).
- **Content Security Policy** — `script-src 'self' 'nonce-…'` and `style-src 'self' 'nonce-…'`, no `'unsafe-inline'`, `object-src 'none'`, `frame-ancestors 'self'`. A script, an `onclick=` or a `style="…"` injected through an XSS flaw is ignored by the browser. In views you therefore write no inline event handler, no `javascript:` link and no `<script>` without `nonce="<?= csp_nonce() ?>"`; use the `data-on-click`, `data-on-change`, `data-args`, `data-submit-on-change`, `data-confirm`, `data-stop-propagation` attributes handled by `csp-actions.js`. `NoInlineScriptGuardTest` fails the build on a violation, bundles included.
- **Other headers** — `X-Frame-Options: SAMEORIGIN`, `Referrer-Policy: strict-origin-when-cross-origin`, `X-Content-Type-Options`, and **HSTS** on HTTPS.
- **Escaping** — views escape output; dynamic styles go through `style_class()` in a nonce-protected `<style>`.

## Secrets and data

- Secrets (`.env`, `config/database.local.php`) are never committed; `storage/` is outside Git.
- Sensitive values stored by Kintai (for example Google Calendar tokens) are encrypted with **AES-256-GCM** (`SecretBox`).
- Cron endpoints need a token scoped to one task; update and bundle archives are verified (SHA-256 and pinned commit) before anything is written ([Releasing a Version](Releasing-a-Version)).
- Uploaded files are served through authenticated routes, not directly from `storage/`.

## Audit and privacy

The [activity log](Activity-Log-and-Settings#activity-log) records sensitive actions with user, time and IP. Users can export their data and **anonymise** their own account ([Profile and Preferences](Profile-and-Preferences#deleting-your-account)), which supports GDPR portability and erasure requests.

## Reporting and hardening checklist for hosts

Keep `APP_DEBUG=false`; serve over HTTPS; keep `config/`, `storage/`, `src/` outside the web root; schedule backups and keep copies off the server; keep Kintai and bundles updated.

---
See also: [Multi-Tenancy](Multi-Tenancy), [Architecture](Architecture), [Deployment](Deployment)
