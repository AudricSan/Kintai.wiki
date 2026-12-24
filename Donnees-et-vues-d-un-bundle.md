# Données et vues d’un bundle

🌐 [English](Bundle-Data-and-Views) · **Français** · [日本語](バンドルのデータとビュー)

**Pour qui :** les auteurs de bundles. Tables, URL lisibles, fichiers CSS et JavaScript, traductions.

## Migrations de base de données

Un bundle peut posséder ses propres tables — une PR dédiée sur le dépôt de Kintai n'est **plus** nécessaire pour créer un schéma. Placez un dossier facultatif `database/migrations/` à la racine de votre bundle (à côté de `src/`, même règle que `Views/`/`routes.php`), contenant des fichiers au **format exact** des migrations du Core (`database/migrations/php/*.php`) :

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

Nommez les fichiers `YYYY_MM_DD_NNNNNN_description.php` — l'ordre alphabétique est l'ordre d'exécution, exactement comme pour le Core. Protégez toujours `up()` avec `hasTable()`/`hasColumn()` (comme ci-dessus) : les migrations doivent être idempotentes, car une resynchronisation manuelle peut les rejouer (voir ci-dessous). Passez toujours par `$this->schema()` : il donne à vos tables le même schéma portable que celles du Core sous SQLite et MySQL (clés primaires signées, assorties aux colonnes `integer()` qui les référencent). Une valeur par défaut sur une colonne `text()` doit utiliser `$this->textDefault('…')` — MySQL y refuse un littéral simple.

**Quand elles s'exécutent** : automatiquement, juste après que les fichiers de votre bundle ont été posés sur le disque lors d'une installation ou d'une mise à jour depuis `/admin/bundles/market` (`BundleInstallerService::activate()`) — avant que le bundle ne soit marqué actif, donc une migration en échec annule toute l'installation ou la mise à jour plutôt que d'activer un bundle au schéma incomplet. On peut aussi les resynchroniser à la main, pour tous les bundles installés à la fois, avec `php scripts/db-migrate.php` (`--dry-run` montre ce qui est en attente, même option que pour le Core).

**Suivi** : les migrations de bundle appliquées sont enregistrées dans une table `bundle_migrations` (`bundle_slug` + nom de `migration`, uniques ensemble) — distincte de la table `migrations` du Core, pour que deux bundles ne puissent jamais se disputer un nom de fichier de migration, et pour que `BundleMigrationRunner::forgetBundle()` puisse n'effacer que les lignes de suivi de votre bundle à la désinstallation. Les tables métier elles-mêmes ne sont **pas** supprimées à la désinstallation (voir [Publier un bundle](Publier-un-bundle)) — seules les lignes de suivi le sont, pour qu'une réinstallation rejoue proprement vos méthodes `up()` (leurs gardes `hasTable()` les rendent sans effet si les tables sont encore là).

Votre interface de dépôt, votre modèle Eloquent et vos tables vivent dans l'espace de noms de votre bundle, comme ceux de chaque bundle officiel.

## URL lisibles : paramètres de route typés

Les routes web du Core n'affichent plus d'identifiants de base de données pour les magasins et les employés (`/admin/stores/所沢東町店/edit`, `/admin/users/057/edit`, voir [Architecture](Architecture-technique), « Readable URLs »). Votre bundle obtient la même chose en typant ses paramètres de route — rien à enregistrer :

```php
// routes.php
$r->get('/stores/{id:store}/photos',               [StorePhotoController::class, 'index'], name: 'store_photos.index', permission: 'photos.view');
$r->get('/stores/{id:store}/reports/{uid:employee}', [ReportController::class, 'show'],    name: 'reports.show',       permission: 'reports.view');
```

- **Vos contrôleurs ne changent pas :** `$request->param('id')` renvoie toujours l'identifiant numérique. Le segment est résolu avant `PermissionMiddleware`, donc les règles `store_param` et `assertStoreAccess()` continuent de fonctionner sans changement.
- **Générez les liens avec `route_url()` en passant l'identifiant** (`route_url('store_photos.index', ['id' => $storeId])`) : il produit le segment lisible et encodé. Pour une URL construite à la main, utilisez `store_segment($storeId)` / `employee_segment($userId)` au lieu de l'identifiant brut — jamais le nom de l'employé.
- **Les anciens liens continuent de fonctionner :** un identifiant numérique est résolu et un GET est redirigé en `301` vers l'URL lisible (un POST est servi tel quel), donc les favoris, e-mails et notifications envoyés avant la migration de votre bundle ne sont pas cassés.
- **Ne typez que ce qui désigne un magasin ou un employé.** Un identifiant de rapport, de photo ou d'adhésion reste un simple `{id}`.
- **Exige un Core qui fournit les paramètres de route typés** (voir son CHANGELOG) : exigez un `kintai_contract` qu'un tel Core fournit, car un Core plus ancien lirait `{id:store}` comme un segment littéral.

## Ressources statiques

Si votre bundle a besoin de son propre CSS ou JS, ne demandez pas son ajout dans `public/assets/` de Kintai — c'était la situation de chaque bundle avant ce mécanisme, et cela ruinait tout l'intérêt de distribuer les bundles dans des dépôts séparés (une retouche CSS voulait dire une PR sur le Core). Fournissez-le vous-même, depuis votre propre dossier `public/` (à côté de `src/`, `Views/`, `routes.php` — même règle que tout le reste de l'arborescence requise (voir [Structure d’un bundle](Structure-d-un-bundle))) :

```
your-bundle/
  public/
    css/your-bundle.css
    js/your-bundle.js
```

Enregistrez-le dans `register()`, exactement comme `loadViewsFrom()`/`loadRoutesFrom()` :

```php
public function register(): void
{
    $this->loadViewsFrom($this->getPath() . '/Views', 'your-namespace');
    $this->loadRoutesFrom($this->getPath() . '/routes.php');
    $this->loadAssetsFrom('public');
}
```

Depuis n'importe quelle vue de votre bundle, référencez le fichier via l'assistant `bundle_asset()` — jamais un chemin écrit en dur, car l'emplacement réel sur le disque dépend de la version installée :

```php
<?php if ($css = bundle_asset('your-slug', 'css/your-bundle.css')): ?>
<link rel="stylesheet" href="<?= $css ?>">
<?php endif; ?>
```

`bundle_asset()` renvoie `null` (sans jamais lever d'exception) quand votre bundle n'est pas actif — protégez toujours le `<link>`/`<script>` par un `if`, comme ci-dessus, plutôt que de supposer qu'il se résout toujours. L'URL qu'il construit (`GET /bundle-assets/{slug}/{path}?v={version}-{mtime}`) est servie par une route dédiée, sans authentification (`BundleAssetController`) — ce sont des fichiers statiques publics, non protégés par `AuthMiddleware`/`PermissionMiddleware` comme les pages de votre bundle — confinée au dossier `public/` déclaré et limitée à une liste blanche fixe d'extensions (`css`, `js`, `svg`, `png`, `webp`). Tout ce qui sort de cette liste, ou toute tentative de remonter au-dessus de votre dossier `public/`, est refusé (`403`) ; une requête pour un bundle inactif, ou qui n'a jamais appelé `loadAssetsFrom()`, donne un simple `404`.

Si une vue a besoin du **contenu** du fichier plutôt que de son URL — le cas courant étant un export PDF qui intègre sa feuille de style via `file_get_contents()` — utilisez `bundle_asset_path()`, qui renvoie le chemin absolu du même fichier sur le disque (`null` également si le bundle est inactif) :

```php
$css = file_get_contents(bundle_asset_path('your-slug', 'css/pdf-your-bundle.css') ?? '');
```

## Traductions : vos clés, celles du Core, surcharges (contrat 1.25)

- Vos clés portent le slug en préfixe (`daily-report` → `daily_report_title`), plus les conventions réservées
  `bundle_{slug}`, `bundle_{slug}_desc`, `notif_{type}`, `audit_{action}` et `cron_job_{nom}`. Fournissez les trois langues
  (`fr`, `en`, `ja`) avec les mêmes paramètres `:nom`.
- Vous pouvez utiliser les clés du Core listées dans `src/Contract/translation-keys.php` (`save`, `cancel`, `delete`, noms de
  mois…) sans les redéfinir. Toute autre clé du Core est interne.
- Pour changer le libellé d'une clé du Core, déclarez-la dans `lang/overrides/{locale}.json` (mêmes paramètres `:nom`).
  Redéfinir une clé du Core dans `lang/{locale}.json` sans la déclarer est une collision : signalée par
  `TranslationContractChecker`, ignorée par le Core en mode strict. Les modifications de l'Owner (écran Langues) l'emportent
  sur votre surcharge, qui l'emporte sur le Core.
- `TranslationContractChecker::violations($bundleDir, $slug, $coreLangDir)` renvoie les violations par règle (`parity`,
  `placeholders`, `prefix`, `collisions`, `overrides`, `unknown`) : appelez-le depuis un test de votre bundle.

---
Voir aussi : [Sécurité d’un bundle](Securite-d-un-bundle), [Tester un bundle](Tester-un-bundle)
