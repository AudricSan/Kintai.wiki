# Journal d'activité et paramètres

🌐 [English](../Activity-Log-and-Settings) · **Français** · [日本語](../ja/Activity-Log-and-Settings)

## Journal d'activité

Modèle `ActivityEntry` (table `activity_log`), visualisé sur `/admin/activity` — filtrable par niveau, canal, action, type de ressource, utilisateur, magasin, plage de dates, et texte libre, paginé 100/page. Un onglet séparé suit le fichier brut `storage/logs/error.log` directement (distinct du journal d'activité en base).

Les actions journalisées couvrent quasiment toutes les opérations d'écriture de l'app : rapports journaliers, rapports RH, messages, feedback, photos de magasin, éditions de langue/traduction, régénération de token iCal, exports PDF/iCal, imports Excel de shifts, changements de paramètres propriétaire, et plus.

## Paramètres de l'app

Malgré un modèle sous-jacent nommé `AppSetting` (une table clé/valeur générique), la page admin réelle est **Owner Settings** (`/admin/owner-settings`, réservée `is_admin`). Configurable aujourd'hui : `app_subtitle` (nom d'entreprise affiché sous le branding « Kintai »), `app_login_notice` (message sur la page de login), `app_support_email`, `backup_max_keep` (0–365), `backup_auto_enabled`. Le même magasin clé/valeur alimente aussi des paramètres spécifiques à des fonctionnalités ailleurs (ex. `photo_retention_days`/`photo_cleanup_delay` pour les [photos de magasin](iCal-and-Store-Photos#photos-de-magasin)).

## Langues / traductions

`/admin/languages` (réservé `is_admin`) gère la liste des langues configurées (ajouter/définir par défaut/activer-désactiver/supprimer — impossible de désactiver ou supprimer la langue par défaut actuelle, ni de supprimer la dernière langue active).

L'**édition des traductions est réellement basée sur des fichiers JSON**, pas une table en base : `JsonTranslationRepository` lit/écrit `lang/{locale}.json` (plus `lang/languages.json` pour la liste des langues), formaté proprement avec des clés triées. La page « éditer » paginer/recherche les clés de traduction pour une langue et permet d'ajouter/modifier/supprimer une seule clé via AJAX (validée contre `^[a-z0-9_.]+$`).

## Feature Flags et Bundles

Les bundles sont auto-découverts (`BundleDiscoveryService` scanne `src/Bundles/*/` — aucun fichier de config ne les liste à la main). Que ce bundle détecté se charge réellement est une question séparée, décidée par `FeatureManager` : au démarrage, `LicenseServiceProvider` y charge `enabled_features`, avec repli sur le tableau `enabled_features` de `config/license.php` si rien n'est défini pour l'instance, et `BundleServiceProvider` ne monte les routes/services d'un bundle que si sa clé de fonctionnalité y est activée.

**Les Owners activent/désactivent les bundles dans l'app depuis `/admin/bundles`** (`BundleSettingsController`), stocké par instance dans `app_settings.enabled_bundles` — aucune édition de fichier de config ni redémarrage nécessaire pour un bundle normal (officiel). `config/official-bundles.php` liste les slugs des bundles réellement maintenus par le projet Kintai ; tout bundle détecté mais absent de cette liste apparaît sur `/admin/bundles` signalé comme tiers, avec un avertissement indiquant qu'il n'est pas maintenu par le projet principal. C'est un interrupteur différent, à granularité plus large, que les [feature toggles par magasin](Managing-Stores#paramètres-de-magasin-tables-séparées-même-formulaire), qui permettent à un magasin de désactiver une fonctionnalité (ex. « messages ») même si son bundle est activé globalement.

---
Voir aussi : [Architecture](Architecture#bundles-modulaires), [Vue d'ensemble sécurité](Security-Overview)
