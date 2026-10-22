# Disponibilités et congés

🌐 [English](../Availability-and-Time-Off) · **Français** · [日本語](../ja/勤務可能時間と休暇)

## Disponibilités hebdomadaires

**Qui :** chaque employé, pour lui-même. **Où :** votre nom dans la barre du haut › **Profil** › onglet **Disponibilités**.

Indiquez quand vous pouvez travailler : pour chaque magasin auquel vous appartenez et chaque jour de la semaine, marquez-vous **disponible** et saisissez vos horaires, ou laissez le jour indisponible. Enregistrer les disponibilités d'un magasin remplace ce que vous aviez saisi auparavant pour ce magasin.

Les disponibilités sont une information, pas une contrainte : Kintai ne bloque pas un shift en dehors. Elles sont conservées avec votre profil et exposées à d'autres outils par l'[API](Reference-API#disponibilités) ; les écrans du planning ne les affichent pas encore, donc les managers qui en ont besoin doivent demander aux personnes de les leur indiquer aussi.

## Congés

**Nécessite :** le bundle `timeoff`. **Où :** menu **Demandes › Congés**.

### Demander un congé (employé)

1. **Nouveau congé** — choisissez le magasin si besoin, le **type** (vacances, maladie, personnel, sans solde, autre), les dates **Du / Au**, et un **motif** facultatif (« Ex : mariage, médecin… »).
2. Envoyez. La demande est **En attente** et vos managers sont notifiés (« Demande de congé en attente »).
3. Vous êtes notifié de l'approbation ou du refus, avec la personne qui l'a traité et la date. Tant qu'elle est en attente, vous pouvez l'**annuler** (« Annuler cette demande ? »).

### Traiter les demandes (manager)

**Demandes › Congés** liste les demandes. **Approuvez** ou **Rejetez** une demande en attente ; l'employé est notifié dans les deux cas. Un congé approuvé apparaît dans le **calendrier**, dans le planning du personnel, dans les flux iCal et dans les statistiques.

Vous pouvez aussi **Créer un congé** pour quelqu'un directement — il est ajouté déjà approuvé, utile pour un congé imposé ou un arrêt maladie — et **supprimer** un congé à tout moment, ce qui le retire du calendrier.

**Un congé approuvé bloque la planification :** vous ne pouvez pas créer, modifier ni déplacer un shift sur un jour où l'employé a un congé approuvé.

Permissions : *Congés › voir / créer / modifier / approuver / supprimer*. Demander ses propres congés ne demande jamais de permission.

---
Voir aussi : [Planning des shifts](Planning-des-shifts), [Shifts ouverts et échanges](Shifts-ouverts-et-echanges), [Profil et préférences](Profil-et-preferences)
