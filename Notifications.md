# Notifications

🌐 **English** · [Français](fr/Notifications) · [日本語](ja/Notifications)

Kintai tells you about what concerns you through up to four channels: the **bell** in the top bar, **browser push** (also on the installed [app](Install-the-App)), **mobile push** (for the future native app) and **e-mail**.

## The bell and the full list

- The bell shows only **unread** notifications. Clicking one opens **the exact item** it is about (a shift day, a request, a message…) and removes it from the bell; so does visiting that item yourself. The bell also offers **Mark all read** and a permanent **View all notifications** link.
- `/notifications` keeps the **full history**, read and unread. Read notifications are purged after the retention delay set by the Owner (90 days by default); an unread notification is never deleted.
- A new notification appears without reloading the page (the bell and toasts update in all open tabs).

## Choosing what you receive

**Profile › Notifications** lists every notification type, grouped by category, with a **Push** and an **E-mail** switch per type. The bell cannot be switched off. By default push is on for every type and e-mail only for the decisions that touch your schedule (new shift, deleted shift). Bundles add their own types to the list while they are enabled.

**Quiet hours** (e.g. 22:00 → 07:00, instance time zone, may cross midnight): push still arrives but **without sound or vibration**, and e-mails are sent as usual. Nothing is held back.

**E-mail** carries a signed unsubscribe link for that type; it works without signing in. **Browser push** needs your permission on each browser or device; the same tab shows whether it is active, and special cases (permission denied, unsupported browser, iPhone/iPad outside an installed app).

## For Owners: Settings › Notifications

- **Retention delay** for read notifications (7 days minimum).
- **State of each channel**: bell, browser push (missing PHP extensions, missing keys, number of subscriptions), e-mail (configured, public URL known) and mobile push (FCM).
- **Send a test notification** to yourself through every active channel.
- **Regenerate the VAPID keys** (all browser subscriptions become invalid and re-subscribe at the next page load).
- **System alerts** (Owners only, once per change, gone from the bell by themselves once the cause is fixed): Kintai update available, migrations pending, bundle updates (grouped), failed or stale automatic backup, a misconfigured channel, license quota reached. They rely on the scheduled task `system-notifications` and, without it, on an Owner's navigation (at most once an hour, local checks only).

Setup details: [E-mail and Push Setup](Email-and-Push-Setup) and [Scheduled Tasks](Scheduled-Tasks).

## API

Preferences are also available at `GET|PUT /api/v1/users/{user_id}/notification-preferences` ([API Reference](API-Reference)). Bundle authors declare their types with `Bundle::notificationTypes()` and mark them read from their detail pages: see [Creating a Bundle](Creating-a-Bundle).

---
See also: [Feedback](Feedback), [Messaging](Messaging), [Install the App](Install-the-App)
