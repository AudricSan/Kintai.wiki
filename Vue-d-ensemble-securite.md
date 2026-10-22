# Vue d'ensemble sécurité

🌐 [English](Security-Overview) · **Français** · [日本語](セキュリティ概要)

**Qui :** les développeurs et les hébergeurs. Pour signaler une vulnérabilité, suivez [SECURITY.md](https://github.com/AudricSan/Kintai/blob/main/SECURITY.md).

## Par conception

- **Isolation.** Une instance et une base par client : aucune fuite entre clients n'est possible au niveau du code ([Multi-Tenancy](Multi-locataire)).
- **Peu de dépendances.** Moins il y a de paquets, plus la surface d'attaque est petite.
- **Pas d'admin par défaut.** L'Owner est créé par l'installateur avec un mot de passe de votre choix (8 caractères minimum).

## Connexion et sessions

- **Web :** cookie de session (`HttpOnly`, `SameSite=Lax`, `Secure` automatiquement en HTTPS, durée de vie de 2 heures par défaut), plus un jeton « se souvenir de moi » facultatif.
- **API :** jetons Bearer vérifiés par `ApiAuthMiddleware` ; les comptes qui ont encore le mot de passe par défaut ou un mot de passe trop court ne peuvent pas obtenir de jeton.
- **Mots de passe :** bcrypt, coût 12. La longueur minimale est 8 ; les comptes créés par un manager démarrent avec le `0000` par défaut et reçoivent un rappel sur chaque page tant qu'ils ne l'ont pas changé.
- **Force brute :** `LoginThrottleMiddleware` bloque la connexion après 20 échecs par IP ou 10 par compte sur 15 minutes ; `RateLimiterMiddleware` limite les points d'accès sensibles ; `ApiRateLimitMiddleware` limite chaque appel `/api/*` par jeton (ou par IP), réglable dans les **Paramètres** ([Journal d'activité et paramètres](Journal-d-activite-et-parametres#longlet-paramètres)).

## Autorisation

Contrôle d'accès par rôles dynamique : les rôles et leurs permissions sont en base ; `PermissionMiddleware` (web) et `ApiPermissionMiddleware` (API) vérifient une clé de permission par route, restreinte aux magasins où l'utilisateur la détient. Les pages réservées à l'Owner utilisent `OwnerOnlyMiddleware`. Voir [Rôles et permissions](Roles-et-permissions) et [Référence API](Reference-API#autorisation-rbac).

## Protections du navigateur

- **CSRF** — chaque requête qui modifie l'état porte un jeton (`CsrfMiddleware`).
- **Content Security Policy** — `script-src 'self' 'nonce-…'` et `style-src 'self' 'nonce-…'`, pas de `'unsafe-inline'`, `object-src 'none'`, `frame-ancestors 'self'`. Un script, un `onclick=` ou un `style="…"` injecté par une faille XSS est ignoré par le navigateur. Dans les vues, vous n'écrivez donc ni gestionnaire d'événement en ligne, ni lien `javascript:`, ni `<script>` sans `nonce="<?= csp_nonce() ?>"` ; utilisez les attributs `data-on-click`, `data-on-change`, `data-args`, `data-submit-on-change`, `data-confirm`, `data-stop-propagation` gérés par `csp-actions.js`. `NoInlineScriptGuardTest` fait échouer le build en cas de violation, bundles compris.
- **Autres en-têtes** — `X-Frame-Options: SAMEORIGIN`, `Referrer-Policy: strict-origin-when-cross-origin`, `X-Content-Type-Options`, et **HSTS** en HTTPS.
- **Échappement** — les vues échappent la sortie ; les styles dynamiques passent par `style_class()` dans un `<style>` protégé par nonce.

## Secrets et données

- Les secrets (`.env`, `config/database.local.php`) ne sont jamais commités ; `storage/` est hors de Git.
- Les valeurs sensibles stockées par Kintai (par exemple les jetons Google Agenda) sont chiffrées en **AES-256-GCM** (`SecretBox`).
- Les points d'accès cron demandent un jeton limité à une tâche ; les archives de mise à jour et de bundle sont vérifiées (SHA-256 et commit épinglé) avant toute écriture ([Publier une version](Publier-une-version)).
- Les fichiers envoyés sont servis par des routes authentifiées, pas directement depuis `storage/`.

## Audit et vie privée

Le [journal d'activité](Journal-d-activite-et-parametres#journal-dactivité) enregistre les actions sensibles avec l'utilisateur, l'heure et l'IP. Les utilisateurs peuvent exporter leurs données et **anonymiser** leur propre compte ([Profil et préférences](Profil-et-preferences#supprimer-son-compte)), ce qui facilite la portabilité et l'effacement demandés par le RGPD.

## Liste de contrôle pour les hébergeurs

Gardez `APP_DEBUG=false` ; servez en HTTPS ; gardez `config/`, `storage/` et `src/` hors de la racine web ; programmez les sauvegardes et conservez des copies hors du serveur ; gardez Kintai et les bundles à jour.

---
Voir aussi : [Multi-Tenancy](Multi-locataire), [Architecture](Architecture-technique), [Déploiement](Deploiement)
