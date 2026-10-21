# Shifts ouverts et échanges

🌐 [English](../Open-Shifts-and-Swaps) · **Français** · [日本語](../ja/Open-Shifts-and-Swaps)

## Shifts ouverts & prises en charge

`ShiftClaim` : `shift_id`, `user_id`, `store_id`, `status` (défaut `pending`), `note`, `claimed_at`, `resolved_at`/`resolved_by`.

Un shift devient « ouvert » via `Shift.is_open = 1` — soit défini à la création (non assigné + ouvert), soit en « publiant » un shift déjà assigné. Dépublier un shift retire aussi automatiquement les prises en charge en attente.

- Les **employés** parcourent `/employee/open-shifts` (limité à leurs propres magasins) et peuvent prendre en charge un shift (garde-fous : doit être ouvert et non assigné, l'employé doit être membre du magasin, pas de prise en charge en attente/approuvée en double) ou retirer une prise en charge en attente.
- Les **admins** voient tous les shifts ouverts avec leurs prises en charge sur `/admin/open-shifts`. Approuver une prise en charge assigne le shift à ce demandeur, ferme la bourse (`is_open = 0`), et rejette automatiquement les autres prises en charge en attente pour ce shift. Approuver/rejeter se protègent tous deux contre une double résolution.

## Échanges de shifts

`ShiftSwapRequest` : `store_id`, `requester_id`, `target_user_id`, `requester_shift_id`, `target_shift_id`, `status` (défaut `pending`), `reason`.

**Flux initié par l'employé (pair-à-pair) :** le demandeur choisit un de ses propres shifts futurs et un collègue + un des shifts futurs de ce collègue. Le collègue voit ça dans ses « échanges reçus » et peut accepter ou refuser ; le demandeur peut annuler tant que c'est en attente. **L'acceptation du pair seule ne déplace pas les shifts** — une approbation admin reste nécessaire.

**Flux admin :** les admins voient toutes les demandes d'échange sur `/admin/swap-requests`. Approuver échange réellement le `user_id` sur les deux lignes `Shift`. Supprimer une demande qui avait été acceptée inverse l'échange vers les assignations d'origine. Les admins peuvent aussi forcer directement un échange entre deux employés sans aucun flux d'acceptation (créé déjà `accepted`), avec une protection contre les conflits le même jour.

---
Voir aussi : [Planning des shifts](Shift-Scheduling), [Disponibilités et congés](Availability-and-Time-Off)
