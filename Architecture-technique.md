# Architecture

🌐 [English](Architecture) · **Français** · [日本語](アーキテクチャ)

**Qui :** les développeurs et les hébergeurs curieux. Cette page explique comment Kintai est construit. Pour le détail de chaque pièce : [Stratégie base de données](Strategie-base-de-donnees), [Vue d'ensemble sécurité](Vue-d-ensemble-securite), [Contrat de bundle](Contrat-de-bundle) et [Créer un bundle](Creer-un-bundle).

## En une phrase

Kintai est un **framework MVC PHP 8.3 sur mesure** — ni Laravel, ni Symfony. Le seul paquet de framework est `illuminate/database` (Eloquent), utilisé uniquement comme ORM. Les pages sont des vues PHP rendues côté serveur, avec du CSS et du JavaScript natifs modulaires : **pas de bundler, pas d'étape de build**.

## Une instance, un client

Kintai n'est pas un SaaS mutualisé. Chaque Owner a **sa propre instance et sa propre base de données** ; un orchestrateur central provisionne, met à jour et sauvegarde ces instances. Plusieurs magasins d'un même Owner partagent la base, donc le reporting multi-magasins est natif. Voir [Multi-Tenancy](Multi-locataire).

## Cycle de vie d'une requête

`public/index.php` est l'unique contrôleur frontal. Il construit `kintai\Core\Application`, qui :

1. crée le `Container` d'injection de dépendances et le `Router` ;
2. enregistre les fournisseurs de services du Core, dans l'ordre : `DatabaseServiceProvider`, `RepositoryServiceProvider`, `AuthServiceProvider`, `AppServiceProvider`, `LicenseServiceProvider`, `BundleServiceProvider` ;
3. charge `config/app.php`, `config/middleware.php` et `config/routes.php` (la table des routes, construite avec `$router` et `$container` injectés) ;
4. démarre les fournisseurs, puis le `BundleManager` ;
5. pour chaque requête, trouve la route correspondante, exécute les middlewares globaux plus ceux de la route via le `MiddlewarePipeline`, puis appelle `[ClasseContrôleur, méthode]`, résolu depuis le conteneur avec ses dépendances de constructeur ;
6. traduit les exceptions en réponses dans `Application::handleException()` : validation → 422, méthode non autorisée → 405 (avec un en-tête `Allow`), toute `HttpException` → son propre statut, tout le reste → 500 et une ligne dans `storage/logs/error.log` et dans le journal en base. La sortie JSON ou HTML dépend de `Request::wantsJson()`.

Les middlewares globaux, dans l'ordre : session, se souvenir de moi, en-têtes de sécurité, limite de débit de l'API, langue, CSRF, paramètres de l'application, mode maintenance, rappel de mot de passe, variables de vue des bundles, notifications.

## Les couches

| Couche | Où | Règle |
|---|---|---|
| Contrôleurs | `src/UI/Controller/Web/…` (HTML, par domaine), `src/UI/Controller/Api/V1/` (JSON) | `final class`, injection par constructeur, `method(Request $request): Response` ; paramètres de route lus avec `$request->param('nom')` |
| Vues | `src/UI/View/` | Gabarits PHP rendus par `kintai\UI\ViewRenderer` ; pas de `style` ni de gestionnaire d'événement en ligne |
| Services | `src/Core/Services/` | Logique métier transverse : e-mail, PDF, iCal, notifications, journal d'audit, salaires, import Excel, statistiques, sauvegardes, mises à jour |
| Repositories | `src/Core/Repositories/*Interface.php` + `Database*Repository` | La **seule** porte d'accès à la base ; liés dans `RepositoryServiceProvider` |
| Modèles | `src/Domain/Eloquent/` | `final`, `$guarded = []`, pas de timestamps, relations et casts uniquement |

Les contrôleurs et les services dépendent des **interfaces** de repository, jamais d'un repository concret ni d'un modèle.

## URL lisibles

Les magasins et les employés sont désignés par un segment lisible, pas par un id : `/admin/stores/<nom ou slug>/edit`, `/admin/users/<numéro d'employé>/edit`. Les routes déclarent des paramètres typés (`{id:store}`, `{uid:employee}`) ; le routeur reconvertit le segment en id *avant* les middlewares de route, si bien que les contrôleurs lisent toujours un id numérique. Les anciens ids et les anciens slugs sont résolus et redirigés (301) vers l'adresse canonique ; les segments inconnus ne reçoivent de réponse qu'après les contrôles d'autorisation, donc rien ne fuite vers les visiteurs. L'API, les URL iCal et les chaînes de requête ne sont pas concernées.

## Les bundles

Le Core couvre les **shifts, les utilisateurs et les magasins** plus l'infrastructure partagée : authentification, langues, notifications, paramètres, tâches planifiées. Tout le reste est un [bundle](Catalogue-des-bundles), qui vit dans **son propre dépôt Git** (`kintai-bundle-{slug}`), versionné séparément et installé depuis le catalogue de bundles. Le Core ne contient aucun code d'un bundle officiel.

- **Contrat.** Un bundle étend `kintai\Core\BundleContract\Bundle` et ne parle au Core qu'à travers l'espace de noms versionné `kintai\Contract` : il *déclare* ce qu'il apporte (entrées de menu, groupes de permissions, fonctionnalités par magasin, widgets du tableau de bord, actions, sections de formulaire de shift, types de notification, tâches planifiées, écouteurs d'événements, fenêtres de page) et *implémente des fournisseurs* que le Core interroge (demandes en attente, absences, pointages, ventes, échanges). Un changement incompatible du contrat est un événement documenté. Voir [Contrat de bundle](Contrat-de-bundle).
- **Découverte.** Au démarrage, `BundleDiscoveryService` fusionne les bundles installés sous `storage/bundles/{slug}/{version}/` (d'après chaque `bundle.json`) avec un ancien balayage de `src/Bundles/` (vide ici, gardé pour un bundle tiers déposé à la main).
- **Installation.** Un Owner ajoute un ou plusieurs **registries** (l'URL d'un `registry.json` statique) ; `BundleInstallerService` télécharge la release GitHub taguée d'un bundle, vérifie son manifeste et le commit épinglé, puis l'active. Kintai n'exécute jamais `git` pour cela, donc cela fonctionne sur un hébergement mutualisé.
- **Activation.** `FeatureManager` décide si un bundle découvert se charge. Les Owners activent les bundles dans **Paramètres › Bundles** (stocké dans `app_settings.enabled_bundles`), avec repli sur `config/license.php` quand rien n'est stocké. Chaque magasin peut ensuite désactiver des fonctionnalités une à une. Les vues vérifient `BundleManager::isActive()`, jamais le seul drapeau stocké, si bien qu'un drapeau resté pour un bundle désinstallé ne peut pas casser les pages.
- **Officiel ou non.** `config/official-bundles.php` est la seule source de « maintenu par le projet » ; tout le reste est signalé comme tiers.
- **Isolation.** `ExtensionRegistry` collecte les contributions des bundles actifs ; un bundle défaillant ne perd que les siennes, et l'erreur est journalisée.
- **Conséquence.** Désactiver ou désinstaller un bundle retire tout ce qu'il apporte, y compris les données que le Core lisait via ses fournisseurs : sans Congés, le planning n'avertit plus des congés ; sans Pointage, le Core ne voit aucun pointage. Ses tables et ses données restent dans la base.

## Limites de la formule

La formule gratuite est appliquée localement, sans appel réseau : **1 magasin actif, 15 employés actifs, 4 bundles actifs** (`PlanLimitService`). Créer un magasin ou un employé au-delà de la limite déclenche un 403 ; un bundle installé au-delà l'est mais désactivé. Une licence payante porte ses propres limites (par dimension ; une valeur absente signifie illimité) et est vérifiée par `LicenseClientService`, qui ne contacte le serveur de licences qu'une fois qu'un Owner a saisi une clé. Voir [Bundles](Modules-bundles#plan-et-licence).

## Interface

Vues PHP rendues côté serveur ; CSS dans `public/assets/css/src/{components,features}` importé depuis `app.css` ; modules JavaScript dans `public/assets/js/modules/`. La version de cache-busting des ressources est calculée automatiquement à partir des dates des fichiers, et des en-têtes `no-cache` forcent les navigateurs à revalider. Kintai est une **PWA** installable (page hors ligne, service worker servi par une route à `/sw.js`). Les scripts exigent le nonce par requête : voir [Vue d'ensemble sécurité](Vue-d-ensemble-securite).

## API et intégrations

`/api/v1/*` est une API REST versionnée et sans état, avec jetons Bearer — voir [Référence API](Reference-API). Les employés ont des flux **iCal** personnels protégés par jeton et peuvent lier Google Agenda ([Agendas](Agendas-iCal-et-Google-Agenda)). Le travail planifié passe par `scripts/cron.php` ou par des URL protégées par jeton ([Tâches planifiées](Taches-planifiees)).

## Scripts en ligne de commande

Tous démarrent l'application complète et s'exécutent sans interface : `db-migrate.php`, `cron.php`, `create-cron-token.php`, `provision.php`, `seed-demo-data.php`, `check-translations.php`, `check-wiki.php`, `new-bundle.php` (générateur de bundle), `export-contract.php`, `set-release-version.php`, et les tests de fumée de `scripts/ci/`.

---
Voir aussi : [Stratégie base de données](Strategie-base-de-donnees), [Vue d'ensemble sécurité](Vue-d-ensemble-securite), [Multi-Tenancy](Multi-locataire)
