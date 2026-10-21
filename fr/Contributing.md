# Contribuer

🌐 [English](../Contributing) · **Français** · [日本語](../ja/Contributing)

Les directives de contribution complètes vivent dans le dépôt : [`CONTRIBUTING.md`](https://github.com/AudricSan/Kintai/blob/main/docs/i18n/CONTRIBUTING.fr.md) (aussi [EN](https://github.com/AudricSan/Kintai/blob/main/CONTRIBUTING.md)/[JA](https://github.com/AudricSan/Kintai/blob/main/docs/i18n/CONTRIBUTING.ja.md)) — gardées là plutôt que dupliquées ici pour ne jamais dériver du code.

## Résumé rapide

- `declare(strict_types=1)` dans chaque fichier PHP ; namespace racine `kintai\` mappé sur `src/` (PSR-4).
- Contrôleurs : `final class`, injection par constructeur, méthodes de forme `method(Request $request): Response`. Les paramètres de route se lisent via `$request->param('nom')`, jamais en argument de méthode.
- La persistance passe exclusivement par des interfaces de repository (`src/Core/Repositories/*Interface.php`) — jamais d'appel direct à un modèle Eloquent depuis un contrôleur ou service. Voir [Stratégie base de données](Database-Strategy).
- Les commentaires dans le code sont écrits en français.
- Chaque fonctionnalité nouvelle/modifiée nécessite des tests PHPUnit sous `tests/Unit/` (et `tests/Integration/` le cas échéant).
- Une nouvelle branche git est requise avant tout changement, une branche par objectif ; voir les règles complètes de workflow dans `CONTRIBUTING.md`.
- Ne jamais commiter `config/database.local.php`.

```bash
composer install
php -S 127.0.0.1:8000 -t public
vendor/bin/phpunit
```

---
Voir aussi : [Architecture](Architecture), [Installation](Installation)
