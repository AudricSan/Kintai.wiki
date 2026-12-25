# Sauvegardes et mises à jour

🌐 [English](Backups-and-Updates) · **Français** · [日本語](バックアップとアップデート)

**Qui :** l'Owner. **Où :** **Système › Paramètres**, onglets **Sauvegardes** et **Mises à jour**.

## Sauvegardes

### Ce que contient une sauvegarde

Une sauvegarde est un fichier `.zip` dans `storage/backups/` qui contient :

- la **base de données** (le fichier SQLite, ou un export SQL pour MySQL) ;
- tous les **fichiers envoyés** (`storage/uploads/` : photos, documents…) ;
- un petit fichier de notes avec la date, votre commentaire et le type de base.

Elle ne contient **pas** les fichiers du programme, votre `.env`, `config/database.local.php`, ni les bundles installés sous `storage/bundles/`. Conservez-les séparément (voir [Déploiement](Deploiement)).

### Créer, télécharger, supprimer

- **Créer une sauvegarde** — saisissez éventuellement une note avant. La liste affiche fichier, date, taille, note.
- **Téléchargez** un fichier pour en garder une copie hors du serveur. Faites-le régulièrement : une sauvegarde stockée uniquement sur le même serveur ne vous protège pas de la perte du serveur.
- **Supprimez** un fichier, ou **tout supprimer**.

### Sauvegardes automatiques

Cochez **Sauvegarde automatique (cron)** et choisissez **Nombre max de sauvegardes** (`0` = illimité ; les plus anciennes sont supprimées automatiquement). Les sauvegardes sont faites par la [tâche planifiée](Taches-planifiees) `backup`, qui doit donc être programmée. Si la dernière sauvegarde automatique a échoué ou date de plus de deux jours, les Owners reçoivent une [notification](Centre-de-notifications) système.

La limite de rétention ne concerne que les fichiers nommés `backup_…`. Les archives « code avant mise à jour » créées pendant les mises à jour (ci-dessous) ne sont jamais supprimées automatiquement — supprimez-les de temps en temps, elles peuvent être volumineuses.

**Bandeau « stockage limité ».** Quand l'espace libre du serveur passe sous 1 Go ou sous 10 % du disque, un bandeau en haut de chaque page prévient **l'Owner uniquement** que le stockage commence à être limité : espace libre, total, espace occupé par les sauvegardes, et un lien **Gérer les sauvegardes**. Il disparaît tout seul dès que de l'espace est libéré et ne fait qu'informer — rien n'est supprimé. Téléchargez les sauvegardes à garder, puis supprimez les anciennes, en particulier les archives « code avant mise à jour ».

### Copie hors serveur

Les sauvegardes restent sur le même serveur que Kintai : si le serveur est perdu, elles le sont aussi. Pour en garder une copie ailleurs sans confier de secret de stockage tiers au serveur, un script sur **votre PC Windows** télécharge chaque jour la dernière sauvegarde.

1. Sur le serveur, créez un jeton réservé à cette tâche : `php scripts/create-cron-token.php --user-id=1 --job=backup-download`. Un jeton « toutes tâches » (par exemple celui d'un planificateur externe) est **refusé** par cette tâche.
2. Sur votre PC, enregistrez le jeton dans une variable d'environnement utilisateur (jamais dans un script ou un fichier) : `[Environment]::SetEnvironmentVariable('KINTAI_BACKUP_TOKEN', '<jeton>', 'User')`.
3. Planifiez une fois par jour `scripts/fetch-backup.ps1 -Url https://votre-site -Destination D:\KintaiBackups [-Keep 14]` (l'en-tête du script donne un exemple `Register-ScheduledTask`). Il fonctionne avec Windows PowerShell 5.1 et PowerShell 7.

Le script envoie le jeton dans un en-tête `Authorization: Bearer`, ne télécharge que s'il y a du nouveau, vérifie que le fichier est une archive lisible, puis garde les `-Keep` copies les plus récentes. La page **Sauvegardes** affiche la date de la dernière copie hors serveur ; dès qu'une première copie a été faite, les Owners reçoivent une [notification](Centre-de-notifications) système si aucune n'a été récupérée depuis plus de deux jours.

Le ZIP contient des données personnelles (base et fichiers envoyés) : gardez le dossier de destination privé. Pour **restaurer** une copie de votre PC, redéposez-la dans `storage/backups/` (FTP sur un mutualisé), puis utilisez **Restaurer** sur la page.

### Restaurer

Cliquez sur **Restaurer** sur un fichier et confirmez. La restauration **écrase la base et les fichiers envoyés actuels** ; Kintai fait d'abord une nouvelle sauvegarde marquée `[auto]` pour que vous puissiez revenir en arrière.

### Réinitialiser l'application

En bas de l'onglet Sauvegardes, **Réinitialisation de l'application** efface des données. Une sauvegarde complète est toujours créée et proposée au téléchargement avant. Deux niveaux :

- **Réinitialiser les données** — vide les données métier. Vous choisissez ce que vous gardez : *Stores, équipes et réglages associés*, *Types de shifts et taux horaires*, *Préférences d'affichage*.
- **Réinitialisation complète (usine)** — supprime aussi votre compte et l'installation ; vous repassez par l'[installateur web](Installer-Kintai).

À n'utiliser que sur une instance de test.

## Mises à jour

**Où :** onglet **Mises à jour**. Kintai se met à jour tout seul depuis les Releases GitHub ; rien à télécharger à la main.

### Canal de mise à jour

**Canal de mise à jour** décide des versions proposées :

| Canal | Pour |
|---|---|
| **Release** | Versions stables — à utiliser en production |
| **Bêta** | Fonctionnalités en cours de finalisation |
| **Alpha** | Changements les plus récents, peut casser |

Changer de canal demande confirmation. Le détail de la numérotation des versions : [Publier une version](Publier-une-version).

### Mettre à jour

L'onglet affiche votre **version actuelle**, la **dernière version disponible** avec ses notes de version (« Voir plus » ouvre les notes complètes) et les éventuelles **migrations en attente**.

1. Cliquez sur **Mettre à jour maintenant** et confirmez.
2. Kintai active le **mode maintenance**, fait une sauvegarde complète (base, fichiers, code), télécharge l'archive de la release et la **vérifie** (somme de contrôle SHA-256, et correspondance avec le tag et le commit publiés sur GitHub — une release qui échoue est refusée), remplace les fichiers du programme et les bibliothèques fournies (`vendor/` ; Kintai n'exécute jamais Composer sur votre serveur), lance les migrations de la base puis désactive le mode maintenance. Une barre de progression montre chaque étape.
3. Votre `.env`, `config/database.local.php`, `storage/` (base, fichiers envoyés, sauvegardes, bundles) et `vendor/` ne sont **jamais touchés** ; les fichiers qui ont disparu de la release sont supprimés. Les fichiers de langue de `lang/` viennent de la release : réappliquez ensuite vos modifications de traduction.
4. Si des **bundles sont incompatibles** avec la nouvelle version, l'onglet les liste pour que vous puissiez les mettre à jour depuis le [catalogue](Modules-bundles).

Si des migrations sont en attente après que vous avez copié des fichiers vous-même, l'onglet propose **Exécuter les migrations** ; c'est aussi possible en ligne de commande, voir [Installation](Installer-Kintai#appliquer-les-migrations-à-la-main).

### Si une mise à jour échoue

Le mode maintenance est levé, l'erreur est affichée et écrite dans le [journal d'activité](Journal-d-activite-et-parametres). Restaurez la sauvegarde faite juste avant (onglet Sauvegardes) ou l'archive « code avant mise à jour » si les fichiers du programme sont abîmés, puis réessayez. Voir [Dépannage](Depannage).

---
Voir aussi : [Tâches planifiées](Taches-planifiees), [Publier une version](Publier-une-version), [Stratégie base de données](Strategie-base-de-donnees)
