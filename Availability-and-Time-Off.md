# Availability and Time Off

🌐 **English** · [Français](Disponibilites-et-conges) · [日本語](勤務可能時間と休暇)

## Weekly availability

**Who:** every employee, for themself. **Where:** your name in the top bar › **Profile** › **Availability** tab.

State when you can work: for each store you belong to and each day of the week, mark yourself **available** and enter your hours, or leave the day unavailable. Saving a store's availability replaces what you entered before for that store.

Availability is information, not a restriction: Kintai never blocks a shift because of it. When a manager schedules you on a day you marked unavailable, they see a red warning — "Aiko marked Sunday as unavailable (2026-08-02). Schedule this shift anyway?" — with two buttons: **Cancel** (the main action) and **Force the schedule**, which saves the shift anyway ([Shift Scheduling](Shift-Scheduling#alerts)). Nothing is said if you never filled in your availability. It is also exposed to other tools through the [API](API-Reference#availabilities).

## Time off

**Requires:** the `timeoff` bundle. **Where:** menu **Requests › Time-off**.

### Asking for leave (employee)

1. **New leave** — choose the store if needed, the **type** (vacation, sick, personal, unpaid, other), the dates **From / To**, and an optional **reason** ("Ex: wedding, doctor…").
2. Send. The request is **Pending** and your managers are notified ("Time off request pending").
3. You are notified when it is approved or refused, with who handled it and when. While it is pending you can **cancel** it ("Cancel this request?").

### Handling requests (manager)

**Requests › Time-off** lists the requests. **Approve** or **Reject** a pending one; the employee is notified either way. Approved leave appears on the **calendar**, in the staff planning, in iCal feeds and in statistics.

You can also **Create a leave** for someone directly — it is added as already approved, useful for imposed leave or a sick note — and **delete** a leave at any time, which removes it from the calendar.

**Approved leave blocks scheduling:** you cannot create, edit or move a shift onto a day when the employee has approved leave.

Permissions: *Time off › view / create / update / approve / delete*. Requesting your own leave never needs a permission.

---
See also: [Shift Scheduling](Shift-Scheduling), [Open Shifts and Swaps](Open-Shifts-and-Swaps), [Profile and Preferences](Profile-and-Preferences)
