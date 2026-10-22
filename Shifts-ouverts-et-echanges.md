# Shifts ouverts et échanges de shifts

🌐 [English](Open-Shifts-and-Swaps) · **Français** · [日本語](オープンシフトとシフト交換)

Deux façons d'adapter le planning sans qu'un manager le refasse : les **shifts ouverts** (n'importe qui peut postuler à un shift proposé sur une bourse) et les **échanges** (deux collègues échangent leurs shifts). Les deux demandent la décision finale d'un manager.

## Shifts ouverts

**Nécessite :** le bundle `shift-claim`. **Où :** menu **Demandes › Bourse aux shifts**.

### Pour les employés

1. Ouvrez la **Bourse aux shifts**. Elle liste les shifts proposés dans vos magasins, avec la date, les horaires et la note du manager.
2. Cliquez sur **Postuler** (vous pouvez ajouter une note). Vous voyez votre statut : en attente, approuvée, rejetée ou retirée.
3. Vous changez d'avis ? **Retirer ma candidature** tant qu'elle est en attente.
4. Vous êtes notifié de la réponse. Si vous êtes retenu, le shift est désormais dans votre planning.

Vous ne pouvez postuler qu'une fois par shift, et seulement pour des shifts d'un magasin auquel vous appartenez.

### Pour les managers

**Mettre en bourse** — dans **Bourse aux shifts › Publier un shift à la bourse**, choisissez un shift déjà planifié à proposer (par exemple quand quelqu'un ne peut pas venir), ou **créez un nouveau shift** directement pour la bourse. Ajoutez une **note pour la bourse** facultative. Les employés du magasin sont notifiés (« Shift disponible »). **Retirer de la bourse** le reprend et retire les candidatures en attente.

**Candidatures en attente** — chaque candidature montre qui a postulé et quand. **Approuver** donne le shift à cette personne ; le shift quitte la bourse et les autres candidats sont informés qu'ils n'ont pas été retenus. **Rejeter** en refuse une. Si le shift était cédé par quelqu'un, cette personne est informée qu'il n'est plus dans son planning.

Permissions : *Shifts ouverts › voir / publier / approuver*.

## Échanges de shifts

**Nécessite :** le bundle `shift-swap`. **Où :** menu **Demandes › Échanges de shifts**.

Un échange se fait en trois étapes — vous choisissez un collègue, un de **vos** shifts à venir et un de **ses** shifts à venir. Les shifts qui donneraient à quelqu'un deux shifts le même jour ne sont pas proposés.

### Le déroulement

1. **Demander un échange** (employé). Choisissez le collègue, votre shift, son shift, un motif facultatif. Le collègue est notifié.
2. **Le collègue** la retrouve dans *Demandes reçues* et **accepte** ou **refuse**. Vous pouvez **annuler** votre demande tant qu'elle est en attente. Après acceptation, le statut indique « Demande acceptée — en attente de validation manager ».
3. **Un manager approuve.** C'est seulement alors que les deux shifts sont réellement échangés et que les deux personnes sont notifiées. L'acceptation entre collègues seule ne change rien dans le planning.

Vos propres demandes sont dans *Mes demandes envoyées* ; l'**Historique** conserve les anciennes.

### Pour les managers

**Échanges en attente** liste les demandes à approuver ; **Approuver** ou **Refuser**. Vous pouvez aussi **créer un échange directement** entre deux employés (choisissez les deux personnes, puis chaque shift), appliqué immédiatement sans étape d'acceptation, avec la même vérification de conflit le même jour.

**Supprimer** un échange appliqué : les shifts reviennent à leurs titulaires d'origine (« Les shifts seront remis dans leur état initial »).

Permissions : *Échanges de shifts › voir / créer / modifier / approuver / supprimer*.

---
Voir aussi : [Planning des shifts](Planning-des-shifts), [Disponibilités et congés](Disponibilites-et-conges), [Notifications](Centre-de-notifications)
