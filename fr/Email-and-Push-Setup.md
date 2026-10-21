# E-mail et push

🌐 [English](../Email-and-Push-Setup) · **Français** · [日本語](../ja/Email-and-Push-Setup)

**Qui :** la personne qui héberge Kintai. Vérifiez le résultat dans **Paramètres › Notifications** (état de chaque canal + notification de test).

## Adresse publique

Les liens des e-mails, les liens de désabonnement et Google Calendar ont besoin de l'**URL publique** de l'instance : `APP_URL` dans `.env`, ou l'adresse saisie dans l'[Assistant d'installation](Setup-Wizard) / les réglages. `APP_URL`, quand elle est définie, l'emporte.

## E-mail

À régler dans l'Assistant d'installation (un e-mail de test est envoyé avant l'enregistrement) ou dans `.env` :

```
MAIL_DRIVER=smtp        # ou native (mail() de PHP)
MAIL_FROM_ADDRESS=kintai@votre-domaine.example
MAIL_FROM_NAME=Kintai
MAIL_HOST=smtp.example.com
MAIL_PORT=465
MAIL_USERNAME=...
MAIL_PASSWORD=...
MAIL_ENCRYPTION=ssl
```

Utilisez une adresse de votre propre domaine avec SPF/DKIM, sinon les messages finissent en spam. L'envoi est synchrone avec un court délai : un serveur de messagerie lent ne bloque jamais l'action à l'origine du message, l'échec est journalisé.

## Push navigateur (Web Push, sans Firebase)

Rien à configurer : les **clés VAPID** de l'instance sont créées automatiquement à l'installation ou à la migration et gardées en base. Prérequis :

- **HTTPS** (sauf `localhost`) ;
- extensions PHP `curl`, `openssl`, `mbstring` ;
- le `openssl.cnf` de secours fourni dans `config/` couvre les installations PHP qui n'en ont pas (surtout Windows).

« Régénérer les clés VAPID » (Paramètres › Notifications) invalide tous les abonnements ; les navigateurs se réabonnent au prochain chargement de page.

## Push mobile (pour la future application native)

Nécessite un projet Firebase : renseignez `config/push.php` (identifiant du projet et identifiants du compte de service) et activez-le. Sans cela, le canal est indiqué « désactivé », rien d'autre n'est affecté.

---
Voir aussi : [Notifications](Notifications), [Tâches planifiées](Scheduled-Tasks), [Dépannage](Troubleshooting)
