# Feedback

🌐 **English** · [Français](fr/Feedback) · [日本語](ja/フィードバック)

**Requires:** the `feedback` bundle. **Where (managers and Owners):** the **Feedbacks** list in the administration area.

Feedback lets employees tell the managers what works and what does not — about a shift, their schedule or the application — without going through a manager first.

## What an employee sends

- a **topic**: *A specific shift*, *My schedule*, *The application* or *Other*;
- a **rating** (1 to 5 stars);
- a **comment**;
- optionally a **past shift** they worked, when the topic is a specific shift;
- optionally **anonymous**: the author is then never shown in the list ("Anonymous").

The device type (desktop or mobile) is recorded with it.

> **Current limitation.** In this version the Core no longer shows a feedback form to employees: the form button that the bundle used to rely on was removed from the footer, which now only offers **Report an issue** (a problem report about the application itself, sent to the project). Feedback can still be submitted through the API (`POST /api/v1/feedbacks`, see [API Reference](API-Reference)). The managers' side below works as described.

## What managers see

**Feedbacks** lists what was received, filtered by **store** and **topic**, limited to the stores you manage. Each entry shows the author (or "Anonymous"), topic, rating, comment and the shift concerned. You can **delete** an entry ("Permanently delete this feedback?"). Managers with the right permission are notified of each new feedback ("New feedback … from … — store").

Permissions: *Feedback › view / update / delete* ([Roles and Permissions](Roles-and-Permissions)).

---
See also: [Notifications](Notifications), [Messaging](Messaging)
