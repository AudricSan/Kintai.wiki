# Gérer les magasins

🌐 [English](Managing-Stores) · **Français** · [日本語](店舗の管理)

**Qui :** les personnes dont le rôle a les permissions *Magasins* (voir / créer / modifier / supprimer — voir [Rôles et permissions](Roles-et-permissions)). **Où :** menu **RH › Stores**.

Un magasin est un lieu de travail : il a son propre personnel, son planning, ses règles et, via les [bundles](Modules-bundles), ses propres rapports et photos. Sans licence, la formule gratuite autorise **un seul magasin actif** ([Bundles](Modules-bundles#plan-et-licence)).

## La liste des magasins

Chaque magasin apparaît avec son code, son nom et son statut. Ouvrez-en un pour le modifier. La même liste donne accès aux **statistiques du magasin**, à la page de **rentabilité** et au **Rapport employés** (heures et paie par personne) — ces pages demandent la permission *Paie › voir*.

## Créer ou modifier un magasin

Cliquez sur **Nouveau store**, ou ouvrez un magasin existant. Le formulaire est découpé en cartes, enregistrées ensemble :

### Identité

| Champ | Remarques |
|---|---|
| **Code** | Court et unique ; toujours en majuscules. Les employés peuvent s'en servir pour se connecter |
| **Nom** | Affiché partout |
| **Slug d'URL** (facultatif) | Nom court en rōmaji utilisé dans les adresses web du magasin, par ex. `tokorozawa-higashicho` (lettres minuscules, chiffres, tirets). Vide = le nom est utilisé tel quel. Les anciennes adresses continuent de fonctionner après un changement |
| **Type** | Catégorie libre |
| **Statut** | Actif ou inactif |

### Locale et devise

**Fuseau horaire** (obligatoire), **locale**, **devise**. Pour le yen, **Style du symbole yen** choisit entre les kanji (円) et le symbole international (¥) partout où des montants s'affichent.

### Coordonnées

Téléphone, e-mail, rue, code postal, ville et pays.

### Paramètres des shifts

| Réglage | Effet |
|---|---|
| **Début de semaine** | Premier jour dans le calendrier et la timeline hebdomadaire |
| **Personnel min. simultané** | Alerte quand une heure couverte compte moins de personnes (`0` = désactivé) |
| **Heures à effectif réduit** | Une plage (par ex. 22 → 6) où une personne seule est normale : aucune alerte de sous-effectif |
| **Durée min. / max. de shift** | En minutes. Un shift hors de la plage déclenche une alerte (`0` = désactivé) |
| **Seuil / durée de pause auto.** | Un shift plus long que le seuil reçoit automatiquement une pause de la durée indiquée (`0` = désactivé) |

### Cotisations sociales

Cochez **Activer les cotisations sur les fiches de paie**, puis saisissez la part salariale, en pourcentage du brut, pour l'**assurance maladie**, la **pension**, l'**assurance emploi**, l'**impôt sur le revenu** (un pourcentage simplifié) et la **taxe d'habitation** (un montant mensuel fixe). Elles alimentent les calculs de paie ([Pointage et paie](Pointage-et-paie)). Chaque employé peut avoir ses propres taux, voir [Gérer les employés](Gerer-les-employes#cotisations-individuelles).

### Paramètres d'import Excel

Décrivez la mise en page du tableur de planning de ce magasin (première et dernière colonne, heure de la première colonne, minutes par colonne, lignes par bloc, feuilles à lire) pour que l'[import Excel](Planning-des-shifts#importer-un-planning-depuis-excel) le lise correctement. **Télécharger le template Excel** fournit une feuille organisée comme attendu.

### Fonctionnalités

Désactivez ce que ce magasin n'utilise pas — **pointage, congés, échanges, shifts ouverts, messagerie, rapports journaliers, photos, notes…** (la liste dépend des bundles activés). Les entrées de menu et les pages disparaissent pour ce magasin seulement. C'est plus fin que de désactiver un bundle pour toute l'instance ([Bundles](Modules-bundles)).

## Membres

La carte **Membres** liste qui travaille dans le magasin, avec son **rôle** et son statut (**Afficher inactifs** révèle les autres).

- **Ajouter** — choisissez une personne qui n'est pas encore membre et un rôle, puis **Ajouter**.
- **Changer le rôle** — choisissez le rôle dans la liste, puis **Appliquer**.
- **Cotisations individuelles** — taux pour cette seule personne ; voir ci-dessus.
- **Retirer** — sort la personne du magasin.

## Supprimer un magasin

Demande la permission *Magasins › supprimer*. Préférez passer le magasin en *inactif* si vous pouvez avoir besoin de son historique.

---
Voir aussi : [Gérer les employés](Gerer-les-employes), [Rôles et permissions](Roles-et-permissions), [Planning des shifts](Planning-des-shifts)
