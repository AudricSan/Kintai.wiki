# Calendars: iCal and Google Calendar

🌐 **English** · [Français](fr/Agendas-iCal-et-Google-Agenda) · [日本語](ja/カレンダー連携iCalとGoogle)

Two ways to see your shifts in your own calendar app. Both live in **Profile › iCal**.

| | iCal subscription | Google Calendar link |
|---|---|---|
| Works with | Google, Apple, Outlook, Thunderbird… | Google Calendar only |
| Needs | nothing | the Owner has set up Google (see below) |
| Update speed | set by the calendar app — **Google rereads a subscription only every ~12–24 h** | within moments of any schedule change |
| Direction | Kintai → calendar | Kintai → Google only (editing in Google changes nothing in Kintai) |

## iCal subscription

One private feed per store you work in, created on first visit. Each store has buttons **Add to Google Calendar**, **Add to Outlook**, **Apple / webcal** and **Copy link**; **Regenerate** issues a new secret address and cancels the old one. The feed (`/ical/{token}/{store_id}/shifts.ics`) needs no sign-in — the secret address is the only protection, so do not share it. It contains shifts from 30 days back (deleted ones appear as cancelled) and approved leave as all-day events, in your language. The feed answers "not modified" (HTTP 304) to calendar apps when nothing changed.

## Google Calendar link (automatic sync)

1. Click **Connect Google Calendar** and choose the calendar's name: the **company name** or the name of **one of your stores** (changeable later).
2. Approve on Google's page. Kintai creates its **own dedicated calendar** and can access **only that calendar** — never the rest of your agenda.
3. Your shifts (title = shift type and store, location = store address, store time zone, notes and a link to the planning day, one colour per store) and your approved leave (all-day, a reserved colour) appear, for **7 days back to 90 days ahead**. No pay data is ever sent.

The tab shows the account, the calendar, the last synchronisation and any problem. **Resync now** queues everything again; **Disconnect** revokes the access at Google and can also delete the Kintai events. If Google withdraws access (you removed it, the token expired), the tab turns red, you get a "calendar sync interrupted" notification and just have to reconnect.

## For Owners: setting up Google

Each instance uses **its own Google Cloud project** (Kintai ships no shared key):

1. In the [Google Cloud console](https://console.cloud.google.com/) create a project and enable the **Google Calendar API**.
2. Configure the OAuth consent screen (external), add the scopes `calendar.app.created`, `openid`, `email`.
3. Create an **OAuth client ID** of type **Web application**. Under *Authorised redirect URIs* paste the address shown in **Settings › Calendars** (`https://your-domain/profile/calendar/google/callback`).
4. In **Settings › Calendars** enter the client ID and secret, tick **Allow Google Calendar linking**, save, then press **Test credentials**.
5. Schedule the `calendar-sync` task **every minute** ([Scheduled Tasks](Scheduled-Tasks)); without it nothing is pushed to Google.

> While the Google project is in **Testing** mode, tokens expire after **7 days** and only listed test users can connect. Publish the consent screen for lasting use.

The secret is stored encrypted and is never shown again; leaving the field empty keeps the saved one.

---
See also: [Profile and Preferences](Profile-and-Preferences), [Notifications](Notifications), [Shift Scheduling](Shift-Scheduling)
