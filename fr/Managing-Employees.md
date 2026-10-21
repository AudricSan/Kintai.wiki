# Gérer les employés

🌐 [English](../Managing-Employees) · **Français** · [日本語](../ja/Managing-Employees)

Contrôleur : `AdminUserController` (`src/UI/Controller/Web/Staff/AdminUserController.php`).

## Rôles

L'autorisation est un système RBAC dynamique, pas une chaîne de rôle codée en dur — voir [Roles and Permissions](Roles-and-Permissions) pour le modèle complet (rôles, catégories de permissions, affectations, portée). En résumé : l'accès d'un utilisateur vient de ses **affectations de rôle** (`role_assignments`), chacune soit globale (à la Owner, sans restriction), soit limitée à un magasin précis, et chaque rôle accorde un ensemble configurable de permissions édité depuis `/admin/roles`. Il n'y a plus de sélecteur `staff`/`manager`/`admin` codé en dur dans l'interface.

Appliqué par `PermissionMiddleware` (web) : une affectation globale → sans restriction ; une affectation à portée magasin → `managed_store_ids` resserré aux magasins où la permission concernée est accordée ; ni l'un ni l'autre → redirigé vers `/employee` (`AdminMiddleware`) ou `403 Forbidden` pour une action précise que le rôle du visiteur ne couvre pas.

## Créer un employé

Route : `POST /admin/users` (`storeUser()`). Champs : nom, email, téléphone, `employee_code` (unique), plus des champs RH — `furigana_last_name`/`furigana_first_name` sont **requis** (pas seulement `last_name`/`first_name`), genre, classification fiscale, date de naissance, adresse, garant, etc. La disponibilité de l'email et du code employé est vérifiée en direct pendant la saisie (`user-form-live-check.js`, AJAX avec debounce vers `/admin/users/check-email` / `/admin/users/check-employee-code`).

**Aucune invitation par email n'est envoyée.** Si le champ mot de passe est laissé vide, un mot de passe temporaire est auto-généré à partir du nom+prénom+code employé (translittéré en ASCII) — à communiquer à l'employé hors bande. `resetPassword()` fixe simplement le mot de passe à la valeur littérale `'0000'`, sans email non plus. Quiconque se connecte avec `0000` (ou un mot de passe de moins de 8 caractères) voit un bandeau de rappel sur chaque page et une fenêtre à chaque connexion jusqu'à en choisir un nouveau (`PasswordReminderMiddleware`) ; l'application reste utilisable, mais l'API refuse de lui délivrer un jeton.. Le flux d'import Excel a son propre raccourci `quickCreateUser()` qui auto-génère un email placeholder `@kintai.local` si aucun n'est fourni.

Le sélecteur **Rôle** du formulaire de création liste tous les rôles dynamiques — Owner inclus — dans une seule liste (voir [Roles and Permissions](Roles-and-Permissions#assigning-a-role-to-a-user)) ; choisir Owner masque le sélecteur de magasin puisque ce rôle s'applique à toute l'organisation.

## La page d'édition employé

`/admin/users/{id}/edit` (`editUser()`/`updateUser()`). Atteignable avec seulement `employees.view` ; enregistrer réellement exige `employees.update` — un utilisateur n'ayant que `employees.view` voit la page en **mode lecture seule** (champs désactivés, bandeau d'avertissement, pas d'autosave) plutôt qu'un formulaire qui rejetterait sa sauvegarde.

- **Identité/contact/infos RH** — une grille de cartes (identité, détails personnels, contact, garant, infos employé incluant statut/switch Owner/réinitialisation mot de passe). Enregistre en arrière-plan à chaque modification (autosave à chaque changement de champ, `user-form-autosave.js`) — la paire "Enregistrer"/"Annuler" visible en bas de page est un filet de sécurité explicite, pas le seul moyen de sauvegarder.
- **Tableau Stores** — une ligne par combinaison magasin × type de shift à laquelle l'employé est affecté : magasin, rôle, cotisations sociales (switch inline, auto-enregistré), type de shift, taux de base, taux personnalisé (champ inline, auto-enregistré). Cliquer sur une ligne ouvre une popup pour changer le rôle de cette adhésion, activer/désactiver les cotisations, ou retirer le membre. "Assigner à un magasin" ouvre une modale de sélection plutôt qu'un formulaire inline toujours visible.
- **Rapports** — liens rapides pour démarrer un rapport de démission ou de salaire pour cet employé, par magasin auquel il appartient.

## Recherche

`/admin/users` prend en charge la recherche par nom avec une **correspondance kana/romaji** sur les champs furigana (`kana-search.js`) — taper un nom romanisé fait toujours correspondre un employé dont le nom est stocké en katakana.

## Appartenance aux magasins

Un utilisateur peut appartenir à **plusieurs magasins** (plusieurs lignes `store_user`), chacune avec sa propre affectation de rôle, `staff_code`, `hire_date`, `contract_type`, `hourly_rates`, flag `is_active`, et `deduction_overrides`.

## Taux horaires par magasin

`UserShiftTypeRate` permet de définir un taux horaire personnel pour une combinaison employé + type de shift donnée (unique par paire utilisateur/type de shift), surchargeant le taux par défaut de ce type de shift. Défini/retiré directement depuis le tableau Stores de la page d'édition employé (voir ci-dessus ; `setUserRate()`/`deleteUserRate()`), ou surchargé au niveau d'un shift précis — voir [Shift Scheduling](Shift-Scheduling#manual-shift-adjustment). Utilisé dans tous les calculs de stats et de fiches de paie — voir [Pointage et paie](Time-Clock-and-Payroll).

---
Voir aussi : [Roles and Permissions](Roles-and-Permissions), [Gérer les magasins](Managing-Stores), [Pointage et paie](Time-Clock-and-Payroll)
