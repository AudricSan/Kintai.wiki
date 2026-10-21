# Gérer les magasins

🌐 [English](../Managing-Stores) · **Français** · [日本語](../ja/Managing-Stores)

Seul un **propriétaire global** (`users.is_admin = 1`) peut créer ou supprimer des magasins — les managers de magasin reçoivent une `ForbiddenException` s'ils essaient. Contrôleur : `AdminStoreController` (`src/UI/Controller/Web/Staff/AdminStoreController.php`), logique métier dans `StoreService`.

## Créer / éditer un magasin

Groupe de routes : `/admin/stores*`. Un magasin possède :

| Champ | Notes |
| --- | --- |
| `name`, `code` | `code` est unique |
| `type` | défaut `retail` |
| `timezone`, `currency`, `locale` | défaut `UTC`, `EUR`. Pour JPY, un réglage séparé « Style du symbole yen » choisit entre kanji (円, l'ancien défaut) ou le symbole international (¥) pour l'affichage partout où un montant apparaît |
| `address_street/city/postal/country`, `phone`, `email` | |
| `break_settings` (JSON) | défaut `{"min_shift_hours":6,"break_minutes":60}` |
| `opening_hours` (JSON) | |
| `low_staff_hour_start/end`, `min_staff_per_day` | utilisés pour les alertes de sous-effectif |
| `min_shift_minutes` / `max_shift_minutes` | défaut 120 / 480 — appliqué à la création des shifts |
| `week_start_day` | défaut 1 (lundi) |

Le formulaire d'édition d'un magasin comporte des onglets pour les infos générales, les limites de planning, le mapping d'import Excel, les taux de déduction de paie, et les feature toggles — tous sauvegardés ensemble.

## Paramètres de magasin (tables séparées, même formulaire)

- **Paramètres de déduction** (`store_deduction_settings`, une ligne par magasin) : `enabled`, `health_insurance_rate` (4,99 %), `pension_rate` (9,15 %), `employment_insurance_rate` (0,60 %), `income_tax_rate`, `resident_tax_monthly` — utilisés dans le calcul de déduction des fiches de paie, voir [Pointage et paie](Time-Clock-and-Payroll).
- **Paramètres d'import Excel** (`store_import_settings`) : `col_start/col_end`, `base_hour`, `minutes_per_col`, `block_size`, `shift_rows`, `sheet_filter_pattern`, `auto_pause_after_minutes`, `auto_pause_minutes` — consommés par l'importateur de shifts Excel, voir [Planning des shifts](Shift-Scheduling#import-excel).
- **Feature toggles** (`store_features`, clé composite `store_id`+`feature_key`) : interrupteurs par magasin pour `shifts`, `timeclock`, `timeoff`, `swaps`, `open_shifts`, `messages`, `daily_reports`. Si aucune ligne n'existe pour un magasin, **toutes les fonctionnalités sont considérées activées par défaut**. C'est un réglage plus fin que les flags de bundle globaux dans [Feature Flags et Bundles](Activity-Log-and-Settings#feature-flags-et-bundles) — il permet à un magasin de désactiver, disons, la messagerie pour ses employés même si le bundle Messaging est activé globalement.

## Appartenance à un magasin

Un utilisateur rejoint un magasin via la table pivot `store_user` (voir [Gérer les employés](Managing-Employees) pour les taux et détails d'appartenance, et [Roles and Permissions](Roles-and-Permissions) pour ce que le menu déroulant de rôle affecte réellement). Routes d'appartenance : `/admin/stores/{id}/members` (ajouter/changer de rôle/retirer), et surcharges de déduction par membre à `/admin/stores/{id}/members/{mid}/deductions`.

## Stats, rentabilité, fiches de paie

`AdminStoreController` expose aussi des vues de stats de magasin, de rentabilité, et de fiche de paie par employé avec export PDF — voir [Pointage et paie](Time-Clock-and-Payroll#fiches-de-paie) pour le détail du calcul.

---
Voir aussi : [Gérer les employés](Managing-Employees), [Roles and Permissions](Roles-and-Permissions), [Planning des shifts](Shift-Scheduling)
