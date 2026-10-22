# Journal d'activité et paramètres

🌐 [English](Activity-Log-and-Settings) · **Français** · [日本語](活動ログと設定)

## Journal d'activité

**Qui :** les managers et Owners ayant la permission *Magasins › voir*. **Où :** menu **Système › Journal d'activité**.

Le journal répond à « qui a fait quoi, et quand ». Il enregistre les connexions (y compris les échecs), la création et la modification du personnel et des magasins, les shifts (créés, déplacés, supprimés, importés, conflits résolus), les types de shifts, les sauvegardes, les mises à jour, les changements de paramètres, les exports PDF / iCal et la création ou la révocation de jetons API. Chaque ligne indique la date et l'heure, la personne, l'action et l'élément concerné ; ouvrez une ligne pour voir **ce qui a changé** (ancienne valeur → nouvelle valeur) et le contexte technique.

Les filtres s'appliquent instantanément, sans bouton : **niveau**, **canal**, **action**, **utilisateur**, **magasin**, **plage de dates** et recherche libre. Les résultats sont paginés.

- **Export CSV** télécharge les lignes filtrées.
- Une seconde vue affiche la fin du fichier d'erreurs du serveur (`storage/logs/error.log`), utile quand quelque chose échoue. Il est distinct du journal d'activité.
- Les anciennes lignes sont purgées automatiquement (voir *Rétention du journal* plus bas ; la [tâche planifiée](Taches-planifiees) `log-purge` doit tourner).
- **Purger le journal** (Owner uniquement) : un encadré au-dessus des filtres supprime les lignes de plus de 7, 30, 90, 180 ou 365 jours, ou tout, après confirmation. L'espace disque est rendu tout de suite : cela en libère et accélère la page. Exportez d'abord le CSV si vous voulez en garder une copie ; la purge est elle-même enregistrée dans le journal.

## Paramètres

**Qui :** l'Owner uniquement. **Où :** menu **Système › Paramètres**. Les paramètres sont organisés en onglets :

| Onglet | Ce que vous y faites |
|---|---|
| **Paramètres** | Identité de l'organisation et comportement de l'instance (ci-dessous) |
| **Notifications** | État de chaque canal (e-mail, push navigateur, push mobile), notification de test, clés VAPID — voir [E-mail et push](E-mail-et-push) |
| **Agendas** | Connexion Google Agenda pour toute l'instance — voir [Agendas](Agendas-iCal-et-Google-Agenda) |
| **Sauvegardes** | [Sauvegardes, restauration, réinitialisation](Sauvegardes-et-mises-a-jour) |
| **Mises à jour** | [Mises à jour et canal](Sauvegardes-et-mises-a-jour#mises-à-jour) |
| **Langues** | Langues et traductions (ci-dessous) |
| **Bundles** | Activer des bundles, catalogue, registries — voir [Bundles](Modules-bundles) |
| **Rôles** | Voir [Rôles et permissions](Roles-et-permissions) |
| **Licence** | Formule et clé de licence — voir [Bundles](Modules-bundles#plan-et-licence) |

### L'onglet Paramètres

| Réglage | Effet |
|---|---|
| **Nom de l'entreprise** | Affiché sous « Kintai » dans la barre latérale et sur la page de connexion |
| **E-mail de support** | Adresse de contact affichée aux utilisateurs |
| **Adresse et nom d'expéditeur des e-mails** | Expéditeur de tous les e-mails envoyés par Kintai (rapports, notifications, réinitialisation de mot de passe). Vide = l'adresse de `config/mail.php`. En SMTP, le serveur doit accepter cette adresse |
| **Langue de l'instance** | Langue par défaut de tous ceux qui n'ont pas choisi la leur |
| **URL publique de l'instance** | Utilisée dans les liens des e-mails et pour Google Agenda. Si `APP_URL` est défini dans `.env`, il prime et le champ est verrouillé |
| **Apparence** | Mascotte (mélange, Kitsune ou Tanuki), couleur du thème, mode sombre (automatique ou manuel) |
| **Message d'information** | Texte affiché à tous sur la page de connexion ; laissez vide pour ne rien afficher |
| **Mode maintenance** | Bloque toutes les pages pour tout le monde sauf l'Owner, avec votre message. Kintai l'active tout seul pendant les mises à jour |
| **Journal d'accès automatique** | Enregistre aussi chaque requête HTTP dans le journal d'activité (canal « access ») |
| **Rétention du journal (jours)** | Les entrées plus anciennes sont purgées ; `0` conserve tout |
| **Requêtes API par minute** | Limite par jeton API (par IP sans jeton) ; `0` = pas de limite |

Le bandeau de maintenance en haut de l'application ne peut pas être fermé tant que le mode est actif.

### Langues

**Paramètres › Langues** liste les langues disponibles (le français, l'anglais et le japonais sont intégrés).

- **Ajoutez** une langue, **activez / désactivez**-la ou **supprimez**-la. Vous ne pouvez ni désactiver ni supprimer la langue par défaut, ni supprimer la dernière langue active.
- **Modifier les traductions** ouvre une liste filtrable de tous les textes de l'interface pour cette langue ; les changements sont enregistrés clé par clé. Les traductions sont de simples fichiers (`lang/xx.json`) qu'une [mise à jour](Sauvegardes-et-mises-a-jour#mises-à-jour) remplace par ceux fournis dans la release : conservez une copie de tout texte personnalisé et réappliquez-le après la mise à jour.

---
Voir aussi : [Rôles et permissions](Roles-et-permissions), [Vue d'ensemble sécurité](Vue-d-ensemble-securite), [Tâches planifiées](Taches-planifiees)
