# Planning des shifts

🌐 [English](../Shift-Scheduling) · **Français** · [日本語](../ja/Shift-Scheduling)

## Types de shifts

`ShiftType` : `name`, `code` (n'est plus requis unique par magasin), `start_time`/`end_time` par défaut, `hourly_rate` (paie par défaut pour ce type), `color` (hex, défaut `#3B82F6`), `sort_order`, `is_active`. Géré à `/admin/shift-types*` (`AdminShiftTypeController`). Les nouveaux types ont par défaut `08:00`–`16:00`, couleur `#6366f1`.

Un type de shift peut désormais être **activé sur plusieurs magasins**, via une table pivot `shift_type_stores` (un type appartenait auparavant à exactement un seul magasin). `/admin/shift-types` s'ouvre sur une matrice magasin×type — une ligne par type de shift, une colonne par magasin, chaque cellule étant un switch qui active/désactive instantanément ce type pour ce magasin (`admin.shift_types.toggle_store`) — au-dessus de la liste classique création/édition/suppression. Désactiver le dernier magasin restant d'un type est refusé. Créer ou éditer un shift ne propose/accepte que les types de shift réellement activés pour le magasin de ce shift.

Les types de shifts déterminent la couleur affichée sur les blocs calendrier/timeline, et le taux horaire par défaut utilisé par le calculateur de paie quand aucune surcharge personnelle `UserShiftTypeRate` (ni surcharge manuelle par shift, voir ci-dessous) ne s'applique.

## Créer et visualiser les shifts

Champs `Shift` : `store_id`, `user_id` (nullable = non assigné/ouvert), `shift_date`, `start_time`/`end_time`, `shift_type_id`, `cross_midnight`, `pause_minutes`, `duration_minutes`, `notes`, `estimated_salary`, `wage_breakdown` (JSON), plus les champs d'ajustement manuel ci-dessous. Contrôleur : `AdminShiftController` (`/admin/shifts*`).

Vues disponibles : liste, calendrier mensuel, timeline hebdomadaire/3-jours façon Gantt (avec variante imprimable), et vue jour. Les employés voient la même timeline pour « mon planning » plus leurs propres vues semaine/calendrier.

- **Glisser-déposer :** création par glisser (`quickShift`) et replanification par glisser (`moveShift`) — activé uniquement quand le visualiseur `can_manage` ce magasin.
- **Actions en masse :** suppression jusqu'à 100 shifts par requête.
- **Détection de chevauchement/conflit :** vérification par paires par employé (gère `cross_midnight`), plus une vérification « shift trop court » contre le `min_shift_minutes` du magasin. `resolveNewerConflict()` peut auto-supprimer le plus ancien de deux shifts en conflit, un par un ou en masse pour tout un mois.
- **Garde congés :** créer/éditer/déplacer un shift sur une date où l'employé a une demande de congé **approuvée** est bloqué — voir [Disponibilités et congés](Availability-and-Time-Off).

## Ajustement manuel d'un shift

Le formulaire de shift propose une section optionnelle « Ajustement manuel » pour surcharger, sur un shift précis, le taux horaire (`hourly_rate_override`) et/ou les minutes actives/nettes (`net_minutes_override`) — sans changer ses horaires planifiés. Un champ laissé vide retombe sur la résolution automatique normale.

`ShiftWageCalculator::costOf()` (`src/Core/Services/ShiftWageCalculator.php`) est le point de résolution unique, utilisé de façon cohérente par le rapport de salaire, la liste du personnel, et le dashboard employé :
- **Taux :** `hourly_rate_override` → taux personnel `UserShiftTypeRate` → `hourly_rate` par défaut du type de shift → 0.
- **Minutes nettes :** `net_minutes_override` → `duration_minutes - pause_minutes`.

Un shift ajusté est signalé par une icône crayon dans la liste des shifts et dans le détail shift-par-shift d'un rapport de salaire. Recalculer un rapport de salaire ne peut jamais écraser silencieusement un ajustement manuel — le bouton de recalcul ne fait que re-sommer les shifts existants, chacun portant déjà sa propre surcharge.

## Import Excel

Contrôleur : `AdminShiftImportController` (`/admin/shifts/import*`), service : `ExcelShiftImportService`. Pipeline en trois phases, paramétré par magasin via les paramètres d'import Excel ([Gérer les magasins](Managing-Stores#paramètres-de-magasin-tables-séparées-même-formulaire)) :

1. **Détection visuelle** — scanne les couleurs/bordures des cellules sur une feuille de planning en grille façon japonaise (colonnes = tranches horaires, lignes = blocs de jour).
2. **Qualification métier** — un score de confiance (0–100) par segment détecté : nom d'employé valide (+40), bordures haut/bas présentes (+20), durée ≥4h (+10), ≥8h (+10 bonus). Les segments à faible confiance sont signalés comme des absences probables plutôt que de vrais shifts.
3. **Déduplication** — retire les détections en double ; les segments de bruit courts (<30 min) sont fusionnés ou supprimés.

Déroulé : upload (max 20 Mo, archivé sous `storage/uploads/{magasin}/`, 5 derniers conservés) → lignes analysées mises en correspondance avec les utilisateurs existants par nom exact ou un alias sauvegardé, restreint aux membres de ce magasin (un nom partagé avec un employé d'un autre magasin ne fait jamais de correspondance croisée) → conflits signalés (`db_exact_match`/`db_overlap`/`db_duplicate`) → **page de prévisualisation** où l'admin peut éditer/ignorer des lignes ou créer rapidement un employé non reconnu → **confirmation** : calcule la durée/le passage minuit, applique les règles de pause auto, lance le calculateur de paie, supprime les shifts existants en chevauchement avant l'insertion, et retire les shifts devenus obsolètes dans la plage importée. Les alias nom→utilisateur sont sauvegardés par magasin pour la prochaine fois.

## Shifts ouverts et prises en charge

Voir [Shifts ouverts et échanges](Open-Shifts-and-Swaps).

---
Voir aussi : [Gérer les magasins](Managing-Stores), [Shifts ouverts et échanges](Open-Shifts-and-Swaps), [Pointage et paie](Time-Clock-and-Payroll)
