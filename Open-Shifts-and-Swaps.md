# Open Shifts and Shift Swaps

🌐 **English** · [Français](fr/Shifts-ouverts-et-echanges) · [日本語](ja/オープンシフトとシフト交換)

Two ways for the schedule to adapt without a manager rebuilding it: **open shifts** (anybody can apply for a shift offered on a board) and **swaps** (two colleagues exchange shifts). Both need a manager's final decision.

## Open shifts

**Requires:** the `shift-claim` bundle. **Where:** menu **Requests › Shift Bidding**.

### For employees

1. Open **Shift Bidding**. The board lists the shifts on offer in your stores, with date, hours and the manager's note.
2. Click **Apply** (you can add a note). You see your status: pending, approved, rejected or withdrawn.
3. Change your mind? **Withdraw application** while it is still pending.
4. You are notified of the answer. If you are approved, the shift is now in your schedule.

You can apply once per shift, and only for shifts of a store you belong to.

### For managers

**Post to board** — in **Shift Bidding › Publish a shift**, choose an already scheduled shift to offer (for instance when someone cannot come), or **create a new shift** directly for the board. Add an optional **board note**. Employees of the store are notified ("Shift available"). **Remove from board** takes it back and withdraws pending applications.

**Pending applications** — each application shows who applied and when. **Approve** gives the shift to that person; the shift leaves the board and the other applicants are told they were not selected. **Reject** refuses one. If the shift was handed over by someone, they are told it is no longer in their schedule.

Permissions: *Open shifts › view / publish / approve*.

## Shift swaps

**Requires:** the `shift-swap` bundle. **Where:** menu **Requests › Shift Swaps**.

A swap is made in three steps — you pick a colleague, one of **your** future shifts, and one of **their** future shifts. Shifts that would give someone two shifts on the same day are not offered.

### The flow

1. **Request a swap** (employee). Choose the colleague, your shift, their shift, an optional reason. The colleague is notified.
2. **The colleague** finds it under *Received requests* and **accepts** or **refuses**. You can **cancel** your request while it is pending. After acceptance the status reads "Swap accepted — waiting for manager validation".
3. **A manager approves.** Only then are the two shifts actually exchanged and both people notified. Accepting between colleagues alone changes nothing in the schedule.

Your own requests are under *Sent requests*; **History** keeps the past ones.

### For managers

**Pending swaps** lists requests waiting for approval; **Approve** or **Refuse**. You can also **create a swap directly** between two employees (choose the two people, then each shift), applied at once with no acceptance step, with the same same-day conflict check.

**Delete** a swap that was applied: the shifts return to their original owners ("The shifts will be reverted to their original state").

Permissions: *Shift swaps › view / create / update / approve / delete*.

---
See also: [Shift Scheduling](Shift-Scheduling), [Availability and Time Off](Availability-and-Time-Off), [Notifications](Notifications)
