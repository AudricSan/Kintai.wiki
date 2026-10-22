# Contributing

🌐 **English** · [Français](fr/Contribuer) · [日本語](ja/コントリビュート)

Thank you for helping. Kintai is licensed **AGPL-3.0**; by contributing you agree that your contribution is released under the same terms. The short version lives in [`CONTRIBUTING.md`](https://github.com/AudricSan/Kintai/blob/main/CONTRIBUTING.md); this page is the complete guide.

## Reporting and suggesting

- **Bug** — open an issue with the *Bug Report* template: PHP version and OS, steps to reproduce, expected and actual behaviour, relevant lines of `storage/logs/`.
- **Idea** — open an issue with the *Feature Request* template and explain the need. See the [Product Vision](Product-Vision) for what fits the project.
- **Vulnerability** — never in a public issue; follow [SECURITY.md](https://github.com/AudricSan/Kintai/blob/main/SECURITY.md).

## Sending a change

1. Fork the repository and create a branch **for one purpose** (`feat/…`, `fix/…`, `docs/…`).
2. Make the change following the conventions below.
3. Run `./vendor/bin/phpunit` (and the static analysis if you can).
4. Open a pull request against **`develop`**. Merging there does not publish anything. `main`, `alpha` and `beta` are release channels updated only by promoting `develop` forward — see [Releasing a Version](Releasing-a-Version).
5. Add a line under `## [Unreleased]` in `CHANGELOG.md`.

Set up locally:

```bash
composer install
php -S 127.0.0.1:8000 -t public     # then open /install.php the first time
./vendor/bin/phpunit
```

## Code conventions

- PHP 8.3, `declare(strict_types=1)` in every file; namespace root `kintai\` maps to `src/` (PSR-4).
- Controllers: `final class`, constructor injection, `method(Request $request): Response`. Route parameters are read with `$request->param('name')`, never as method arguments.
- Persistence only through repository interfaces bound in `RepositoryServiceProvider`; never a model from a controller or service ([Database Strategy](Database-Strategy)).
- HTTP errors use the exception hierarchy in `src/Core/Exceptions/`.
- New tables: one migration in `database/migrations/php/` that works on SQLite **and** MySQL. SQLite here does not cascade deletes — delete children explicitly.
- Comments in code are written in French; commit messages, pull requests and documentation in English.
- No framework beyond `illuminate/database`.
- **Views:** never an inline `style="…"` (extend a CSS module under `public/assets/css/src/`); no inline event handler, no `javascript:` link, no `<script>` without a nonce — see [Security Overview](Security-Overview#browser-protections).
- **Filters** apply instantly: no "Filter" button; text fields submit after a short debounce, selects and dates on change.
- Cards side by side use a fixed CSS grid with stretched items so they keep the same height.

## Tests

Every new or changed feature comes with PHPUnit tests under `tests/Unit/` (and `tests/Integration/` when relevant). CI also runs lint, static analysis (PHPStan) and two fresh-install smoke tests: the real web installer on an empty SQLite database, then a sign-in; and the same for `scripts/provision.php`. Those smoke tests write into the checkout, so they refuse to run outside CI or where an installation exists — only try them in a throwaway clone.

## Translations and documentation

The interface texts live in `lang/{fr,en,ja}.json`; `php scripts/check-translations.php` reports missing or stale keys (non-blocking). The wiki exists in English (source of truth), French and Japanese; `php scripts/check-wiki.php` checks that every sidebar page exists in the three languages, that each has its language line, and that internal links resolve.

## Writing a bundle

See [Creating a Bundle](Creating-a-Bundle) and the [Bundle Contract](Bundle-Contract).

---
See also: [Architecture](Architecture), [Installation](Installation), [Releasing a Version](Releasing-a-Version)
