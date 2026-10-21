# Architecture

🌐 [English](../Architecture) · **Français** · [日本語](../ja/Architecture)

> Source de vérité : [`docs/architecture.md`](https://github.com/AudricSan/Kintai/blob/main/docs/i18n/architecture.fr.md) dans le dépôt (aussi traduit en [EN](https://github.com/AudricSan/Kintai/blob/main/docs/architecture.md)/[JA](https://github.com/AudricSan/Kintai/blob/main/docs/i18n/architecture.ja.md)).

## Conception générale
Kintai suit une architecture MVC modulaire, conçue pour une portabilité et un isolement extrêmes.

### 1. Le modèle « single-tenant orchestré »
Kintai n'est pas un SaaS à infrastructure partagée.
- **Plan de données :** chaque propriétaire (tenant) dispose d'une instance dédiée de l'application et d'une base de données dédiée.
- **Plan de contrôle :** une couche d'orchestration centrale (Kintai SaaS) gère le cycle de vie de ces instances (provisioning, mises à jour, sauvegardes).

### 2. Composants principaux
- **Application cœur :** framework PHP 8.3 sur mesure suivant les principes PSR-12 et SOLID.
- **Router :** router regex sur mesure gérant les routes Web, API et Cron (`src/Core/Router.php`).
- **Container :** conteneur d'injection de dépendances (DI) léger pour la gestion des services (`src/Core/Container.php`), résolvant automatiquement les dépendances du constructeur par indice de type.
- **Middleware :** un pipeline pour les préoccupations transverses (Auth, i18n, Sécurité) — voir `config/middleware.php`.

## Cycle de vie d'une requête
`public/index.php` est l'unique point d'entrée. Il construit `kintai\Core\Application`, qui :
1. Instancie le `Container` et le `Router`.
2. Enregistre les fournisseurs de services cœur dans l'ordre : `DatabaseServiceProvider`, `RepositoryServiceProvider`, `AuthServiceProvider`, `AppServiceProvider`, `LicenseServiceProvider`, `BundleServiceProvider`.
3. Charge `config/app.php`, `config/middleware.php` et `config/routes.php`.
4. Démarre les fournisseurs, puis démarre le `BundleManager`.
5. À chaque requête : résout la `Route` correspondante, exécute `middleware global + middleware de route` via `MiddlewarePipeline`, puis appelle `[ClasseContrôleur, méthode]` résolu depuis le container.
6. Les exceptions sont centralement traduites en réponses dans `Application::handleException()` — voir [Référence API](API-Reference#format-derreur) pour les formats JSON exacts.

## Couche de données
Voir [Stratégie base de données](Database-Strategy) pour la vue d'ensemble — Eloquent uniquement, pattern repository, SQLite/MySQL.

## Bundles modulaires
Les fonctionnalités sont séparées en **Core** (toujours actif) et **Bundles** (`src/Bundles/*/`) — les deux font partie de ce dépôt AGPL-3.0, rien n'est verrouillé derrière une licence séparée. Toute fonctionnalité au-delà du cœur toujours actif est livrée sous forme de bundle : Messaging, Daily Reports, Store Photos, Time Off, Shift Swaps, Open Shifts (prises en charge de shift), Resignation Report, Salary Report, Hiring Report, Feedback, et Timeclock — le Core se limite désormais à Shift, User, et Store plus l'infrastructure transverse (auth, i18n, notifications, réglages, cron, ...).

- **Découverte :** `BundleDiscoveryService` scanne `src/Bundles/*/` au démarrage et trouve chaque classe `{Nom}\{Nom}Bundle` qui étend `Bundle` — rien n'est codé en dur dans un registre (`config/bundles.php` n'existe plus), donc un bundle tiers n'a qu'à être déposé dans `src/Bundles/` (même convention PSR-4 : `kintai\Bundles\{Nom}\{Nom}Bundle`) pour être détecté.
- **Feature flags :** le chargement effectif d'un bundle détecté est décidé par `FeatureManager`, alimenté par `LicenseServiceProvider` — une question de déploiement, pas de licence. Les Owners activent/désactivent les bundles par instance depuis **`/admin/bundles`** (stocké dans `app_settings.enabled_bundles`), avec repli sur `enabled_features` de `config/license.php` si rien n'est défini. Voir [Feature Flags et Bundles](Activity-Log-and-Settings#feature-flags-et-bundles).
- **Officiel vs tiers :** `config/official-bundles.php` liste les slugs des bundles réellement développés et maintenus par le projet Kintai — seule source de vérité pour cette distinction. `/admin/bundles` signale comme tiers tout bundle détecté mais absent de cette liste, avec un avertissement indiquant qu'il n'est pas maintenu par le projet principal.
- **Système de hooks :** le Core fournit des points d'extension permettant aux bundles d'injecter des éléments UI, des routes API et de la logique (`Bundle::loadRoutesFrom()`, `loadViewsFrom()`).

## Multi-tenancy
Réalisé au **niveau du déploiement**, pas au niveau du code — voir [Multi-Tenancy](Multi-Tenancy).

## Stratégie frontend
- **Rendu côté serveur :** vues PHP natives (`src/UI/View/`), rendues via `kintai\UI\ViewRenderer`.
- **JS & CSS vanilla :** aucune étape de build, aucun framework frontend — `public/assets/css/src/{components,features}/` et `public/assets/js/modules/`.
- **Mobile first :** design responsive pensé pour les employés consultant leur planning en déplacement.

## API & Intégrations
- **API V1 :** une API RESTful (`/api/v1/*`) permettant l'intégration avec des outils tiers — voir la [Référence API](API-Reference) complète.
- **iCal :** calendriers personnels pour les employés, sécurisés par token par magasin — voir [Flux iCal](iCal-and-Store-Photos#flux-ical).

---
Voir aussi : [Stratégie base de données](Database-Strategy), [Multi-Tenancy](Multi-Tenancy), [Vue d'ensemble sécurité](Security-Overview)
