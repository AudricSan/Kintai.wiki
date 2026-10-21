# Rôles et permissions

🌐 [English](../Roles-and-Permissions) · **Français** · [日本語](../ja/Roles-and-Permissions)

Le modèle d'autorisation de Kintai est un système RBAC dynamique : au lieu d'une chaîne de rôle codée en dur (`staff`/`manager`/`admin`), les permissions sont accordées à des **rôles** (créés et modifiés par l'Owner), et les rôles sont **affectés** aux utilisateurs, soit globalement, soit avec une portée limitée à un magasin précis.

## Les trois tables

- **`roles`** — `name`, `slug` (auto-généré, unique), `color`, `description`, `is_system`. Il n'existe qu'un seul rôle système : **Owner**, créé à l'installation, en lecture seule (non modifiable, non supprimable), et qui accorde implicitement toutes les permissions partout.
- **`role_permissions`** — quelles clés de permission (ex. `employees.view`, `payroll.generate`) un rôle donné accorde. Les clés sont des paires `catégorie.action` définies dans `PermissionCatalog` (`src/Core/Auth/PermissionCatalog.php`) — voir le tableau des catégories ci-dessous.
- **`role_assignments`** — qui détient quel rôle, et où : `user_id`, `role_id`, `scope_type` (`global` ou `store`), `scope_id` (ID du store, `null` si global). Un utilisateur peut détenir des rôles différents sur des magasins différents, plus une éventuelle affectation globale séparée.

L'application est faite par `PermissionService::can($user, $permissionKey, $storeId)` (`src/Core/Auth/PermissionService.php`) — vrai si l'une des affectations de rôle de l'utilisateur, avec la bonne portée, accorde cette clé. Consommé par `PermissionMiddleware` (web) et `ApiPermissionMiddleware` (API), qui lisent la correspondance route → clé de permission dans `config/permissions.php` / `config/api-permissions.php`.

## Gérer les rôles — `/admin/roles`

Réservé à l'Owner (`AdminRoleController`, `src/UI/Controller/Web/System/AdminRoleController.php`).

- **Liste** (`/admin/roles`) — tous les rôles avec un compteur de titulaires.
- **Créer/modifier** (`/admin/roles/create`, `/admin/roles/{id}/edit`) — nom, couleur, description, et une matrice de permissions : une carte par catégorie, chaque permission sous forme de switch, avec un compteur accordées/total par catégorie et un raccourci "tout sélectionner"/"tout désélectionner". Le rôle Owner s'affiche en lecture seule (rien à éditer — il a tout par construction).
- **Suppression** — bloquée tant que le rôle a encore un titulaire (une ligne `role_assignments`) ; retirer d'abord toutes les affectations.
- **Visibilité des catégories** — une catégorie liée à un bundle désactivé (voir [Feature Flags and Bundles](Activity-Log-and-Settings#feature-flags-and-bundles)) est masquée de la matrice, mais les clés déjà accordées dans cette catégorie sont préservées telles quelles à l'enregistrement et réapparaissent si le bundle est réactivé plus tard.

## Catégories de permissions

| Catégorie | Actions |
| --- | --- |
| `employees` | view, create, update, delete |
| `shifts` | view, create, update, delete, import, export, validate |
| `stores` | view, create, update, delete |
| `payroll` | view, generate, export |
| `documents` | view, create, update, delete |
| `settings` | update |
| `timeoff` | view, create, update, approve, delete |
| `swaps` | view, create, update, approve, delete |
| `timeclock` | view, update, delete |
| `open_shifts` | view, publish, approve |
| `feedbacks` | view, update, delete |
| `daily_reports` | view, create, update, submit, approve, delete |

La liste complète et toujours à jour vit dans `PermissionCatalog::CATEGORIES`. Un rôle nouvellement créé ne part avec rien d'accordé.

## Affecter un rôle à un utilisateur

Il n'y a pas d'écran autonome "affecter un rôle" — l'affectation se fait là où vous gérez déjà l'appartenance aux magasins et les employés :

- **Ajouter un membre à un magasin** (`/admin/stores/{id}/members`, ou depuis la modale "Assigner à un magasin" de la page d'édition employé) — le menu déroulant de rôle liste tous les rôles non-système (`RoleAssignmentSyncService::assignableStoreRoles()`), créant une affectation à portée `store`.
- **Changer le rôle d'un membre** — même menu déroulant, sur le tableau des membres du magasin / le tableau Stores de la page d'édition employé (voir [Managing Employees](Managing-Employees#the-employee-edit-page)).
- **Compte Owner** — le switch "Compte Owner" du formulaire de création/édition utilisateur crée (ou retire) une affectation à portée `global` vers le rôle système Owner, plutôt qu'un simple basculement du flag `is_admin`. Le sélecteur "Rôle" unifié du formulaire de création liste l'Owner aux côtés de tous les rôles dynamiques dans une seule liste.

## Comportement de la portée

- Une affectation à **portée magasin** n'accorde la permission que pour ce magasin précis — `PermissionMiddleware` resserre `managed_store_ids` aux magasins où la clé vérifiée est effectivement accordée, et les contrôleurs filtrent leurs données selon cette liste.
- Une affectation à **portée globale** (n'importe quel rôle, pas seulement Owner) accorde la permission partout, sans restriction de magasin.
- Un utilisateur peut cumuler plusieurs affectations (ex. rôle `manager` sur le Store A, rôle personnalisé `cashier` sur le Store B) — les permissions sont l'union de tout ce qui est actuellement accordé.

## Exceptions en libre-service

Quelques actions contournent entièrement le système de permissions pour "ses propres" données, quel que soit le rôle : pointer soi-même, demander son propre congé, créer/soumettre son propre rapport journalier, soumettre son propre feedback. Voir [API Reference](API-Reference#authorization-rbac) pour les règles exactes self/membership côté API.

---
Voir aussi : [Managing Employees](Managing-Employees), [Managing Stores](Managing-Stores), [Security Overview](Security-Overview), [API Reference](API-Reference#authorization-rbac)
