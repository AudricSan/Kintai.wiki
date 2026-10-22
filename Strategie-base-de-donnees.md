# Stratégie base de données

🌐 [English](Database-Strategy) · **Français** · [日本語](データベース戦略)

**Qui :** les développeurs.

## Vue d'ensemble

Kintai utilise **Eloquent** (`illuminate/database`) comme unique couche d'accès aux données. Il fonctionne sur **SQLite** (par défaut, rien à installer, un seul fichier) ou **MySQL / MariaDB** (plus de concurrence en écriture, hébergement existant), choisis par `config/database.php` et `config/database.local.php`. Le code est indépendant du pilote.

## Modèles

`src/Domain/Eloquent/` contient les modèles `final` du Core (38 fichiers, `Casts/` compris). Ils suivent tous le même schéma : `$guarded = []`, `$timestamps = false`, et rien d'autre que des relations et des casts. Ils couvrent :

- **Personnes et lieux :** `User`, `Store`, `StoreUser`, `RouteSlug`
- **Rôles :** `Role`, `RoleAssignment`, `RolePermission`
- **Planning :** `Shift`, `ShiftType`, `ShiftTypeStore`, `ShiftDeletionLog`, `Availability`
- **Paie :** `UserShiftTypeRate`, `StoreDeductionSetting`
- **Réglages de magasin :** `StoreFeature`, `StoreImportSetting`, `ImportAlias`
- **Tableau de bord et navigation :** `UserDashboardPref`, `UserDashboardLayout`, `RoleDashboardLayout`, `UserNavPref`
- **Notifications :** `Notification`, `NotificationPreference`, `WebPushSubscription`, `DevicePushToken`
- **Agendas :** `IcalToken`, `CalendarConnection`, `CalendarEventLink`, `CalendarSyncQueueItem`
- **Accès et système :** `ActivityEntry`, `AppSetting`, `ApiToken`, `CronToken`, `PasswordResetToken`, `RememberToken`
- **Bundles :** `InstalledBundle`, `BundleRegistry`

`ls src/Domain/Eloquent/` donne toujours la liste à jour. **Chaque bundle possède ses propres modèles, repositories et tables** ; ils vivent dans le bundle, pas ici. Les traductions ne sont pas en base : elles sont lues depuis `lang/*.json` ([Journal d'activité et paramètres](Journal-d-activite-et-parametres#langues)).

## Repositories

`src/Core/Repositories/` contient 31 interfaces, liées à des implémentations `Database*Repository` dans `RepositoryServiceProvider` (un bundle lie les siennes dans son propre fournisseur). Les contrôleurs et les services dépendent de l'**interface seule** et n'utilisent jamais directement un modèle ni un repository concret. Quand vous ajoutez une fonctionnalité qui stocke des données : écrivez l'interface, l'implémentation, puis liez-les.

## Migrations

Des fichiers PHP, **un seul fichier pour les deux pilotes** — pas de SQL brut, pas de doublons par pilote.

- **Où :** `database/migrations/php/` (101 fichiers). Les bundles embarquent leurs propres migrations, exécutées par `BundleMigrationRunner`.
- **Format :** `return new class(...) extends kintai\Core\Database\Migration` avec `up()` et `down()`.
- **Idempotentes :** protégez avec `hasTable()` / `hasColumn()` pour qu'une ré-exécution soit sans effet.
- **Exécution :** `php scripts/db-migrate.php` (appliquer) ou `--dry-run` (lister les migrations en attente du Core et des bundles). L'installateur web, le provisionneur et la mise à jour intégrée les lancent aussi. `MigrationRunner` enregistre les fichiers appliqués dans une table `migrations`.

Les nouvelles instances doivent être correctes dès leur création : corrigez d'abord le schéma dans la migration qui le crée, et n'ajoutez une migration d'alignement que pour les instances qui existent déjà.

## SQLite et les cascades

SQLite **n'applique pas** `ON DELETE CASCADE` ici. Les repositories suppriment explicitement les lignes dépendantes, si bien que le comportement est identique sur les deux pilotes. Quand vous écrivez un repository qui supprime une ligne parente, supprimez vous-même ses enfants.

## Sauvegarde et portabilité

`BackupService` fait un zip de la base (fichier SQLite, ou export SQL pour MySQL) plus les fichiers envoyés — voir [Sauvegardes et mises à jour](Sauvegardes-et-mises-a-jour). Chaque client étant une base autonome, passer en auto-hébergement se résume au dump plus les fichiers de Kintai.

---
Voir aussi : [Architecture](Architecture-technique), [Multi-Tenancy](Multi-locataire), [Installation](Installer-Kintai)
