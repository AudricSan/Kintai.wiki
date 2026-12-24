# Référence API

🌐 [English](API-Reference) · **Français** · [日本語](APIリファレンス)

`/api/v1/*` est une API REST versionnée et sans état. Presque tous les endpoints requièrent un token Bearer ; quelques-uns sont publics (voir plus bas).

## Limitation de débit

Toutes les routes `/api/*` (routes des bundles comprises) sont limitées par défaut à **300 requêtes par minute et par jeton** ; l'Owner change la valeur dans **Paramètres › Paramètres** (*Requêtes API par minute*, `0` désactive la limite). Sans jeton, la limite s'applique par adresse IP, et chaque IP est en plus plafonnée à 10 fois la limite, tous jetons confondus. Les réponses portent `X-RateLimit-Limit` et `X-RateLimit-Remaining` ; au-delà, l'API répond `429` avec un en-tête `Retry-After` (secondes).

## Validation des requêtes

Les routes d'écriture (`POST`/`PUT` sur les comptes, magasins, types de shift, shifts, disponibilités, taux horaires et préférences) n'acceptent que les champs documentés de chaque ressource : les champs inconnus ou techniques (`id`, `created_at`, `deleted_at`, `password_hash`, champs calculés des shifts…) sont ignorés. Chaque valeur est contrôlée (type, format, bornes) ; un `PUT` qui ne change rien est refusé. Les erreurs répondent `422` avec un message par champ :

```json
{ "error": "Le champ « email » est obligatoire.", "errors": { "email": "…", "first_name": "…" } }
```

`duration_minutes`, `cross_midnight`, `starts_at` et `ends_at` d'un shift sont toujours calculés par le serveur à partir de `shift_date`, `start_time` et `end_time`.

## Authentification

`POST /api/v1/auth/login` — accepte `{email, password}` ou `{employee_code, store_code, password}`, plus optionnellement `token_name` et `expires_in` (secondes, entier strictement positif, sinon `422 INVALID_EXPIRES_IN`). Sans `expires_in`, le jeton expire après 90 jours ; une valeur plus longue est ramenée à 90 jours. Retourne `201 {token, token_id, expires_at, user}` — **le token brut n'est retourné qu'une seule fois**, à stocker côté client. La session de login créée en interne pour authentifier est immédiatement détruite ensuite (l'API est sans état).

Envoyez le token à chaque requête suivante :
```
Authorization: Bearer <token>
```

`ApiAuthMiddleware` le valide : absent → `401 MISSING_TOKEN` ; introuvable → `401 INVALID_TOKEN` ; `expires_at` dépassé → `401 EXPIRED_TOKEN` ; utilisateur inactif/supprimé → `401 INACTIVE_USER`. En cas de succès, il définit `auth_user` (enregistrement utilisateur complet) et `api_token` sur la requête, disponibles pour les contrôleurs.

Gestion des tokens :
- `POST /api/v1/auth/logout` — révoque le token actuel.
- `GET /api/v1/auth/me` — utilisateur actuel (hash du mot de passe retiré).
- `GET /api/v1/auth/tokens` — liste vos tokens (valeur du token retirée).
- `DELETE /api/v1/auth/tokens/{id}` — révoque un token spécifique (404 si ce n'est pas le vôtre).

**Public, aucun token requis :** `GET /api/v1/ping` (health check), `POST /api/v1/auth/login` (les échecs sont limités comme sur le formulaire de connexion web : 20 par IP ou 10 par compte sur 15 minutes, puis `429`).

## Autorisation (RBAC)

Au-delà de l'authentification par token, `ApiPermissionMiddleware` applique le système RBAC dynamique aux routes `/api/v1/*`, y compris celles des bundles (congés, échanges, pointage, bourse aux shifts). La règle est déclarée sur chaque route, dans l'argument `permission:` de sa définition (une clé comme `employees.view` ou `timeoff.approve` ; `'public'` signifie « tout jeton valide »), dans `config/routes.php` pour le Core et dans le `routes.php` du bundle pour les bundles :

- Le porteur du token doit détenir un rôle accordant la clé requise. Si la requête cible un magasin (paramètre `store_id` de route, de query ou du corps), la clé doit être accordée **pour ce magasin** (ou via une affectation de portée globale).
- **Règle « self » :** certaines routes sont marquées `self` — si le `user_id` ciblé (paramètre de route, de query ou du corps JSON) est celui du porteur du token, aucune permission n'est exigée. Par exemple, chacun peut pointer **pour lui-même** (`POST /timeclocks/clock-in`) ou lister ses propres demandes de congé (`GET /timeoff-requests?user_id=<moi>`), mais agir sur un autre utilisateur exige la clé mappée.
- Les routes absentes de la map n'exigent qu'un token valide : les routes `auth.*`, plus `notifications.*` et `messages.*`, strictement limitées au porteur du token par leur contrôleur.
- Le rôle système Owner accorde implicitement toutes les clés.
- En cas de refus : `403 {"error": "Permission insuffisante : <clé> requise.", "code": "FORBIDDEN"}`.

Les rôles et leurs permissions sont gérés par le Owner dans **Paramètres › Rôles** (voir [Rôles et permissions](Roles-et-permissions)). Les catégories de permissions portées par un bundle optionnel (`timeoff`, `swaps`, `timeclock`, `open_shifts`, `notebook`…) sont masquées de cet écran tant que leur bundle est désactivé ; les permissions déjà enregistrées sont préservées et réapparaissent à la réactivation du bundle.

## Pagination

La plupart des endpoints de liste partagent `Paginator` : `?page=` (défaut 1) et `?limit=` (défaut 20, max 200, min 1). Forme de réponse :
```json
{
  "data": [ ... ],
  "meta": { "total": 0, "page": 1, "limit": 20, "pages": 0 }
}
```
**Tous les endpoints de liste ne suivent pas exactement ça** — `GET /api/v1/activity` a sa propre pagination (`page`/`per_page`, défaut 50, max 500) et retourne `{data, total, page, per_page}` (pas de wrapper `meta`). `StoreUserController::index`, `UserShiftRateController::index`, et `IcalTokenController::index` retournent un tableau brut, non paginé.

## Format d'erreur

- **422 validation** (`ValidationException`) : `{"error": "<message>", "errors": {...}}`
- **404 / 403 / 409** et autres sous-classes de `HttpException` : `{"error": "<message>"}` au code de statut correspondant
- **405** (mauvais verbe pour une route trouvée) : `{"error": "Method Not Allowed"}` + un en-tête `Allow: GET, POST, ...`
- **500** (exception inattendue) : `{"error": "Internal Server Error"}`, journalisé dans `storage/logs/error.log` et le journal d'activité en base
- Certains endpoints (notamment le login) utilisent une forme ad-hoc plus riche à la place : `{"error": "...", "code": "...", "errors": [...]}` — ex. `MISSING_CREDENTIALS`/`INVALID_CREDENTIALS` au login, et les 401 `{error, code}` d'`ApiAuthMiddleware`.

## Endpoints par ressource

### Utilisateurs
| Méthode | Chemin | Notes |
| --- | --- | --- |
| GET | `/users` | paginé |
| POST | `/users` | création |
| GET | `/users/{id}` | |
| PUT | `/users/{id}` | |
| DELETE | `/users/{id}` | |

### Préférences utilisateur
| Méthode | Chemin |
| --- | --- |
| GET/PUT | `/users/{user_id}/dashboard-prefs` (`?type=admin\|employee`) |
| GET/PUT | `/users/{user_id}/nav-prefs` |

### Taux horaires utilisateur
CRUD complet sous `/users/{user_id}/rates` (`/rates/{id}` pour show/update/destroy). Non paginé.

### Tokens iCal
CRUD complet sous `/users/{user_id}/ical-tokens` (`/ical-tokens/{store_id}` pour show/destroy, plus `POST /ical-tokens/{store_id}/regenerate`). Non paginé.

### Jetons push d'appareil
`POST /users/{user_id}/push-tokens` — enregistre le jeton FCM d'un appareil (`{token, platform}`, `platform` parmi `android`/`ios`/`web`, optionnel) pour que `NotificationService` livre aussi une notification push en plus de celle in-app. Upsert par jeton, pas par utilisateur : un même appareil physique peut migrer d'un compte à l'autre (ex. tablette de magasin partagée). `DELETE /users/{user_id}/push-tokens` (body `{token}`) le désenregistre à la déconnexion/désinstallation. No-op côté serveur tant qu'un owner n'a pas configuré Firebase Cloud Messaging (`PUSH_FCM_*` dans `.env`, voir `config/push.php`) — les autres canaux de notification continuent de fonctionner normalement.

### Magasins
| Méthode | Chemin | Notes |
| --- | --- | --- |
| GET | `/stores` | paginé |
| POST | `/stores` | |
| GET/PUT/DELETE | `/stores/{id}` | |

### Membres de magasin
CRUD complet sous `/stores/{store_id}/members` (`/members/{id}` pour show/update/destroy). Non paginé.

### Types de shifts
CRUD complet sur `/shift-types` (filtre `?store_id=`), paginé. Un type de shift peut être activé sur plusieurs magasins : les réponses incluent un tableau `store_ids` ; la création/mise à jour acceptent soit `store_ids` (tableau), soit l'ancien `store_id` unique (conservé pour compatibilité ascendante) — voir [Planning des shifts](Planning-des-shifts#types-de-shifts).

### Shifts
CRUD complet sur `/shifts` (filtres `?store_id=&user_id=&date=`), paginé. `hourly_rate_override`/`net_minutes_override` (tous deux nullable) permettent à un shift précis de surcharger la résolution automatique du taux/des minutes nettes — voir [Planning des shifts](Planning-des-shifts#ajustement-manuel).

Créer ou modifier un shift suit les mêmes règles que le planning (versions après la 0.3.16). Si quelque chose s'y oppose, rien n'est enregistré et la réponse est `409` :

| Cas | `code` | Peut être confirmé |
|---|---|---|
| Congé approuvé ce jour-là | aucun | non |
| L'employé n'est pas membre du magasin | `not_store_member` | oui |
| L'employé n'est pas disponible ce jour-là | `availability_conflict` | oui |

Pour confirmer, renvoyez la même requête avec `"force_availability": true` dans le corps. À la modification, l'appartenance n'est contrôlée que si l'employé ou le magasin change, et la disponibilité que si l'employé ou la date change. L'employé est prévenu quand un shift lui est attribué, est déplacé ou est supprimé.

### Disponibilités
CRUD complet sur `/availabilities` (filtres `?store_id=&user_id=`), paginé.

### Demandes de congé
CRUD complet sur `/timeoff-requests` (filtres `?store_id=&user_id=&status=`), paginé.

### Demandes d'échange de shift
CRUD complet sur `/shift-swap-requests` (filtres `?store_id=&requester_id=&status=`), paginé.

### Pointages
| Méthode | Chemin | Notes |
| --- | --- | --- |
| POST | `/timeclocks/clock-in` | 409 si déjà pointé |
| POST | `/timeclocks/clock-out` | calcule `duration_minutes` ; 404 si pas de pointage actif |
| GET | `/timeclocks` | paginé, `?store_id=&user_id=&date=` |
| GET/PUT/DELETE | `/timeclocks/{id}` | |

### Prises en charge de shifts (bourse aux shifts ouverts)
CRUD complet sur `/shift-claims` (filtres `?store_id=&user_id=&shift_id=&status=`), paginé.

### Notifications
| Méthode | Chemin | Notes |
| --- | --- | --- |
| POST | `/notifications/read-all` | tout marquer lu |
| GET | `/notifications` | paginé, `?user_id=` (défaut l'utilisateur courant) |
| GET | `/notifications/{id}` | |
| POST | `/notifications/{id}/read` | marquer un lu |
| DELETE | `/notifications/{id}` | ⚠️ appelle actuellement la même logique « marquer lu » — ne supprime **pas** l'enregistrement. On documente le comportement réel, pas celui suggéré par le nom. |


### Entrées du carnet
CRUD complet sur `/notebook-entries` (bundle Carnet de notes), les notes d'équipe affichées sur les tableaux de bord.

### Journal d'activité
`GET /activity` — filtres : `level, channel, action, resource_type, user_id, store_id, from, to, query`. Forme de pagination propre, voir [Pagination](#pagination) ci-dessus.

### Bundle Rapports journaliers
| Méthode | Chemin | Notes |
| --- | --- | --- |
| POST | `/daily-reports/{id}/submit` | brouillon → soumis |
| POST | `/daily-reports/{id}/validate` | soumis → validé, tamponne `validated_by` |
| GET | `/daily-reports` | paginé, `?store_id=&date=&status=&from=&to=&author_id=` |
| POST | `/daily-reports` | créé comme `draft` |
| GET/PUT/DELETE | `/daily-reports/{id}` | |

### Bundle Messagerie
| Méthode | Chemin | Notes |
| --- | --- | --- |
| GET/POST | `/messages/threads` | liste (`?user_id=`) / création (`participant_ids[]`) |
| GET/POST | `/messages/threads/{id}/messages` | liste / ajout (expéditeur = utilisateur courant) |
| GET/POST | `/messages/threads/{id}/participants` | liste / ajout |
| GET | `/messages/threads/{id}/participants/{user_id}` | |
| GET/DELETE | `/messages/threads/{id}` | affichage / suppression du fil |
| DELETE | `/messages/{id}` | suppression d'un seul message |

Les deux API de bundle ci-dessus tournent dans le même groupe protégé par token Bearer que les ressources du cœur.

## Endpoints cron

Les tâches planifiées sont accessibles en dehors de `/api/v1` :

- `GET /cron/run/{job}` — le lanceur générique (`CronRunner`), authentifié par un **jeton par tâche, expirant** (haché au repos), de préférence en `Authorization: Bearer <jeton>` (un `?token=` dans l'URL finit dans les journaux d'accès du serveur mais reste accepté pour les planificateurs qui ne savent appeler qu'une URL). Créez un jeton avec `php scripts/create-cron-token.php --user-id=1 --job=<nom>` ou depuis les pages d'administration.
- Tâches du Core : `backup`, `calendar-sync`, `license-check`, `log-purge`, `notification-purge`, `system-notifications` ; les bundles actifs ajoutent les leurs (`auto-validate`, `photo-retention`, `resignation-deactivate`, `planning-check-escalate`…). `php scripts/cron.php` les liste sur votre instance. Voir [Tâches planifiées](Taches-planifiees).
