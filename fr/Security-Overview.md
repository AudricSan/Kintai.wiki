# Vue d'ensemble sécurité

🌐 [English](../Security-Overview) · **Français** · [日本語](../ja/Security-Overview)

> Source de vérité : [`docs/security-overview.md`](https://github.com/AudricSan/Kintai/blob/main/docs/i18n/security-overview.fr.md) dans le dépôt (aussi traduit en [EN](https://github.com/AudricSan/Kintai/blob/main/docs/security-overview.md)/[JA](https://github.com/AudricSan/Kintai/blob/main/docs/i18n/security-overview.ja.md)).

## Sécurité par l'architecture
- **Isolation des tenants :** le modèle « une instance par propriétaire » empêche par conception les fuites de données inter-tenants — voir [Multi-Tenancy](Multi-Tenancy).
- **Dépendances minimales :** réduire les paquets externes minimise la surface d'attaque.
- **Séparation physique :** les bases de données sont séparées logiquement ou physiquement, réduisant l'impact d'une compromission d'une seule base.

## Protections principales
- **Authentification :** authentification par session pour le web (`SessionMiddleware`), tokens Bearer pour l'API (`ApiAuthMiddleware`) — voir [Référence API](API-Reference#authentification).
- **Autorisation :** contrôle d'accès basé sur les rôles (RBAC) entièrement dynamique : les rôles et leurs permissions vivent en base de données et sont gérés par le Owner sur `/admin/roles` ; `PermissionMiddleware` (web) et `ApiPermissionMiddleware` (API v1) appliquent une clé de permission par route avec une portée par magasin — voir [Référence API](API-Reference#autorisation-rbac).
- **Chiffrement :** hachage sécurisé des mots de passe (bcrypt, coût 12) et configuration sensible chiffrée.
- **CSRF & XSS :** `CsrfMiddleware` intégré et échappement strict au niveau des vues.
- **Journaux d'audit :** chaque action sensible (changement de shift, modification de paramètres, création d'utilisateur) est journalisée avec l'ID utilisateur, l'horodatage et l'adresse IP — voir [Journal d'activité](Activity-Log-and-Settings#journal-dactivité).

## Réseau & Infrastructure
- **SSL/TLS :** HTTPS obligatoire pour toutes les instances SaaS.
- **En-têtes de sécurité :** HSTS, Content Security Policy et X-Frame-Options — activés par défaut via `SecurityHeadersMiddleware`.
- **Rate limiting :** `RateLimiterMiddleware` protège le login et les endpoints API sensibles contre les attaques par force brute.

## Gestion des secrets
- **Secrets d'instance :** gérés par l'orchestrateur SaaS lors du provisioning.
- **Isolation d'environnement :** les secrets ne sont jamais commités dans le contrôle de version et sont stockés dans des fichiers `.env` isolés ou des coffres-forts sécurisés (ex. Vault).

## Conformité
- **Préparation RGPD :** la portabilité des données, le droit à l'oubli et l'isolation physique simplifient la conformité RGPD pour le SaaS.
- **Droit du travail local :** l'architecture permet un suivi strict des heures et des pauses conformément aux réglementations locales.

## Écarts connus (suivis, pas juste aspirationnels)
- Les routes `/api/v1/*` des bundles Messaging et DailyReport manquaient auparavant d'`ApiAuthMiddleware` — **corrigé** ; voir le [Changelog](https://github.com/AudricSan/Kintai/blob/main/CHANGELOG.md) pour les détails et le test de régression dans `tests/Unit/Bundles/BundleApiRoutesAuthTest.php`.
- Le job cron `backup` (`CronRunner` + `BackupJob`) est entièrement implémenté mais n'est branché à aucune route HTTP aujourd'hui — voir [Sauvegardes et mises à jour](Backups-and-Updates#jobs-planifiés).

---
Voir aussi : [Multi-Tenancy](Multi-Tenancy), [Architecture](Architecture)
