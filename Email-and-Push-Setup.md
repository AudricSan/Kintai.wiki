# E-mail and Push Setup

🌐 **English** · [Français](fr/Email-and-Push-Setup) · [日本語](ja/Email-and-Push-Setup)

**Who:** whoever hosts Kintai. Check the result in **Settings › Notifications** (state of each channel + test notification).

## Public address

E-mail links, unsubscribe links and Google Calendar need the instance's **public URL**: `APP_URL` in `.env`, or the address entered in the [Setup Wizard](Setup-Wizard) / settings. `APP_URL`, when set, wins.

## E-mail

Set in the Setup Wizard (a test e-mail is sent before saving) or in `.env`:

```
MAIL_DRIVER=smtp        # or native (PHP mail())
MAIL_FROM_ADDRESS=kintai@your-domain.example
MAIL_FROM_NAME=Kintai
MAIL_HOST=smtp.example.com
MAIL_PORT=465
MAIL_USERNAME=...
MAIL_PASSWORD=...
MAIL_ENCRYPTION=ssl
```

Use an address on your own domain with SPF/DKIM, otherwise messages end up in spam. Sending is synchronous with a short timeout: a slow mail server never blocks the action that triggered it, the failure is logged.

## Browser push (Web Push, no Firebase)

Nothing to configure: the instance's **VAPID keys** are created automatically at install or migration and kept in the database. Requirements:

- **HTTPS** (except `localhost`);
- PHP extensions `curl`, `openssl`, `mbstring`;
- the `openssl.cnf` fallback shipped in `config/` covers PHP installs without one (mostly Windows).

"Regenerate VAPID keys" (Settings › Notifications) invalidates every subscription; browsers re-subscribe on the next page load.

## Mobile push (for the future native app)

Needs a Firebase project: fill `config/push.php` (project ID and service-account credentials) and enable it. Without it the channel is reported "disabled", nothing else is affected.

---
See also: [Notifications](Notifications), [Scheduled Tasks](Scheduled-Tasks), [Troubleshooting](Troubleshooting)
