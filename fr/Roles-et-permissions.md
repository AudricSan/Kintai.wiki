# Rôles et permissions

🌐 [English](../Roles-and-Permissions) · **Français** · [日本語](../ja/役割と権限)

**Qui :** l'Owner crée et modifie les rôles. Les managers qui ont la permission adéquate peuvent attribuer un rôle existant aux personnes de leurs magasins.

Kintai n'a pas de comptes figés « admin / manager / employé ». À la place, vous construisez des **rôles** — un nom plus une liste de ce que le rôle a le droit de faire — et vous **donnez un rôle à chaque personne**, partout ou pour un seul magasin.

## Les trois rôles de départ

| Rôle | Ce que c'est |
|---|---|
| **Owner** | Peut tout faire, partout. Ne peut être ni modifié ni supprimé. Au moins la personne qui a installé Kintai le détient. |
| **Manager** | Gère un magasin : employés, shifts, magasins (consultation et modification), paie. Modifiable. |
| **Employé** | Accès standard, aucun droit de gestion. Modifiable, mais vide au départ. |

Vous pouvez modifier Manager et Employé, les supprimer (une fois que plus personne ne les détient) ou créer autant d'autres rôles que nécessaire — par exemple un « Adjoint » qui peut approuver des congés sans voir la paie.

## Créer ou modifier un rôle

Menu **Paramètres › Rôles** (Owner uniquement).

1. Cliquez sur **Nouveau rôle** (ou sur le crayon d'un rôle existant).
2. Donnez-lui un **nom**, une **couleur** et une **description**.
3. Cochez les permissions. Elles sont groupées en cartes, une par fonctionnalité, avec un compteur (« 3 / 5 ») et **Tout sélectionner / Tout désélectionner** par carte.
4. Activez éventuellement **Afficher la navigation manager**. C'est indépendant des permissions : cela décide seulement si les personnes ayant ce rôle voient les menus de gestion et le tableau de bord d'administration à la place de ceux des employés. Un rôle qui a des permissions de gestion mais pas cette option arrive quand même sur les écrans employé.
5. Éventuellement, pour chaque permission, choisissez **Toutes les boutiques** : la permission s'applique alors à tous les magasins, quel que soit celui pour lequel la personne a reçu le rôle.
6. Enregistrez.

Un rôle ne peut être supprimé que si personne ne le détient : la page indique « Ce rôle est encore attribué à au moins un utilisateur — retirez-le d'abord ».

**Utilisateurs ayant ce rôle** (en bas de la page du rôle) liste les titulaires, permet d'en retirer un et d'ajouter des employés qui appartiennent déjà à un magasin.

## Ce que sont les permissions

Le Core fournit quatre groupes ; chaque [bundle](Bundles) activé ajoute les siens, et ils disparaissent de la page tant que le bundle est désactivé (ils reviennent intacts quand vous le réactivez).

| Groupe | Actions | Fourni par |
|---|---|---|
| Employés | voir, créer, modifier, supprimer | Core |
| Shifts | voir, créer, modifier, supprimer, importer | Core |
| Magasins | voir, créer, modifier, supprimer | Core |
| Paie | voir, générer, exporter | Core |
| Congés | voir, créer, modifier, approuver, supprimer | Congés |
| Échanges de shifts | voir, créer, modifier, approuver, supprimer | Échanges de shifts |
| Shifts ouverts | voir, publier, approuver | Bourse aux shifts |
| Pointage | voir, modifier, supprimer | Pointage |
| Rapports journaliers | voir, créer, modifier, soumettre, approuver, supprimer | Rapports journaliers |
| Rapports d'embauche | voir, créer, modifier, supprimer | Rapport d'embauche |
| Rapports de démission | voir, créer, modifier, supprimer | Rapport de démission |
| Messagerie | voir, envoyer, supprimer | Messagerie |
| Photos de magasin | voir, créer, modifier, supprimer | Photos de magasin |
| Carnet de notes | voir, créer, gérer | Carnet de notes |
| Validation du planning de demain | voir, soumettre, approuver, réglages | Validation du planning de demain |
| Feedback | voir, modifier, supprimer | Feedback |

**Réservé à l'Owner, jamais délégable :** les paramètres de l'instance, les rôles, les langues, les bundles, la licence, les sauvegardes et les mises à jour.

## Donner un rôle à quelqu'un

Il n'y a pas d'écran « attribuer un rôle » à part ; cela se fait là où vous gérez les personnes :

- **Pour un magasin** — dans la section **Membres** du magasin, ou depuis la fiche de l'employé (**Affecter à un store**), choisissez la personne et le rôle. Le rôle ne s'applique qu'à ce magasin.
- **Le changer plus tard** — mêmes écrans, liste des rôles puis **Appliquer**.
- **Owner** — dans le formulaire employé, la liste des rôles contient Owner. Le choisir masque le champ magasin, car Owner s'applique à toute l'organisation.

Une personne peut détenir des rôles différents dans des magasins différents (Manager au magasin A, Employé au magasin B). Ses droits sont la combinaison de tous, chacun limité à son magasin, sauf si la permission est réglée sur **Toutes les boutiques**.

## Ce que chacun peut toujours faire pour soi

Quel que soit son rôle, chacun peut pointer son arrivée et son départ, demander ses propres congés, rédiger et soumettre son propre rapport journalier et envoyer un feedback. Les permissions de gestion ne comptent que pour les données des autres.

## Bon à savoir

- Les managers ne voient que les magasins où ils détiennent un rôle avec la permission correspondante ; les listes et statistiques sont filtrées en conséquence.
- Qui a **voir** sans **modifier** sur les employés ouvre la fiche employé en lecture seule.
- Une page 403 signifie que le rôle n'a pas la permission, ou l'a pour un autre magasin. Voir [Dépannage](Depannage).

---
Pour les développeurs : les clés de permission sont des chaînes `groupe.action` vérifiées par `PermissionService` ; l'API applique les mêmes règles, voir [Référence API](Reference-API) et [Vue d'ensemble sécurité](Vue-d-ensemble-securite).

Voir aussi : [Gérer les employés](Gerer-les-employes), [Gérer les magasins](Gerer-les-magasins), [Bundles](Bundles)
