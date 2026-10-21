# Open Shifts and Shift Swaps

🌐 **English** · [Français](fr/Open-Shifts-and-Swaps) · [日本語](ja/Open-Shifts-and-Swaps)

## Open shifts & claims

`ShiftClaim`: `shift_id`, `user_id`, `store_id`, `status` (default `pending`), `note`, `claimed_at`, `resolved_at`/`resolved_by`.

A shift becomes "open" via `Shift.is_open = 1` — either set at creation (unassigned + open) or by "publishing" an already-assigned shift. Unpublishing a shift also auto-withdraws any pending claims.

- **Employees** browse `/employee/open-shifts` (scoped to their own stores) and claim one (guards: must be open and unassigned, employee must be a store member, no duplicate pending/approved claim) or withdraw a pending claim.
- **Admins** see all open shifts with their claims at `/admin/open-shifts`. Approving a claim assigns the shift to that claimant, closes the marketplace (`is_open = 0`), and auto-rejects the other pending claims for that shift. Both approve/reject guard against double-resolving.

## Shift swaps

`ShiftSwapRequest`: `store_id`, `requester_id`, `target_user_id`, `requester_shift_id`, `target_shift_id`, `status` (default `pending`), `reason`.

**Employee-initiated flow (peer-to-peer):** the requester picks one of their own future shifts and a colleague + one of the colleague's future shifts. The colleague sees it under "received swaps" and can accept or refuse; the requester can cancel while still pending. **Peer acceptance alone does not move the shifts** — an admin approval is still required.

**Admin flow:** admins see all swap requests at `/admin/swap-requests`. Approving actually swaps the `user_id` on both `Shift` rows. Deleting a request that had been accepted reverses the swap back to the original assignees. Admins can also directly force a swap between two employees with no acceptance workflow at all (created already `accepted`), guarded against same-day conflicts.

---
See also: [Shift Scheduling](Shift-Scheduling), [Availability and Time Off](Availability-and-Time-Off)
