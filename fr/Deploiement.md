# Déploiement

🌐 [English](../Deployment) · **Français** · [日本語](../ja/デプロイ)

**Qui :** la personne qui héberge Kintai. Cette page liste ce que vous pouvez configurer et où. La plupart des gens ne touchent qu'à `.env`.

## Serveur web

Faites pointer la racine du site sur `public/`. Tout le reste (`src/`, `config/`, `storage/`, `vendor/`) ne doit pas être accessible depuis Internet. Le `.htaccess` à la racine et celui de `public/` gèrent déjà la réécriture d'URL pour Apache ; pour Nginx, envoyez toute requête qui n'est pas un vrai fichier vers `public/index.php`.

Utilisez le **HTTPS** en production : le push navigateur, l'application installable et Google Agenda en ont besoin, et le cookie de session devient automatiquement `Secure` sur les requêtes HTTPS.

## Fichiers de configuration

| Fichier | Contrôle | Modifié par |
|---|---|---|
| `.env` | tout ce qui dépend de l'environnement (voir ci-dessous) | vous |
| `config/database.local.php` | pilote et identifiants de la base en service, écrits par l'installateur | l'installateur — ne le commitez jamais |
| `config/database.php` | connexions par défaut (`sqlite` dans `storage/app/database.sqlite`, `mysql` depuis `.env`) | les développeurs |
| `config/app.php` | nom, mode debug, fuseau horaire, langue par défaut, URL publique, version | `.env` pour tout sauf la version |
| `config/session.php` | nom du cookie de session, durée (2 h par défaut), options | `.env` |
| `config/mail.php` | pilote d'envoi et réglages SMTP | `.env` |
| `config/push.php` | push mobile (Firebase Cloud Messaging) | `.env` |
| `config/license.php` | bundles activés par défaut tant que l'Owner n'a pas choisi dans **Bundles** | les développeurs |
| `config/official-bundles.php` | slugs des bundles maintenus par le projet Kintai | les développeurs |
| `config/middleware.php`, `config/routes.php` | chaîne de traitement des requêtes et table des routes | les développeurs |

La version du Core se trouve dans `config/app.php` et est réécrite par la mise à jour automatique ; ne la modifiez pas.

## Variables d'environnement (`.env`)

Copiez `.env.example` vers `.env`. L'installateur crée le fichier s'il manque.

| Groupe | Variables |
|---|---|
| Application | `APP_NAME`, `APP_ENV`, `APP_DEBUG` (gardez `false` en production), `APP_URL` (adresse publique ; prime sur celle enregistrée dans les paramètres), `APP_TIMEZONE` (défaut `Asia/Tokyo`), `APP_LOCALE` (langue par défaut) |
| E-mail | `MAIL_DRIVER` (`smtp` ou `native`), `MAIL_FROM_ADDRESS`, `MAIL_FROM_NAME`, `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD`, `MAIL_ENCRYPTION` — voir [E-mail et push](E-mail-et-push) |
| Base de données | `DB_DRIVER` (`sqlite`/`mysql`), `DB_CONNECTION`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`, `DB_CHARSET`, `DB_COLLATION`, `DB_PREFIX` |
| Session | `SESSION_NAME`, `SESSION_LIFETIME` (secondes), `SESSION_SECURE`, `SESSION_HTTPONLY`, `SESSION_SAMESITE` |
| Push mobile | `PUSH_FCM_ENABLED`, `PUSH_FCM_PROJECT_ID`, `PUSH_FCM_CREDENTIALS_PATH` (un fichier dans `storage/`) |
| Mises à jour | `GITHUB_UPDATE_REPO` (défaut `AudricSan/Kintai`), `GITHUB_UPDATE_TOKEN` (seulement pour un dépôt privé ou pour relever les limites de l'API), `GITHUB_ISSUES_TOKEN` |
| Serveur de licences | `LICENSE_SERVER_URL`, `LICENSE_SERVER_API_KEY`, `LICENSE_SERVER_PUBLIC_KEY_B64`, `LICENSE_SERVER_CHECK_INTERVAL_HOURS`, `LICENSE_SERVER_GRACE_PERIOD_DAYS` |
| Autre | `KINTAI_STORAGE_PATH` (déplacer `storage/` hors de l'arborescence web) |

`.env` n'est pas touché par la mise à jour automatique : vos réglages survivent aux mises à jour.

## Dossiers à protéger et à sauvegarder

`storage/` contient la base (SQLite), les fichiers envoyés, les bundles, les journaux et les sauvegardes ; `config/database.local.php` et `.env` contiennent vos identifiants. Sauvegardez les trois — les [sauvegardes](Sauvegardes-et-mises-a-jour) intégrées couvrent `storage/` et la base.

## Héberger plusieurs clients

L'offre managée de Kintai fait tourner **une instance et une base par client** — voir [Multi-Tenancy](Multi-Tenancy).

---
Voir aussi : [Installation](Installation), [Tâches planifiées](Taches-planifiees), [Sauvegardes et mises à jour](Sauvegardes-et-mises-a-jour)
