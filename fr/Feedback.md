# Feedback

🌐 [English](../Feedback) · **Français** · [日本語](../ja/フィードバック)

**Nécessite :** le bundle `feedback`. **Où (managers et Owners) :** la liste **Feedbacks** dans l'espace d'administration.

Le feedback permet aux employés de dire aux managers ce qui fonctionne et ce qui ne fonctionne pas — à propos d'un shift, de leur planning ou de l'application — sans passer d'abord par un manager.

## Ce qu'un employé envoie

- un **sujet** : *Un shift spécifique*, *Mon planning*, *L'application* ou *Autre* ;
- une **note** (1 à 5 étoiles) ;
- un **commentaire** ;
- éventuellement un **shift passé** qu'il a travaillé, quand le sujet est un shift précis ;
- éventuellement **anonyme** : l'auteur n'est alors jamais affiché dans la liste (« Anonyme »).

Le type d'appareil (ordinateur ou mobile) est enregistré avec.

> **Limite actuelle.** Dans cette version, le Core n'affiche plus de formulaire de feedback aux employés : le bouton de formulaire sur lequel le bundle s'appuyait a été retiré du pied de page, qui ne propose plus que **Signaler un problème** (un signalement sur l'application elle-même, envoyé au projet). Le feedback peut toujours être envoyé par l'API (`POST /api/v1/feedbacks`, voir [Référence API](Reference-API)). Le côté managers ci-dessous fonctionne comme décrit.

## Ce que voient les managers

**Feedbacks** liste ce qui a été reçu, filtré par **magasin** et par **sujet**, limité aux magasins que vous gérez. Chaque entrée montre l'auteur (ou « Anonyme »), le sujet, la note, le commentaire et le shift concerné. Vous pouvez **supprimer** une entrée (« Supprimer définitivement ce feedback ? »). Les managers ayant la permission adéquate sont notifiés de chaque nouveau feedback (« Nouveau feedback … de … — magasin »).

Permissions : *Feedback › voir / modifier / supprimer* ([Rôles et permissions](Roles-et-permissions)).

---
Voir aussi : [Notifications](Notifications), [Messagerie](Messagerie)
