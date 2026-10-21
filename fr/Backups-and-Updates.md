# Sauvegardes et mises à jour

🌐 [English](../Backups-and-Updates) · **Français** · [日本語](../ja/Backups-and-Updates)

Les pages admin Sauvegardes et Mises à jour ont été séparées en deux onglets distincts : **Sauvegardes** (`/admin/backup`, création/restauration/suppression) et **Mises à jour** (`/admin/update`, l'interface de mise à jour automatique).

## Sauvegardes

`BackupService` :
- **Créer** — zippe soit `storage/app/database.sqlite` (SQLite) soit un dump MySQL fait main (`SHOW TABLES`/`SHOW CREATE TABLE`/`INSERT INTO ... VALUES`, pas `mysqldump`), plus `storage/uploads` et un fichier de métadonnées, dans `storage/backups/backup_<timestamp>.zip`.
- **Rétention** — `enforceRetention()` supprime les sauvegardes les plus anciennes au-delà du `backup_max_keep` configuré (voir [Paramètres de l'app](Activity-Log-and-Settings#paramètres-de-lapp)).
- **Restaurer** — crée automatiquement une sauvegarde de sécurité d'abord, puis extrait et rejoue le zip cible (DB + uploads).
- **Snapshot de code** — séparément, `createCodeSnapshot()` zippe toute l'arborescence de l'app (hors `storage/`, `vendor/`, `.git/`) comme filet de sécurité avant mise à jour.

## Mise à jour automatique

`GithubUpdateService` orchestre les mises à jour depuis les GitHub Releases (voir [Publier une version](Releasing-a-Version) pour le côté publication) :

1. `checkLatestRelease()` compare le dernier tag de Release GitHub à la version installée (`config/app.php`).
2. `applyUpdate()` : créer sauvegarde de sécurité + snapshot de code → télécharger le zipball de la release → extraire → synchroniser les fichiers (copie les fichiers nouveaux/modifiés, supprime les fichiers retirés de la release, tout en **ne touchant jamais** `storage/`, `vendor/`, `.git/`, `config/database.local.php`, ou `.env`) → exécuter les migrations en attente → exécuter conditionnellement `composer install` si `composer.lock` a changé (best-effort ; un échec est traité comme non fatal, contournant une instabilité documentée de `proc_open` sous Windows/Apache).
3. La progression est streamée vers l'UI admin ; un fichier manifeste suit ce qui a été installé pour qu'une future mise à jour sache quoi nettoyer si un fichier disparaît de la release.

## Jobs planifiés

Les sauvegardes automatiques et les autres travaux récurrents passent par les tâches planifiées (`backup`, `log-purge`, `license-check`, `notification-purge`, `system-notifications`, `calendar-sync`, plus celles des bundles comme `auto-validate`). Lancées par `php scripts/cron.php <tâche>` ou `/cron/run/<tâche>?token=…` : voir [Tâches planifiées](Scheduled-Tasks). Une sauvegarde automatique échouée ou trop ancienne (plus de 2 jours) déclenche une alerte système pour les Owners ([Notifications](Notifications)).

---
Voir aussi : [Publier une version](Releasing-a-Version), [Stratégie base de données](Database-Strategy)
