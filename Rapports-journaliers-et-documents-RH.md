# Rapports journaliers et documents RH

🌐 [English](Daily-Reports-and-HR-Documents) · **Français** · [日本語](日報と人事書類)

Quatre [bundles](Catalogue-des-bundles) couvrent la paperasse d'un magasin : **Rapports journaliers**, **Rapport d'embauche**, **Rapport de démission** et **Rapport de salaire**. Chacun est facultatif et a ses propres permissions ([Rôles et permissions](Roles-et-permissions)).

## Rapports journaliers

**Nécessite :** le bundle `daily-report`. **Où :** menu **Rapports › Rapports journaliers** (tous les magasins) ou la liste propre à un magasin.

Un rapport journalier consigne les chiffres du jour pour un magasin : **ventes**, **clients**, **personnel** (coût de main-d'œuvre), **pertes**, et des notes à partager avec l'équipe. Il y a un rapport par magasin et par jour, et on ne peut pas en créer pour une date passée. Le rapport affiche aussi les shifts de la journée.

### Le circuit

1. **Brouillon** — toute personne qui travaille dans le magasin peut créer et remplir **son propre** rapport : **Nouveau rapport**, saisissez les chiffres, enregistrez.
2. **Soumis** — **Soumettre** l'envoie pour validation. Les personnes qui peuvent valider sont notifiées (« Rapport à valider »).
3. **Validé** — une personne ayant la permission *approuver* clique sur **Valider** ; le **PDF** est généré et l'auteur est notifié. Un rapport validé est verrouillé.

Vous pouvez aussi **modifier** et **supprimer** des rapports selon les permissions *modifier* / *supprimer*, **télécharger le PDF** et **Envoyer par mail** aux destinataires du magasin (le PDF est joint).

La liste peut s'afficher **par jour** ou **par magasin**, et se filtre par mois, année et magasin.

### Paramètres d'un magasin

Ouvrez **Paramètres** dans les rapports journaliers d'un magasin :

| Réglage | Effet |
|---|---|
| **Fonctionnalité activée** | Active ou désactive les rapports journaliers pour ce magasin |
| **Mode de calcul** | *Par jour* (chaque rapport = un jour), *Cumulatif (addition automatique)* (Kintai additionne les jours précédents) ou *Cumulatif (valeurs déjà cumulées)* (vous saisissez des totaux qui incluent déjà les jours précédents) |
| **Destinataires mail** | Un e-mail par ligne. Sans destinataire, l'envoi par mail est désactivé |
| **Envoi automatique** | Envoie l'e-mail automatiquement à la validation d'un rapport |
| **Colonnes du planning** | Quelles colonnes apparaissent dans l'aperçu des « shifts du lendemain » du formulaire |

Qui peut créer, soumettre, valider ou supprimer des rapports se décide par rôle, pas ici.

### Validation automatique et rappels

La [tâche planifiée](Taches-planifiees) `auto-validate` valide les rapports restés non validés après l'heure limite de leur magasin, puis envoie le PDF si l'envoi automatique est actif. Si un rapport n'a pas été soumis tard dans la journée, l'auteur voit le bandeau « Le rapport journalier d'aujourd'hui n'a pas encore été enregistré ».

## Rapport d'embauche

**Nécessite :** le bundle `hiring-report`. **Où :** **Rapports › Rapport d'embauche**.

La paperasse d'arrivée (採用報告書) d'un employé : identité, coordonnées, garant et données d'emploi (date d'embauche, recruté par, classement fiscal Kou/Otsu). Tant que le bundle est actif, un rapport est **créé automatiquement** chaque fois que vous ajoutez un employé ([Gérer les employés](Gerer-les-employes)) ; vous pouvez ensuite le consulter, le modifier, le supprimer et l'imprimer en PDF.

## Rapport de démission

**Nécessite :** le bundle `resignation-report`. **Où :** **Rapports › Rapport de démission**, ou le raccourci **Rapport de démission** sur la fiche d'un employé.

Consigne un départ (退職報告書) : **date de démission**, **responsable**, **préavis de démission**. Le compte de l'employé est **désactivé à la date de démission** (immédiatement si elle est aujourd'hui ou passée) par la [tâche planifiée](Taches-planifiees) `resignation-deactivate` ou à l'enregistrement.

Supprimer un rapport offre deux choix : **réactiver l'employé et supprimer le rapport**, ou **supprimer définitivement l'employé et le rapport**. Un employé peut aussi être **réactivé** plus tard depuis le rapport.

## Rapport de salaire

**Nécessite :** le bundle `salary-report` · permission *Paie › générer*. **Où :** **Rapports › Rapport de salaire**, ou **Rapport de salaire** sur la fiche d'un employé.

Un récapitulatif mensuel de paie par magasin ou par employé, prérempli à partir des shifts et des rapports journaliers et exporté en PDF (給与報告書). Explication complète dans [Pointage et paie](Pointage-et-paie#rapports-de-salaire).

Tous ces documents sont des PDF avec polices japonaises incluses, prêts à imprimer ou à archiver.

---
Voir aussi : [Pointage et paie](Pointage-et-paie), [Photos de magasin](Photos-de-magasin), [Notifications](Centre-de-notifications)
