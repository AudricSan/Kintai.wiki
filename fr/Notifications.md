# Notifications

🌐 [English](../Notifications) · **Français** · [日本語](../ja/通知)

Kintai vous prévient de ce qui vous concerne par jusqu'à quatre canaux : la **cloche** de la barre du haut, le **push navigateur** (aussi sur l'[application installée](Installer-l-application)), le **push mobile** (pour la future application native) et l'**e-mail**.

## La cloche et la liste complète

- La cloche n'affiche que les notifications **non lues**. En cliquer une ouvre **l'élément précis** concerné (un jour de planning, une demande, un message…) et la retire de la cloche ; visiter cet élément vous-même fait de même. La cloche propose aussi **Tout marquer comme lu** et un lien permanent **Voir toutes les notifications**.
- `/notifications` garde **tout l'historique**, lu et non lu. Les notifications lues sont purgées après le délai de conservation fixé par l'Owner (90 jours par défaut) ; une notification non lue n'est jamais supprimée.
- Une nouvelle notification apparaît sans recharger la page (la cloche et les toasts se mettent à jour dans tous les onglets ouverts).

## Choisir ce que vous recevez

**Profil › Notifications** liste chaque type de notification, groupé par catégorie, avec un interrupteur **Push** et un interrupteur **E-mail** par type. La cloche ne se désactive pas. Par défaut le push est activé pour tous les types et l'e-mail seulement pour les décisions qui touchent votre planning (nouveau shift, shift supprimé). Les bundles ajoutent leurs types à la liste tant qu'ils sont activés.

**Heures silencieuses** (ex. 22 h → 7 h, fuseau de l'instance, peut passer minuit) : le push arrive toujours mais **sans son ni vibration**, et les e-mails partent normalement. Rien n'est retenu.

L'**e-mail** contient un lien de désabonnement signé pour ce type, qui fonctionne sans connexion. Le **push navigateur** demande votre autorisation sur chaque navigateur ou appareil ; l'onglet indique s'il est actif et signale les cas particuliers (permission refusée, navigateur non pris en charge, iPhone/iPad hors application installée).

## Pour les Owners : Paramètres › Notifications

- **Délai de conservation** des notifications lues (7 jours au minimum).
- **État de chaque canal** : cloche, push navigateur (extensions PHP manquantes, clés absentes, nombre d'abonnements), e-mail (configuré, URL publique connue) et push mobile (FCM).
- **Envoyer une notification de test** à soi-même par tous les canaux actifs.
- **Régénérer les clés VAPID** (tous les abonnements navigateur deviennent invalides et se réabonnent au prochain chargement de page).
- **Alertes système** (Owners seulement, une fois par changement, retirées d'elles-mêmes de la cloche quand la cause est réglée) : mise à jour de Kintai disponible, migrations en attente, mises à jour de bundles (groupées), sauvegarde automatique échouée ou trop ancienne, canal mal configuré, quota de licence atteint. Elles s'appuient sur la tâche planifiée `system-notifications` et, à défaut, sur la navigation d'un Owner (au plus une fois par heure, contrôles locaux seulement).

Détails de mise en place : [E-mail et push](E-mail-et-push) et [Tâches planifiées](Taches-planifiees).

## API

Les préférences existent aussi via `GET|PUT /api/v1/users/{user_id}/notification-preferences` ([Référence API](Reference-API)). Les auteurs de bundles déclarent leurs types avec `Bundle::notificationTypes()` et les marquent lus depuis leurs pages de détail : voir [Créer un bundle](Creer-un-bundle).

---
Voir aussi : [Feedback](Feedback), [Messagerie](Messagerie), [Installer l'application](Installer-l-application)
