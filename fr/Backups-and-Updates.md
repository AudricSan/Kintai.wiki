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

- **`auto-validate`** — le seul job cron réellement branché à une route HTTP live aujourd'hui : `GET /cron/auto-validate`, authentifié par un simple paramètre `?token=SECRET` comparé à la variable d'environnement `CRON_SECRET` (pas une auth Bearer/token API). Exécute `DailyReportAutoValidateService` — voir [Rapports journaliers](Daily-Reports-and-HR-Documents#rapports-journaliers-bundle).
- **`backup`** — un mécanisme plus moderne `CronRunner`/`CronJobInterface`/`CronToken` existe en code (`BackupJob` entièrement implémenté, supporte une auth façon Bearer contre une table `cron_tokens` dédiée, tokens scopés par job et expirants) — **mais il n'est branché à aucune route aujourd'hui**. Il n'y a pas de `/cron/backup` (ou `/api/v1/cron/...`) live ; seuls des tests unitaires exercent `CronRunner` directement. Pour des sauvegardes planifiées aujourd'hui, déclenchez-les via l'UI admin authentifiée ou automatisez la route web `admin.backup.create`.

---
Voir aussi : [Publier une version](Releasing-a-Version), [Stratégie base de données](Database-Strategy)
