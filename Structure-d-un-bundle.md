# Structure d’un bundle

🌐 [English](Bundle-Structure) · **Français** · [日本語](バンドルの構成)

**Pour qui :** les auteurs de bundles. Les fichiers d’un bundle, son manifeste, et les classes et fonctions du Core qu’il peut utiliser.

## Arborescence requise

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

Deux pièges faciles :
- **Seules votre classe d'entrée (et ce qui partage son espace de noms) vont sous `src/`.** `routes.php`, `Views/` et `lang/` sont à la racine du bundle, à côté de `src/` — pas dedans. Cela suit le champ `namespace` de `bundle.json`, qui est une racine PSR-4 pour `src/` uniquement.
- `Bundle::getPath()` renvoie la **racine** du bundle (le dossier qui contient `bundle.json`), quel que soit le dossier où se trouve le fichier de votre classe — `loadRoutesFrom($this->getPath() . '/routes.php')` et `loadViewsFrom($this->getPath() . '/Views', 'your-namespace')` se résolvent correctement tant que vous suivez l'arborescence ci-dessus.

## Le contrat stable : `kintai\Contract\Bundle`

Votre classe d'entrée étend cette classe abstraite — la seule partie de `kintai\Core\*` qui suit son propre versionnage sémantique, annoncé dans le CHANGELOG quand elle change (ajouter une méthode facultative est mineur ; en modifier ou en retirer une est un changement majeur documenté). Rien d'autre sous `kintai\Core\` n'offre cette garantie.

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

La classe d’entrée du [bundle d’exemple](https://github.com/AudricSan/Kintai/tree/develop/examples/kintai-bundle-coffee-fund) :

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

Le générateur donne à votre bundle l’espace de noms `kintai\Bundles\Installed\{Name}\`. Gardez-le.

## Le manifeste `bundle.json`

Obligatoire à la racine du dépôt du bundle :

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

| Champ | Obligatoire | Remarques |
|---|---|---|
| `slug` | Oui | Doit être égal à la valeur renvoyée par `getName()` — vérifié à l'installation, un slug différent est refusé avant toute écriture sur le disque. |
| `name` | Oui | Lisible, affiché dans le catalogue. |
| `version` | Oui | Semver strict (`X.Y.Z`), comparé avec `version_compare()`. Doit être égal à la valeur renvoyée par `getVersion()`. |
| `namespace` | Oui | Racine PSR-4 de tout ce qui est sous `src/`. |
| `entry_class` | Oui | Nom complet de la classe d'entrée ; son fichier doit exister sous `src/` une fois résolu depuis `namespace` (vérifié avant l'activation). |
| `description`, `author`, `license`, `homepage` | Non | Informatifs uniquement. |
| `kintai_contract` | Oui | Contrainte semver sur la version du **contrat des bundles** (voir [Contrat de bundle versionné](#contrat-de-bundle-versionné)), par ex. `^1.19`. C'est la seule vérification de compatibilité : un bundle qui ne la déclare pas est antérieur au contrat versionné, il est refusé à l'installation et jamais chargé au démarrage. |
| `kintai_core.min`/`.max` | Non — **informatif** | Ignoré par la vérification de compatibilité depuis que le contrat est obligatoire (des bundles publiés avant lui déclaraient une plage ouverte et cassaient quand le Core retirait des classes internes). |
| `requires_bundles` | Non (`{}` par défaut) | Slug → contrainte de version. **Informatif pour l'instant** — voir Limites. |

## Contrat de bundle versionné

Le contrat des bundles a **sa propre version**, indépendante de celle du Core : `kintai\Contract\Contract::VERSION`. Il suit semver — une version mineure ne fait qu'ajouter (une classe, une méthode facultative, un point d'extension), une version majeure retire ou modifie une signature et est annoncée dans une section « Bundle contract » dédiée du CHANGELOG.

Déclarez dans `bundle.json` la version du contrat dont votre bundle a besoin :

```json
"kintai_contract": "^1.0"
```

Contraintes prises en charge (règles de Composer) : `^1.2` (>= 1.2.0, < 2.0.0), `~1.2` / `~1.2.3`, `>=1.0 <2.0` (espace = ET), `^1.0 || ^2.0` (OU), `*`, et une version exacte.

Le Core la vérifie :

- **à l'installation** (catalogue) : un bundle incompatible est refusé avant toute écriture sur le disque ;
- **au démarrage** : un bundle installé devenu incompatible (par ex. après une mise à jour du Core qui a relevé la version majeure du contrat) **n'est pas chargé**, même activé — l'application continue de fonctionner, l'événement est journalisé (`bundle_incompatible_not_loaded`) et la page des bundles affiche la raison pour que l'Owner installe une version compatible ;
- **avant une mise à jour du Core** : `/admin/update` lit la version du contrat de la release proposée et liste les bundles installés qu'elle ne chargerait plus.

`kintai_core.min`/`max` est purement informatif (voir le tableau du manifeste ci-dessus) : `kintai_contract` est la seule vérification de compatibilité.

## La surface du contrat : `kintai\Contract\…`

Un bundle ne peut utiliser que les noms ci-dessous (plus ses propres classes). Chacun est un **alias stable** de la classe du Core qui l'implémente aujourd'hui (`src/Contract/surface.php` est la liste de référence), si bien que le Core peut réorganiser son propre code sans casser les bundles. Importez-les exactement comme n'importe quelle classe — indications de type, `instanceof`, `catch` et injection par constructeur fonctionnent tous ; le conteneur résout un alias vers la liaison de la classe qu'il désigne.

```php
use kintai\Contract\Bundle;
use kintai\Contract\Http\Request;
use kintai\Contract\Http\Response;
use kintai\Contract\Exceptions\NotFoundException;
use kintai\Contract\Data\StoreRepositoryInterface;
```

Les noms **stables** sont garantis pour toute la version majeure du contrat. Les noms **provisoires** sont exposés pour la transition et seront remplacés par une étape ultérieure du plan du contrat (voir leur description) ; ils ne disparaissent qu'avec une nouvelle version majeure.

| Nom | Statut | Rôle |
|---|---|---|
| `kintai\Contract\Bundle` | stable | Classe de base de tout bundle (point d'entrée). |
| `kintai\Contract\BundleManifest` | stable | bundle.json analysé. |
| `kintai\Contract\Container` | stable | Conteneur de dépendances (enregistrez vos propres liaisons). |
| `kintai\Contract\Cron\CronJob` | stable | Tâche planifiée déclarée par `Bundle::cronJobs()` (contrat 1.8). |
| `kintai\Contract\Http\Request` | stable | Requête HTTP. |
| `kintai\Contract\Http\Response` | stable | Réponse HTTP. |
| `kintai\Contract\Http\Router` | stable | Déclaration des routes (routes.php). |
| `kintai\Contract\Http\Paginator` | stable | Pagination des listes de l'API. |
| `kintai\Contract\Http\Middleware\AuthMiddleware` | stable | Session web requise. |
| `kintai\Contract\Http\Middleware\PermissionMiddleware` | stable | Permission web requise. |
| `kintai\Contract\Http\Middleware\ApiAuthMiddleware` | stable | Jeton d'API requis. |
| `kintai\Contract\Http\Middleware\ApiPermissionMiddleware` | stable | Permission d'API requise. |
| `kintai\Contract\Http\Concerns\HasBaseUrl` | stable | Préfixe d'URL (installation en sous-dossier). |
| `kintai\Contract\Http\Concerns\HasAdminAccess` | **provisoire** | Périmètre de magasins du gérant ; remplacé par CurrentUser/Gate. |
| `kintai\Contract\Http\Concerns\HasStoreFeatureCheck` | **provisoire** | Vérification d'une fonctionnalité par magasin ; remplacée par le point d'extension storeFeatures. |
| `kintai\Contract\Http\Concerns\HasStaffReportCrud` | **provisoire** | CRUD partagé des rapports RH ; déplacé dans les bundles concernés. |
| `kintai\Contract\Exceptions\NotFoundException` | stable | 404. |
| `kintai\Contract\Exceptions\ForbiddenException` | stable | 403. |
| `kintai\Contract\Exceptions\ValidationException` | stable | 422 avec erreurs par champ. |
| `kintai\Contract\Exceptions\ConflictException` | stable | 409. |
| `kintai\Contract\Auth\PermissionService` | stable | Vérification des permissions et des périmètres. |
| `kintai\Contract\Auth\AuthService` | **provisoire** | Utilisateur de la session ; remplacé par CurrentUser. |
| `kintai\Contract\Auth\UserAnonymizer` | stable | Suppression d'un compte : `anonymize($userId)` efface les données personnelles, désactive le compte et retire ses droits et jetons, l'historique reste rattaché à « Utilisateur supprimé » (contrat 1.21 ; n'appelez jamais `UserRepositoryInterface::delete()` pour cela). |
| `kintai\Contract\Data\UserRepositoryInterface` | stable | Comptes. |
| `kintai\Contract\Data\StoreRepositoryInterface` | stable | Magasins. |
| `kintai\Contract\Data\StoreUserRepositoryInterface` | stable | Adhésions aux magasins. |
| `kintai\Contract\Data\ShiftRepositoryInterface` | stable | Shifts. |
| `kintai\Contract\Data\ShiftTypeRepositoryInterface` | stable | Types de shift. |
| `kintai\Contract\Data\UserShiftTypeRateRepositoryInterface` | stable | Taux horaires individuels. |
| `kintai\Contract\Data\AppSettingsRepositoryInterface` | stable | Paramètres de l'instance. |
| `kintai\Contract\Database\Migration` | stable | Classe de base des migrations du bundle. |
| `kintai\Contract\Services\AuditLogger` | stable | Journal d'activité. |
| `kintai\Contract\Services\NotificationService` | stable | Notifications (et push). |
| `kintai\Contract\Services\TranslationService` | stable | Traductions. |
| `kintai\Contract\Services\ImageCompressionService` | stable | Compression d'images. |
| `kintai\Contract\Services\Mailer` | stable | Envoie un e-mail par le transport configuré de l'instance : `send($to, $subject, $html, $attachmentPaths)` (contrat 1.15). |
| `kintai\Contract\Services\PdfCjkFontResolver` | stable | Police japonaise des documents mPDF : `PdfCjkFontResolver::applyTo($mpdfConfig)` (contrat 1.16). |
| `kintai\Contract\Services\Sales` | stable | Ventes quotidiennes d'un magasin, lues auprès des fournisseurs de ventes (contrat 1.14, voir [Points d’extension des bundles](Points-d-extension-des-bundles)). |
| `kintai\Contract\Services\ShiftWageCalculator` | stable | Coût d'un shift (source unique du calcul de paie). |
| `kintai\Contract\Services\ShiftServiceInterface` | **provisoire** | Création de shifts ; remplacée par une API d'écriture ciblée. |
| `kintai\Contract\Services\StoreStatsServiceInterface` | **provisoire** | Statistiques de magasin ; remplacées par des fournisseurs. |
| `kintai\Contract\View\ViewRenderer` | stable | Rend les vues du bundle. |
| `kintai\Contract\View\Components\Badge` | stable | Composant d'interface (`Badge`). |
| `kintai\Contract\View\Components\Button` | stable | Composant d'interface (`Button`). |
| `kintai\Contract\View\Components\Card` | stable | Composant d'interface (`Card`). |
| `kintai\Contract\View\Components\EmptyState` | stable | Composant d'interface (`EmptyState`). |
| `kintai\Contract\View\Components\FilterBar` | stable | Composant d'interface (`FilterBar`). |
| `kintai\Contract\View\Components\Flash` | stable | Composant d'interface (`Flash`). |
| `kintai\Contract\View\Components\Form` | stable | Composant d'interface (`Form`). |
| `kintai\Contract\View\Components\Modal` | stable | Composant d'interface (`Modal`). |
| `kintai\Contract\View\Components\Pagination` | stable | Composant d'interface (`Pagination`). |
| `kintai\Contract\View\Components\Table` | stable | Composant d'interface (`Table`). |
| `kintai\Contract\View\Components\UserPicker` | stable | Liste d’employés à cocher, avec recherche (contrat 1.29). |
| `kintai\Contract\Services\UserSelection` | stable | Les employés actifs d’un magasin à proposer dans un `UserPicker`, et la validation de ceux reçus (contrat 1.29). |

## Fonctions globales utilisables (contrat 1.24)

Un bundle ne peut appeler que les fonctions globales déclarées dans `src/Contract/functions.php` (`__`, `csrf_field`,
`csrf_token`, `csp_nonce`, `route_url`, `base_url`, `back_url`, `safe_redirect_path`, `store_segment`, `employee_segment`,
`route_segment`, `bundle_asset`, `translation_or`, `user_locale`, `month_label`, `date_label`, `format_currency`,
`currency_symbol`, `store_currency_style`, `style_class`, `inline_styles` ; provisoires : `bundle_asset_path`,
`storage_path`). Toute autre fonction globale du Core est interne et peut changer sans préavis.
`ContractUsageScanner::functionViolations()` (utilisé par le `ContractTest` du bundle) signale tout appel à une
fonction qui n'est ni celle de PHP, ni déclarée, ni définie par le bundle. N'incluez pas non plus un partiel de vue du Core :
fournissez le vôtre.

---
Voir aussi : [Créer un bundle](Creer-un-bundle), [Contrat de bundle](Contrat-de-bundle)
