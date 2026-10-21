# Notifications et feedback

🌐 [English](../Notifications-and-Feedback) · **Français** · [日本語](../ja/Notifications-and-Feedback)

## Notifications

Modèle `Notification` + `NotificationService`. Déclenchées par : assignation de shift, décisions de congé (ajouté au planning / approuvé / refusé), événements d'échange de shift (appliqué / accepté / refusé / annulé), et nouveaux messages.

`NotificationMiddleware` s'exécute à chaque requête authentifiée et partage trois variables de vue : le compteur de badge non lu, une courte liste de notifications « récentes » (pour les toasts, depuis la dernière vérification), et les 10 dernières pour le dropdown de la cloche.

Visualiser/effacer : `/notifications` (liste complète), `/notifications/{id}/read`, `/notifications/read-all`, et un endpoint `/notifications/poll` interrogé toutes les 15 secondes par le frontend pour les toasts en temps réel.

### Préférences et heures silencieuses

Chaque utilisateur choisit, dans **Profil › Notifications**, les notifications push et les e-mails qu'il reçoit pour chaque type de notification (une ligne par type actif, regroupées par catégorie ; seuls les écarts avec les valeurs par défaut du type sont enregistrés dans `notification_preferences`). La cloche n'est jamais désactivée : elle garde tout l'historique. Il peut aussi définir des **heures silencieuses** (ex. 22:00 → 07:00, fuseau de l'instance, la plage peut passer minuit) : pendant cette plage, les push arrivent quand même mais sans son ni vibration (selon le navigateur ou l'appareil), et les e-mails partent normalement. Rien n'est retenu, donc rien n'est à rejouer. Les mêmes réglages sont disponibles via `GET|PUT /api/v1/users/{user_id}/notification-preferences` ([Référence de l'API](API-Reference)).

## Feedback

Modèle `Feedback` (table `employee_feedbacks`) — un widget de feedback destiné aux employés (une modale en pied de page). Catégories : `shift`, `schedule`, `app`, `other`. Les employés soumettent une note 1–5 étoiles, un message libre, une anonymité optionnelle, et peuvent optionnellement lier le feedback à un shift précis qu'ils ont travaillé.

Les admins listent le feedback (filtrable par magasin, limité à ce qu'ils gèrent) et peuvent supprimer des entrées.

Routes : employé `/employee/feedback`, `/employee/feedback/past-shifts` ; admin `/admin/feedbacks`, `/admin/feedbacks/{id}/delete` ; miroir API pour les deux — voir [Référence API](API-Reference).

---
Voir aussi : [Messagerie](Messaging), [Journal d'activité et paramètres](Activity-Log-and-Settings)
