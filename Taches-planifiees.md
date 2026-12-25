# Tâches planifiées

🌐 [English](Scheduled-Tasks) · **Français** · [日本語](定期タスク)

**Qui :** la personne qui héberge Kintai. Certaines fonctions ne sont « à l'heure » que si un planificateur appelle Kintai régulièrement ; les autres marchent quand même, avec moins de promptitude.

## Tâches disponibles

| Tâche | Rôle | Fréquence conseillée |
|---|---|---|
| `backup` | sauvegarde automatique (et rétention) | quotidienne, ex. `0 3 * * *` |
| `backup-download` | fournit la dernière sauvegarde au script `fetch-backup.ps1` de votre PC (copie hors serveur) ; **HTTP seulement, avec un jeton créé pour cette tâche** (`--job=backup-download`), jamais un jeton « toutes tâches » | appelée par le script du PC, quotidienne |
| `log-purge` | supprime les anciennes entrées du journal d'activité | quotidienne |
| `license-check` | revalide la licence | quotidienne |
| `notification-purge` | supprime les notifications lues au-delà du délai de conservation et les abonnements push morts | quotidienne |
| `system-notifications` | alerte les Owners (mise à jour, migrations, sauvegarde, canaux, quota) | toutes les heures |
| `calendar-sync` | envoie les modifications de shifts aux agendas Google liés (file + réconciliation, nouvelles tentatives espacées) | **chaque minute** |
| `auto-validate` | *bundle daily-report* : validation automatique des rapports journaliers | chaque heure |
| `photo-retention` | *bundle store-photos* : archive puis supprime les anciens envois de photos | tous les jours |
| `resignation-deactivate` | *bundle resignation-report* : désactive les comptes à leur date de démission | tous les jours |
| `planning-check-escalate` | *bundle planning-check* : prévient les valideurs à l'échéance | toutes les 5 minutes |

Les bundles peuvent ajouter des tâches ; la liste de votre instance est celle qu'affiche `php scripts/cron.php`. Les noms des tâches du Core sont réservés.

## Avec accès SSH (crontab)

```bash
* * * * * php /var/www/kintai/scripts/cron.php calendar-sync >> /var/log/kintai-cron.log 2>&1
0 3 * * * php /var/www/kintai/scripts/cron.php backup        >> /var/log/kintai-cron.log 2>&1
```

`php scripts/cron.php` seul liste les tâches ; les paramètres supplémentaires se passent en `--cle=valeur`. Le code de sortie est 0 en cas de succès. Le script n'a besoin d'aucun jeton. L'assistant d'installation ([Assistant d'installation](Assistant-d-installation)) affiche ces lignes prêtes à copier pour votre chemin.

## Hébergement mutualisé (sans SSH)

Demandez au planificateur de l'hébergeur d'appeler une URL avec un jeton cron :

```
https://votre-site.example/cron/run/<tâche>?token=VOTRE_JETON
```

Créez un jeton avec `php scripts/create-cron-token.php --job=<tâche>` (ou depuis les pages d'administration). Un jeton est limité à une tâche et peut expirer ; il circule dans l'URL, utilisez donc HTTPS.

## Et si rien n'est planifié ?

Kintai fonctionne quand même. Sans `calendar-sync`, les agendas Google ne sont pas mis à jour ; sans `system-notifications`, les Owners reçoivent les alertes à leur prochaine navigation (au plus une fois par heure) ; sans `planning-check-escalate`, l'alerte de retard part à la première page chargée après l'échéance.

---
Voir aussi : [Installation](Installer-Kintai), [Sauvegardes et mises à jour](Sauvegardes-et-mises-a-jour), [Dépannage](Depannage)
