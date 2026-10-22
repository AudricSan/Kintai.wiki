# Planning des shifts

🌐 [English](Shift-Scheduling) · **Français** · [日本語](シフト計画)

**Qui :** les managers et Owners ayant les permissions *Shifts* (voir / créer / modifier / supprimer / importer — voir [Rôles et permissions](Roles-et-permissions)). **Où :** menu **Planning**. Les employés voient les mêmes données sous **Mon planning**, en lecture seule ([Tableau de bord](Tableau-de-bord)).

Un **shift** est une personne qui travaille dans un magasin un jour donné, d'une heure de début à une heure de fin, avec une pause et un type de shift.

## Types de shifts

**Planning › Types de shifts** définit les sortes de shifts qu'un magasin utilise (ouverture, fermeture, journée complète…).

| Champ | Signification |
|---|---|
| **Code**, **Nom** | Comment le type s'appelle |
| **Début / Fin** | Horaires proposés par défaut quand vous créez un shift de ce type |
| **Taux horaire** | Taux de paie par défaut de ce type |
| **Couleur** | Couleur dans le planning |
| **Statut** | Actif ou inactif |

La page s'ouvre sur une **grille magasins × types** : une ligne par type, une colonne par magasin, un interrupteur par cellule. Un type peut être utilisé par plusieurs magasins ; basculer une cellule active ou désactive aussitôt ce type pour ce magasin. Le dernier magasin d'un type ne peut pas être désactivé. Seuls les types activés sont proposés quand on crée un shift dans un magasin.

Un type partagé par plusieurs magasins est en **lecture seule** pour qui ne les gère pas tous : on peut l'activer ou le désactiver pour son propre magasin, mais pas le modifier ni le supprimer.

## Voir le planning

Quatre vues, qu'on change en haut des pages du Planning :

- **Vue liste** — les shifts jour par jour avec date, horaires, durée, pause, type et un total d'heures ; cochez-en plusieurs et utilisez **Supprimer la sélection**.
- **Vue calendrier** — un mois, avec les personnes, les couleurs de type et les éventuels congés.
- **Vue timeline** — les heures en colonnes, les personnes en lignes, sur **3 jours** ou une **semaine**. Les barres prennent la couleur du type de shift. Un résumé par jour indique le personnel prévu, le pic et l'effectif simultané, et signale les heures en **sous-effectif**. Les alertes comptent les conflits d'horaires, les shifts trop courts et les shifts trop longs.
- **Conflits** — voir plus bas.

Les filtres (magasin, personne, date, mois) s'appliquent instantanément. **Imprimer le planning** ouvre une page A4 paysage que vous pouvez imprimer ou enregistrer en PDF depuis le navigateur.

## Créer et modifier des shifts

Trois manières :

1. **Nouveau shift** — remplissez le formulaire : magasin, personne, date, début, fin, pause, type de shift, notes. Dès que le magasin et les horaires sont connus, le formulaire prévisualise la **ventilation de la paie par tranche horaire**. Un shift qui se termine avant son début est traité comme **chevauchant minuit**.
2. **Glisser sur la timeline** — faites glisser une zone vide (« Glissez ici pour créer un shift ») pour créer un shift en quelques secondes, puis ajustez les détails.
3. **Import Excel** — voir plus bas.

Sur la timeline, **cliquez** sur une barre pour le détail, **faites-la glisser** pour la déplacer vers un autre horaire, jour ou personne (uniquement sur les magasins que vous gérez). Quand le bundle Congés est actif, on ne peut pas planifier quelqu'un un jour où il a un congé approuvé.

### Ajustement manuel

La section **Ajustement manuel** du formulaire permet de remplacer, pour ce shift seulement, le **taux horaire** et/ou les **minutes actives** — sans changer les horaires affichés. Vide signifie « calcul automatique ». Un shift ajusté est marqué d'un crayon, et une valeur saisie ici n'est jamais écrasée quand un rapport de salaire est recalculé.

Comment un shift est valorisé, et comment cela alimente les fiches de paie : [Pointage et paie](Pointage-et-paie). Ordre des taux : [Gérer les employés](Gerer-les-employes#taux-horaires).

### Alertes

Les alertes reposent sur les [paramètres des shifts](Gerer-les-magasins#paramètres-des-shifts) du magasin :

- **Sous-effectif** — moins de personnes que le minimum pendant une heure couverte (hors plage à effectif réduit).
- **Shifts courts / longs** — en dessous de la durée minimale ou au-dessus de la durée maximale.
- **Conflits** — la même personne a deux shifts qui se chevauchent.
- **Pause automatique** — les shifts plus longs que le seuil reçoivent une pause.
- **Employé non disponible** — l'employé a marqué ce jour de la semaine comme non disponible dans **Profil › Disponibilités** ([Disponibilités et congés](Disponibilites-et-conges)). Quand vous créez un shift, changez sa personne ou sa date, ou le glissez sur un tel jour, un encadré rouge vous demande d'**Annuler** (action principale) ou de **Forcer l'horaire**. C'est un avertissement, jamais un blocage, et il n'apparaît pas quand seules les heures changent.

## Résoudre les conflits

**Conflits** liste chaque paire de shifts qui se chevauchent (A et B) pour le mois et le magasin choisis, plus les shifts sous la durée minimale. Pour chaque paire, Kintai suggère :

- **Garder la plus récente** (supprime le shift le plus ancien) ;
- **Ajuster les horaires** de A ou de B ;
- **Réassigner le shift B** à un autre employé.

**Résoudre tous les conflits du mois** applique « garder la plus récente » à tout le mois d'un coup — vérifiez d'abord la liste.

## Importer un planning depuis Excel

**Planning › Importer Excel** transforme une grille de tableur (tranches horaires en colonnes, personnes en lignes, cellules colorées là où quelqu'un travaille) en shifts.

1. Choisissez le **magasin de destination** et le **fichier Excel**, puis **Analyser le fichier**. La mise en page doit correspondre aux [paramètres d'import Excel](Gerer-les-magasins#paramètres-dimport-excel) du magasin ; **Télécharger le template Excel** dans le formulaire du magasin fournit un modèle.
2. Un **aperçu** liste chaque shift détecté avec la date, le nom tel qu'écrit dans Excel, le début, la fin, la durée, la personne reconnue et un statut : nouveau, **Identique** à un shift existant, **Remplace l'ancien** (chevauche un shift qui sera supprimé) ou **Doublon Excel**. Utilisez le filtre **Afficher :** et **ignorez** les lignes dont vous ne voulez pas.
3. Les noms sont rapprochés du personnel du magasin par nom exact ou par un alias enregistré lors d'imports précédents. Un nom introuvable peut être créé sur place avec **+ Créer le personnel** ; les lignes sans personne reconnue sont ignorées.
4. Confirmez pour créer les shifts. Les shifts existants qui chevauchent les shifts importés sont remplacés.

Les imports sont enregistrés dans le [journal d'activité](Journal-d-activite-et-parametres).

## Shifts ouverts

Les shifts sans personne affectée peuvent être publiés pour que les employés postulent — voir [Shifts ouverts et échanges](Shifts-ouverts-et-echanges).

---
Voir aussi : [Gérer les magasins](Gerer-les-magasins), [Validation du planning de demain](Validation-du-planning-de-demain), [Shifts ouverts et échanges](Shifts-ouverts-et-echanges), [Pointage et paie](Pointage-et-paie)
