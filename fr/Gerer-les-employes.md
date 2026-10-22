# Gérer les employés

🌐 [English](../Managing-Employees) · **Français** · [日本語](../ja/従業員の管理)

**Qui :** les managers et Owners ayant les permissions *Employés* (voir / créer / modifier / supprimer — voir [Rôles et permissions](Roles-et-permissions)). **Où :** menu **RH › Personnel**.

## La liste du personnel

La liste montre chaque personne avec son ou ses magasins, son rôle, son statut, ses **heures par mois**, sa moyenne d'heures par semaine et son **salaire estimé** (ou « Aucun taux horaire configuré »).

- **Recherchez** par nom. La recherche comprend aussi les lectures : saisir un nom en rōmaji retrouve quelqu'un dont le nom est écrit en kana ou en kanji, grâce aux champs furigana.
- **Filtrez** par magasin, y compris *Sans magasin*. Les filtres s'appliquent instantanément, il n'y a pas de bouton de filtre.
- **Exportez** la liste en **PDF** ou en **JSON** (le filtre de magasin est respecté).
- **Statistiques employé** ouvre le détail des heures et de la paie d'une personne.

Les managers ne voient que les personnes des magasins qu'ils gèrent.

## Ajouter un employé

1. **Nouvel utilisateur** (en haut à droite).
2. Remplissez le formulaire, en cartes :
   - **Identité** — nom, prénom et leurs **furigana** (obligatoires), nom d'affichage facultatif (laissé vide, il devient « Nom Prénom »), genre, date de naissance, classement fiscal (甲乙), formation.
   - **Coordonnées** — e-mail, téléphone, téléphone portable, code postal, adresse.
   - **Garant** — nom et téléphone.
   - **Employé** — code employé (facultatif, unique ; la personne peut se connecter avec son code et le code du magasin), **couleur d'identification** (utilisée dans le planning), *Visible sur le planning*, statut.
   - **Mot de passe** — voir ci-dessous.
   - **Magasin et rôle** — choisissez le magasin et le rôle. Choisir le rôle Owner masque le magasin, car Owner couvre toute l'organisation.
3. Enregistrez. L'e-mail et le code employé sont vérifiés pendant la saisie : si l'un est déjà utilisé, le formulaire l'indique avant l'envoi.

Si le bundle [Rapport d'embauche](Catalogue-des-bundles) est actif, un rapport d'embauche est créé automatiquement.

### Mots de passe

Aucune invitation par e-mail n'est envoyée. Si vous laissez le mot de passe vide, le compte reçoit le mot de passe par défaut **`0000`**, et la personne est invitée à le changer. Communiquez-le-lui de vive voix.

Quiconque utilise encore `0000` (ou un mot de passe de moins de 8 caractères) voit un bandeau de rappel sur chaque page et une fenêtre à chaque connexion tant qu'il n'en a pas choisi un nouveau ; il peut continuer à utiliser l'application, mais ne peut pas obtenir de jeton API. **Réinitialiser le mot de passe à 0000** sur la fiche employé remet `0000`.

## La fiche employé

Cliquez sur une personne pour l'ouvrir. Avec la seule permission *voir*, la page est en lecture seule ; avec *modifier*, **chaque changement s'enregistre tout seul** pendant la saisie (un bouton Enregistrer reste disponible en secours).

- **Identité, coordonnées, garant, infos employé** — les mêmes cartes que dans le formulaire de création. C'est aussi ici que vous activez ou désactivez le **compte Owner** (accès complet à toute l'organisation) et que vous **réinitialisez le mot de passe**.
- **Tableau des magasins** — une ligne par magasin auquel la personne appartient : magasin, rôle, **cotisations sociales** (activées ou non), type de shift, **taux de base** et **taux personnel**. Cliquez sur une ligne pour changer le rôle, activer ou non les cotisations ou retirer la personne du magasin. **Affecter à un store** ajoute un autre magasin.
- **Rapports** — raccourcis pour démarrer un rapport de salaire ou de démission pour la personne, par magasin (quand ces bundles sont actifs).

### Taux horaires

La paie d'un shift se calcule dans cet ordre : un taux saisi sur le **shift** lui-même → le **taux personnel** de la personne pour ce type de shift → le taux par défaut du **type de shift**. Réglez un taux personnel dans le tableau des magasins ; modifiez un seul shift dans le formulaire de shift ([Planning des shifts](Planning-des-shifts#ajustement-manuel)). Le même calcul alimente la liste du personnel, les statistiques, les fiches de paie et les rapports de salaire ([Pointage et paie](Pointage-et-paie)).

### Cotisations individuelles

Par défaut, une personne utilise les taux de cotisations sociales de son magasin ([Gérer les magasins](Gerer-les-magasins#cotisations-sociales)). Ouvrez **Cotisations individuelles** sur l'appartenance à un magasin pour fixer d'autres taux pour cette seule personne ; **vide = taux du magasin**.

## Plusieurs magasins

Une personne peut appartenir à plusieurs magasins, avec un rôle, un taux et un statut différents dans chacun. Pour qu'une personne cesse de travailler sans perdre sa fiche, passez son statut sur *Inactif* plutôt que de la supprimer. Quand le bundle Rapport de démission est actif, un rapport de démission enregistre le départ et permet de réactiver le compte plus tard.

---
Voir aussi : [Rôles et permissions](Roles-et-permissions), [Gérer les magasins](Gerer-les-magasins), [Pointage et paie](Pointage-et-paie)
