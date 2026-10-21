# Pointage et paie

🌐 [English](../Time-Clock-and-Payroll) · **Français** · [日本語](../ja/Time-Clock-and-Payroll)

## Pointer

`Timeclock` : `user_id`, `store_id`, `shift_id` (lien nullable vers un shift planifié), `shift_date`, `clock_in_time`, `clock_out_time` (nullable tant qu'actif), `duration_minutes` (nullable tant qu'actif), `clock_in_ip`/`clock_out_ip`, `notes`.

Les employés pointent depuis `/employee/timeclock` — endpoints authentifiés par session classique (pas l'API à token Bearer). Pointer en entrée alors qu'on est déjà pointé lève une erreur de conflit ; pointer en sortie ferme l'entrée active et calcule `duration_minutes`.

Les admins peuvent lister, corriger manuellement (`clock_in_time`/`clock_out_time`, recalculant la durée), ou supprimer des entrées de pointage sur `/admin/timeclocks`.

## Estimation de la paie

`ShiftWageCalculator::costOf()` (`src/Core/Services/ShiftWageCalculator.php`) est le **point de résolution unique** du coût d'un shift, utilisé de façon cohérente partout où une paie estimée est affichée — le rapport de salaire admin, la colonne « Paie est. » de la liste du personnel, et le dashboard employé appellent tous la même méthode, si bien qu'un même shift produit toujours le même montant partout. Ordre de résolution : `hourly_rate_override` manuel par shift → taux personnel `UserShiftTypeRate` → taux par défaut du type de shift → 0 pour le taux ; `net_minutes_override` → `duration_minutes - pause_minutes` pour les minutes nettes — voir [Planning des shifts](Shift-Scheduling#ajustement-manuel-dun-shift). Une méthode séparée, `calculate()`, répartit les minutes d'un shift entre les « bandes » de types de shift qui se chevauchent (gère les shifts passant minuit) — utilisée lors de la confirmation d'un import Excel pour renseigner `shifts.estimated_salary`/`wage_breakdown`.

## Rapports de salaire

Groupe de routes `/admin/stores/{id}/reports/salary*` et une liste globale multi-magasins sur `/admin/reports/salary` (`AdminSalaryReportController`, bundle `src/Bundles/SalaryReport/`).

- **Période :** choisissez un mois calendaire, ou une **plage de dates personnalisée** — dans les deux cas, `GET .../reports/salary/calculate` recalcule les heures, la paie et les déductions en direct à partir des shifts à chaque changement de période, au lieu de ne calculer qu'une fois au chargement de la page.
- **Détail du calcul :** un bouton « Voir le détail du calcul » ouvre un modal montrant, par employé (rapport magasin entier) ou par shift (rapport scopé à un employé), le détail sous-jacent — pour un rapport scopé à un employé, **chaque shift de la période** (jour, date, type, horaire, heures brut/pause/net, taux, montant, avec totaux), pas seulement le résumé agrégé brut/déductions/net.
- **Rapports scopés à un employé :** déclenchés depuis le bouton 💰 sur `/admin/users`, un rapport peut être limité à un seul employé plutôt qu'à tout le magasin — les champs propres à tout le magasin (effectif actif, embauches, départs) sont masqués dans ce cas.
- **Édition :** recalculer un rapport déjà enregistré demande confirmation avant d'écraser les valeurs sauvegardées, et n'écrase jamais silencieusement une surcharge manuelle de taux/minutes d'un shift (voir [Planning des shifts](Shift-Scheduling#ajustement-manuel-dun-shift)) — le bouton de recalcul ne fait que re-sommer les shifts, chacun portant déjà son propre ajustement.

## Fiches de paie

Si les paramètres de déduction d'un magasin sont activés **et** que l'employé est marqué `subject_to_deductions`, la fiche de paie applique les déductions en pourcentage santé/retraite/assurance chômage/impôt sur le revenu plus une taxe résidente mensuelle forfaitaire (taux configurés par magasin — voir [Gérer les magasins](Managing-Stores#paramètres-de-magasin-tables-séparées-même-formulaire)), donnant le salaire net. Rendu en vue web et export PDF depuis la page employé du magasin.

---
Voir aussi : [Gérer les employés](Managing-Employees), [Gérer les magasins](Managing-Stores), [Planning des shifts](Shift-Scheduling), [Rapports journaliers et documents RH](Daily-Reports-and-HR-Documents)
