# Dépannage

🌐 [English](Troubleshooting) · **Français** · [日本語](トラブルシューティング)

**Qui :** la personne qui héberge Kintai. Commencez toujours par les journaux : `storage/logs/error.log` et la page du journal d'activité.

| Symptôme | Cause probable | Que faire |
|---|---|---|
| Page blanche / HTTP 500 | erreur PHP, extension manquante, dossier non inscriptible | lisez `storage/logs/error.log` ; vérifiez PHP 8.3+, extensions `pdo_sqlite`/`pdo_mysql`, `mbstring`, `gd`, `intl`, `curl`, `openssl` ; rendez `storage/` inscriptible |
| L'installateur dit « déjà installé » | `storage/installed.lock` existe | normal ; pour réinstaller, supprimez le verrou et `config/database.local.php` **uniquement sur une instance jetable** |
| Nouvelle fonction absente après une mise à jour | migrations non appliquées | lancez `php scripts/db-migrate.php` ; la page de mise à jour le fait automatiquement |
| Styles ou scripts périmés | cache du navigateur / service worker | rechargement forcé une fois ; l'application renouvelle son cache à chaque version |
| E-mails non reçus | réglages SMTP, pas d'URL publique, spam | [E-mail et push](E-mail-et-push) ; Paramètres › Notifications montre l'état du canal ; envoyez le test |
| Le push navigateur n'arrive jamais | pas en HTTPS, extension manquante, permission refusée, iPhone hors application installée | même page ; régénérez les clés VAPID en dernier recours |
| Google Calendar ne se met pas à jour | `calendar-sync` non planifiée, jeton révoqué, projet en « Test » | [Agendas](Agendas-iCal-et-Google-Agenda) ; regardez la dernière synchro et l'erreur dans l'onglet du profil |
| « Invalid client » au test Google | ID client / secret erronés | recopiez-les depuis la console Google Cloud |
| Une tâche planifiée ne fait rien | mauvais chemin/binaire PHP, jeton manquant | lancez `php scripts/cron.php <tâche>` à la main et lisez la sortie ([Tâches planifiées](Taches-planifiees)) |
| Un bundle ne s'installe pas | pas d'Internet depuis le serveur, contrat incompatible, limite du plan | le marché affiche la phrase qui l'explique ; mettez le Core à jour ou obtenez une licence |
| Un bundle est « mis en quarantaine » dans Admin › Bundles | le bundle a provoqué une erreur fatale PHP au chargement (par exemple une méthode abstraite manquante) : Kintai l'a mis de côté plutôt que de tomber à chaque requête | installez une version corrigée du bundle : la quarantaine ne vaut que pour la version fautive. En dernier recours, retirez le bundle de `storage/bundles/installed.json` |
| 403 sur une page que vous devriez voir | rôle non attribué | voir [Rôles et permissions](Roles-et-permissions) (un Owner a besoin d'une attribution de rôle, pas seulement du drapeau admin) |
| Impossible d'envoyer des images | `upload_max_filesize`, `gd` absent | relevez les limites PHP ; activez `gd` |

Toujours bloqué ? Ouvrez une issue sur GitHub avec l'extrait de journal et votre version de Kintai (Paramètres › Mise à jour).
