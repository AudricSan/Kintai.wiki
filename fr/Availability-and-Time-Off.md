# Disponibilités et congés

🌐 [English](../Availability-and-Time-Off) · **Français** · [日本語](../ja/Availability-and-Time-Off)

## Disponibilités hebdomadaires

`Availability` : `user_id`, `store_id`, `day_of_week` (0–6), `start_time`, `end_time`, `is_available`.

Il n'y a **aucun contrôleur admin dédié** pour éditer les disponibilités d'un employé — c'est en libre-service uniquement, depuis la page de profil de l'employé (`POST /employee/profile/availability`). Sauvegarder remplace toutes les lignes existantes pour ce magasin : une ligne par jour de semaine, soit `is_available = 1` avec les horaires choisis, soit une ligne placeholder `00:00–23:59`/`is_available = 0`. Une API REST (`AvailabilityController`) existe pour du CRUD programmatique si un outillage côté admin est nécessaire — voir [Référence API](API-Reference#disponibilités).

## Demandes de congés

`TimeoffRequest` : `user_id`, `store_id`, `start_date`, `end_date`, `type` (`vacation`/`sick`/`personal`/`unpaid`/`other`), `status` (défaut `pending`), `reason`, `admin_note`, `processed_by`/`processed_at`.

- Les **employés** soumettent une demande (`/employee/timeoff`, reste `pending`) et peuvent l'annuler tant qu'elle est en attente.
- Les **admins** (`/admin/timeoff`) peuvent approuver ou refuser une demande en attente (notifie l'employé dans les deux cas), ou créer un congé **directement approuvé** au nom d'un employé (ex. congé imposé/arrêt maladie) — court-circuitant complètement l'étape de demande. Supprimer une entrée de congé fonctionne quel que soit son statut, utile pour retirer un congé approuvé du calendrier.

Un congé approuvé bloque la création d'un shift pour cet employé à cette date — voir [Planning des shifts](Shift-Scheduling#créer-et-visualiser-les-shifts).

---
Voir aussi : [Planning des shifts](Shift-Scheduling), [Shifts ouverts et échanges](Open-Shifts-and-Swaps)
