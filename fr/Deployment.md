# Déploiement

🌐 [English](../Deployment) · **Français** · [日本語](../ja/Deployment)

## Fichiers de configuration

| Fichier | Contrôle | Qui l'édite |
| --- | --- | --- |
| `config/app.php` | Nom de l'app, flag debug, fuseau horaire (`Asia/Tokyo` par défaut), locale (`ja` par défaut), URL, version | Via `.env` |
| `config/database.php` | Connexions Eloquent par défaut pour `sqlite` (chemin `storage/app/database.sqlite`) et `mysql` (via `env()`) | Fichier de base, versionné — n'y mettez jamais de vrais secrets |
| `config/database.local.php` | Le driver/identifiants **réels** en production, générés par l'installeur/provisioner | **Non commité** — fusionné par-dessus `database.php` par `DatabaseServiceProvider` |
| `config/middleware.php` | Pile de middleware globale + alias de middleware nommés (`auth`, `admin`, `json`, `rate-limit`) | Développeurs |
| `config/routes.php` | La table de routes complète (web + API) | Développeurs |
| `config/official-bundles.php` | Liste les slugs des bundles maintenus par le projet Kintai (par opposition aux bundles tiers) | Développeurs |
| `config/license.php` | `enabled_features` — interrupteur de repli par déploiement quand `/admin/bundles` n'a encore rien défini (voir [Feature Flags](Activity-Log-and-Settings#feature-flags-et-bundles)) | Admin déployant, en cas d'ajout/retrait de bundle |
| `config/auth.php` | Durée de vie du cookie « se souvenir de moi » (30 jours), algo/coût de hachage du mot de passe (bcrypt, coût 12) | Développeurs |
| `config/session.php` | Nom/durée du cookie de session (2h par défaut), flags secure/httponly/samesite | Via `.env` |
| `config/mail.php` | Driver mail (native/SMTP), adresse d'expédition, hôte/port/identifiants SMTP | Via `.env` |

## Variables d'environnement (`.env.example`)

- **Application** : `APP_ENV`, `APP_DEBUG`, `APP_URL`, `APP_TIMEZONE` (défaut `Asia/Tokyo`), `APP_LOCALE` (défaut `ja`), `APP_VERSION` (la ligne de version `X.Y.0` de l'app — seule source de vérité pour `version` dans `config/app.php`, bumpée à la main en même temps que `composer.json` uniquement à l'ouverture d'une nouvelle ligne, voir [Releasing a Version](Releasing-a-Version) ; volontairement exclue de la synchronisation de fichiers du self-updater, donc jamais bumpée automatiquement)
- **Mail/SMTP** : `MAIL_DRIVER`, `MAIL_FROM_ADDRESS`, `MAIL_FROM_NAME`, `MAIL_HOST`, `MAIL_PORT` (465), `MAIL_USERNAME`, `MAIL_PASSWORD`, `MAIL_ENCRYPTION` (ssl)
- **Base de données (MySQL)** : `DB_CONNECTION`, `DB_HOST`, `DB_PORT` (3306), `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`
- **Redis** (optionnel, sessions/queues) : `REDIS_HOST`, `REDIS_PORT` (6379), `REDIS_PASSWORD`
- **Bootstrap CLI provisioner** (optionnel, repli pour `scripts/provision.php`) : `ADMIN_FIRST_NAME`, `ADMIN_LAST_NAME`, `ADMIN_EMAIL`, `ADMIN_PASSWORD`
- **Mise à jour auto (GitHub Releases)** : `GITHUB_UPDATE_REPO` (défaut `AudricSan/Kintai` — dépôt public, aucun token requis), `GITHUB_UPDATE_TOKEN` (nécessaire seulement si le dépôt devient privé, ou pour augmenter les limites de taux de l'API GitHub)

Quelques variables sont bien lues via `env()` ailleurs dans le code mais **ne figurent pas** dans `.env.example` — à définir manuellement si besoin de valeurs non par défaut : `DB_PREFIX`, `DB_CHARSET`, `DB_COLLATION`, `DB_DRIVER`, `SESSION_NAME`, `SESSION_LIFETIME`, `SESSION_SECURE`, `SESSION_HTTPONLY`, `SESSION_SAMESITE`, `APP_NAME`.

## Topologie de déploiement (SaaS)

Le SaaS géré de Kintai suit un modèle **single-tenant orchestré** — voir [Multi-Tenancy](Multi-Tenancy) pour la vue d'ensemble : une instance + une base de données par propriétaire, aucune donnée tenant partagée au niveau du code.
