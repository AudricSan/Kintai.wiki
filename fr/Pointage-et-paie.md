# Pointage et paie

🌐 [English](../Time-Clock-and-Payroll) · **Français** · [日本語](../ja/打刻と給与)

## Pointer l'arrivée et le départ

**Nécessite :** le bundle `timeclock`. **Où :** employés — menu **Planning › Pointage** et tableau de bord ; managers — **Planning › Pointages**.

### En tant qu'employé

1. Ouvrez **Mon pointage**. Il affiche votre état — *Pas encore pointé*, ou *En service* avec « Pointé depuis… » — et les entrées de **cette semaine**.
2. Choisissez le magasin si vous travaillez dans plusieurs, puis cliquez sur **Pointer l'arrivée** quand vous commencez.
3. Cliquez sur **Pointer le départ** quand vous terminez. La durée est calculée pour vous.

Vous ne pouvez pas pointer deux fois : Kintai indique « Un pointage est déjà en cours — pensez à pointer votre départ avant d'en démarrer un nouveau ». Pointer le départ sans rien en cours indique qu'il n'y a aucun pointage à clôturer.

**Pas de connexion ?** Sur un téléphone avec l'[application installée](Installer-l-application), l'appui est **mis en attente** (« Action mise en attente (hors ligne) ») et envoyé automatiquement au retour de la connexion ; la page indique combien d'entrées attendent. Si l'une ne peut pas être synchronisée, elle est retentée au prochain chargement de page.

### En tant que manager

**Pointages** liste toutes les entrées (personne, magasin, arrivée, départ, durée, en cours ou terminée) et le nombre de personnes actuellement pointées. Vous pouvez **modifier** le début et la fin d'une entrée (laissez la fin vide si la personne travaille encore) ou la **supprimer**. Permissions : *Pointage › voir / modifier / supprimer*.

## Comment un shift est valorisé

La paie estimée d'un shift est la même partout où elle s'affiche — liste du personnel, tableau de bord employé, statistiques, rapports — car un seul calcul est utilisé. Pour chaque shift :

- **Taux :** le taux saisi sur le shift ([ajustement manuel](Planning-des-shifts#ajustement-manuel)) → le **taux personnel** de l'employé pour ce type de shift → le taux par défaut du **type de shift** → sinon aucun (« Aucun taux horaire configuré »).
- **Heures :** les minutes actives saisies sur le shift, sinon la durée moins la pause.

Les taux se règlent dans [Gérer les employés](Gerer-les-employes#taux-horaires) et [Planning des shifts](Planning-des-shifts#types-de-shifts).

## Statistiques par magasin et par personne

**Rapports › Rapport employés** (demande *Paie › voir*) montre, sur 7 jours, 30 jours, 3, 6 ou 12 mois : employés actifs, shifts analysés, heures brutes et nettes, coût total estimé, coût moyen par heure, jours d'absence, échanges et plus longue série de jours consécutifs, avec un tableau par personne et des graphiques (heures et coût par employé). **Imprimer / PDF** l'imprime. Ouvrir une personne donne ses heures mensuelles, ses heures par type de shift et par jour de la semaine, et ses derniers shifts. Les mêmes données sont disponibles dans les pages **statistiques** et **rentabilité** d'un magasin.

## Rapports de salaire

**Nécessite :** le bundle `salary-report` · permission *Paie › générer*. **Où :** **Rapports › Rapport de salaire**, ou le raccourci 💰 sur un employé dans **RH › Personnel**.

Un rapport de salaire récapitule un mois (ou une **plage personnalisée**) pour un magasin ou pour un employé, prérempli à partir des shifts et des [rapports journaliers](Rapports-journaliers-et-documents-RH).

1. **Nouveau rapport**, puis choisissez *Rapport global du magasin* ou *Par employé*.
2. Choisissez le **mois** (ou une *Plage personnalisée* : du / au). Les heures, la paie et les retenues sont calculées dès que la période change.
3. Passez en revue les sections : **Informations de base**, **Résumé du personnel** (employés actifs, heures-homme, salaire horaire moyen), **Résumé financier**, **Retenues** (retenue à la source, taxe d'habitation, autres), **Répartition du versement** (virement / remis en main propre), **Mouvements du personnel** (embauches, démissions) et **Notes**. Un rapport par employé ne couvre que cette personne et masque les champs propres au magasin.
4. **Voir le détail des calculs** ouvre la ventilation : par employé pour un rapport de magasin, et **chaque shift de la période** (jour, type, horaires, heures brutes / pause / nettes, taux, montant) pour un rapport d'employé. La *Répartition par type d'horaire* est aussi disponible.
5. Enregistrez. **PDF** exporte le rapport (polices japonaises incluses).

**Recalculer** additionne à nouveau les shifts et demande confirmation avant d'écraser ce que vous avez enregistré ; il ne remplace jamais un taux ou des minutes saisis à la main sur un shift.

### Retenues

Si le magasin a coché **Activer les cotisations sur les fiches de paie** ([Gérer les magasins](Gerer-les-magasins#cotisations-sociales)) et que l'appartenance de l'employé a les cotisations activées, l'assurance maladie, la pension, l'assurance emploi et l'impôt sur le revenu sont prélevés en pourcentage du brut, plus la taxe d'habitation mensuelle fixe. Le résultat donne le salaire brut, le total des retenues et le **net à payer**. Des taux individuels peuvent remplacer ceux du magasin ([Gérer les employés](Gerer-les-employes#cotisations-individuelles)).

> Les chiffres sont des **estimations** et ne remplacent pas une fiche de paie légale.

---
Voir aussi : [Gérer les employés](Gerer-les-employes), [Gérer les magasins](Gerer-les-magasins), [Planning des shifts](Planning-des-shifts), [Rapports journaliers et documents RH](Rapports-journaliers-et-documents-RH)
