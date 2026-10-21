# Contributing

🌐 **English** · [Français](fr/Contributing) · [日本語](ja/Contributing)

Full contribution guidelines live in the repo: [`CONTRIBUTING.md`](https://github.com/AudricSan/Kintai/blob/main/CONTRIBUTING.md) (also [FR](https://github.com/AudricSan/Kintai/blob/main/docs/i18n/CONTRIBUTING.fr.md)/[JA](https://github.com/AudricSan/Kintai/blob/main/docs/i18n/CONTRIBUTING.ja.md)) — kept there rather than duplicated here so it never drifts out of sync with the code.

## Quick reference

- `declare(strict_types=1)` in every PHP file; namespace root `kintai\` maps to `src/` (PSR-4).
- Controllers: `final class`, constructor injection, methods shaped `method(Request $request): Response`. Route parameters are read via `$request->param('name')`, never as method arguments.
- Persistence goes exclusively through repository interfaces (`src/Core/Repositories/*Interface.php`) — never call an Eloquent model directly from a controller or service. See [Database Strategy](Database-Strategy).
- Comments in code are written in French.
- Every new/changed feature needs PHPUnit tests under `tests/Unit/` (and `tests/Integration/` where relevant).
- A new git branch is required before any change, one branch per purpose; see the full workflow rules in `CONTRIBUTING.md`.
- Never commit `config/database.local.php`.

```bash
composer install
php -S 127.0.0.1:8000 -t public
vendor/bin/phpunit
```

---
See also: [Architecture](Architecture), [Installation](Installation)
