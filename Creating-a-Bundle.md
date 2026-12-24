# Creating a Bundle

🌐 **English** · [Français](Creer-un-bundle) · [日本語](バンドルを作成する)

A **bundle** is a module that adds a feature to Kintai: a page, a dashboard widget, a scheduled job. It lives in its own GitHub repository and is installed from Kintai's administration, without changing Kintai's code.

You need to know PHP. You don't need to know Kintai.

## Quick start

You need PHP 8.3 or later, Composer and Git. Install a development copy of Kintai with demo data. The password needs at least 8 characters:

```bash
git clone -b develop https://github.com/AudricSan/Kintai.git
cd Kintai
composer install
php scripts/provision.php --admin-email=you@example.com --admin-password="choose-a-long-one" --app-url=http://127.0.0.1:8000 --seed
php -S 127.0.0.1:8000 -t public
```

`-b develop` matters: the default branch is older and doesn't have the bundle tools.

In a second terminal, from the same folder, create a bundle and install it in your Kintai:

```bash
php scripts/new-bundle.php my-feature --name="My feature" --dir=.. --author=your-github-login
php scripts/dev-bundle.php ../kintai-bundle-my-feature --watch
```

Sign in at <http://127.0.0.1:8000>: "My feature" is in the menu. Edit `Views/index.php` in your bundle and reload the page.

## Where to go next

| You want to | Read |
|---|---|
| Build a complete bundle, step by step | [Your First Bundle](Your-First-Bundle) |
| Know what each file is for | [Bundle Structure](Bundle-Structure) |
| Add a menu entry, a widget, a notification, a scheduled job… | [Bundle Extension Points](Bundle-Extension-Points) |
| Create a table, load CSS, translate | [Bundle Data and Views](Bundle-Data-and-Views) |
| Protect a page and limit it to a manager's stores | [Bundle Security](Bundle-Security) |
| Test, or understand why it doesn't work | [Testing a Bundle](Testing-a-Bundle) |
| Let others install it | [Publishing a Bundle](Publishing-a-Bundle) |
| See what each contract version added | [Bundle Contract](Bundle-Contract) |

The [example bundle](https://github.com/AudricSan/Kintai/tree/develop/examples/kintai-bundle-coffee-fund) shows all of this in a small, complete project. Kintai's own tests run it, so it always matches the current code.

## The four rules

1. **Use only `kintai\Contract\…` classes and your own.** Everything else in Kintai can change without notice.
2. **Protect every route** with the two middlewares and a permission. Without them, the page is refused to everyone, or open to everyone if it declares no permission.
3. **No inline script or style in views.** The browser blocks them without any message.
4. **Prefix your translation keys and tables** with your bundle's name, and translate into English, French and Japanese.

The generated `tests/ContractTest.php` checks rules 1 and 2 and the translations. The generated GitHub workflow checks rule 3.

---
See also: [Architecture](Architecture), [Bundle Contract](Bundle-Contract)
