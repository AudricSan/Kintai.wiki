# Messagerie

🌐 [English](../Messaging) · **Français** · [日本語](../ja/Messaging)

Bundle : `src/Bundles/Messaging/`, clé de fonctionnalité `messaging` (voir [Feature Flags et Bundles](Activity-Log-and-Settings#feature-flags-et-bundles)).

## Fils de discussion et messages

La persistance passe par `MessageRepositoryInterface` (pas de modèles Eloquent autonomes — fil/message/participant sont des concepts au niveau repository, pas des classes Eloquent). Envoyer un message crée un fil + premier message + lignes de participants (créateur marqué lu, destinataires non lus), puis notifie les destinataires via le [système de notifications](Notifications-and-Feedback#notifications). Répondre ajoute un message, repasse les autres participants en non-lu, et les notifie.

Le même contrôleur sert à la fois `/admin/messages*` et `/employee/messages*`, limitant les magasins visibles à ce que le visualiseur gère. Un feature toggle par magasin peut désactiver « messages » pour les employés d'un magasin donné (voir [Gérer les magasins](Managing-Stores#paramètres-de-magasin-tables-séparées-même-formulaire)) — bien que les admins/managers ne soient jamais bloqués par ça.

## Mises à jour en direct (SSE)

`/messages/{id}/stream` ouvre une connexion Server-Sent-Events : définit les en-têtes SSE, libère le verrou de session PHP pour ne pas bloquer les autres requêtes, puis interroge les nouveaux messages chaque seconde pendant jusqu'à 25 secondes, les poussant comme événements SSE (avec support `Last-Event-ID`/`?since=` pour la reconnexion) et des heartbeats en cas d'inactivité. L'`EventSource` du client se reconnecte automatiquement une fois la fenêtre de 25s fermée.

## Routes

Admin : `/admin/messages*` (composer, envoyer, lister, voir/répondre à un fil, supprimer fil/message). Employé : `/employee/messages*` (même forme). API : `/api/v1/messages/threads*` — voir [Référence API](API-Reference#bundle-messaging).

---
Voir aussi : [Notifications et feedback](Notifications-and-Feedback)
