# API Reference

🌐 **English** · [Français](fr/API-Reference) · [日本語](ja/API-Reference)

`/api/v1/*` is a versioned, stateless REST API. Almost every endpoint requires a Bearer token; a few are public (see below).

## Rate limiting

Every `/api/*` route (bundle routes included) is limited to **300 requests per minute per token** by default; the Owner changes the value in *Owner settings → API* (`0` disables the limit). Without a token, the limit applies per IP address, and each IP is also capped at 10 times the limit whatever the token. Responses carry `X-RateLimit-Limit` and `X-RateLimit-Remaining`; above the limit the API answers `429` with a `Retry-After` header (seconds).

## Request validation

Write endpoints (`POST`/`PUT` on users, stores, shift types, shifts, availabilities, user rates and preferences) only accept the documented fields of each resource: unknown or technical fields (`id`, `created_at`, `deleted_at`, `password_hash`, computed shift fields…) are ignored. Values are checked for type, format and range; a `PUT` that changes nothing is refused. Errors answer `422` with one message per field:

```json
{ "error": "The \"email\" field is required.", "errors": { "email": "…", "first_name": "…" } }
```

Shift `duration_minutes`, `cross_midnight`, `starts_at` and `ends_at` are always computed by the server from `shift_date`, `start_time` and `end_time`.

## Authentication

`POST /api/v1/auth/login` — accepts `{email, password}` or `{employee_code, store_code, password}`, plus optional `token_name` and `expires_in` (seconds, positive integer, otherwise `422 INVALID_EXPIRES_IN`). Tokens expire after 90 days when `expires_in` is omitted, and a longer `expires_in` is capped at 90 days. Returns `201 {token, token_id, expires_at, user}` — **the raw token is only returned once**, store it client-side. The login session created internally to authenticate is destroyed immediately afterwards (the API is stateless).

Send the token on every subsequent request:
```
Authorization: Bearer <token>
```

`ApiAuthMiddleware` validates it: missing → `401 MISSING_TOKEN`; not found → `401 INVALID_TOKEN`; past `expires_at` → `401 EXPIRED_TOKEN`; user inactive/deleted → `401 INACTIVE_USER`. On success it sets `auth_user` (full user record) and `api_token` on the request, available to controllers.

Token management:
- `POST /api/v1/auth/logout` — revoke the current token.
- `GET /api/v1/auth/me` — current user (password hash stripped).
- `GET /api/v1/auth/tokens` — list your tokens (token value stripped).
- `DELETE /api/v1/auth/tokens/{id}` — revoke a specific token (404 if it isn't yours).

**Public, no token required:** `GET /api/v1/ping` (health check), `POST /api/v1/auth/login` (rate-limited: 5 attempts / 5 min per IP, same throttling as the web login form — `429` past that).

## Authorization (RBAC)

Beyond token authentication, `ApiPermissionMiddleware` enforces the dynamic RBAC system on `/api/v1/*` routes, including the bundle routes (time-off, swaps, timeclock, shift claims, feedbacks, daily reports). The rule for each route is declared in `config/api-permissions.php` (route name → permission key from `PermissionCatalog`, e.g. `employees.view`, `timeoff.approve`):

- The token holder must own a role granting the required key. If the request targets a store (`store_id` route, query, or body parameter), the key must be granted **for that store** (or through a global-scope assignment).
- **Self rule:** some routes are marked `self` — if the targeted `user_id` (route, query, or JSON-body parameter) is the token holder, no permission is required. For example anyone can clock **themselves** in (`POST /timeclocks/clock-in`) or list their own time-off requests (`GET /timeoff-requests?user_id=<me>`), but acting on another user requires the mapped key.
- **Membership rule:** some Daily Reports routes are marked `membership` — if the token holder is a member of the targeted store (`store_id` query/body parameter — required, see below), no permission is required. This is a coarse entry gate for self-service (any store member can create/view/edit/submit their own daily report); the fine-grained check (draft-only, author-only) is enforced by the controller on top of it.
- Routes absent from the map only require a valid token: the `auth.*` routes, plus `notifications.*` and `messages.*`, which are strictly scoped to the token holder by their controllers.
- The Owner system role implicitly grants every key.
- Failure returns `403 {"error": "Permission insuffisante : <key> requise.", "code": "FORBIDDEN"}`.

Roles and their grants are managed by the Owner under **Admin → Roles** (`/admin/roles`). Permission categories carried by an optional bundle (`timeoff`, `swaps`, `timeclock`, `open_shifts`, `feedbacks`) are hidden from that screen while their bundle is disabled; grants already saved are preserved and reappear when the bundle is re-enabled.

## Pagination

Most list endpoints share `Paginator`: `?page=` (default 1) and `?limit=` (default 20, max 200, min 1). Response shape:
```json
{
  "data": [ ... ],
  "meta": { "total": 0, "page": 1, "limit": 20, "pages": 0 }
}
```
**Not every list endpoint follows this exactly** — `GET /api/v1/activity` has its own pagination (`page`/`per_page`, default 50, max 500) and returns `{data, total, page, per_page}` (no `meta` wrapper). `StoreUserController::index`, `UserShiftRateController::index`, and `IcalTokenController::index` return a plain, unpaginated array.

## Error format

- **422 validation** (`ValidationException`): `{"error": "<message>", "errors": {...}}`
- **404 / 403 / 409** and other `HttpException` subclasses: `{"error": "<message>"}` at the matching status code
- **405** (wrong verb for a matched route): `{"error": "Method Not Allowed"}` + an `Allow: GET, POST, ...` header
- **500** (unexpected exception): `{"error": "Internal Server Error"}`, logged to `storage/logs/error.log` and the DB activity log
- Some endpoints (notably login) use a richer ad-hoc shape instead: `{"error": "...", "code": "...", "errors": [...]}`  — e.g. `MISSING_CREDENTIALS`/`INVALID_CREDENTIALS` on login, and `ApiAuthMiddleware`'s `{error, code}` 401s.

## Endpoints by resource

### Users
| Method | Path | Notes |
| --- | --- | --- |
| GET | `/users` | paginated |
| POST | `/users` | create |
| GET | `/users/{id}` | |
| PUT | `/users/{id}` | |
| DELETE | `/users/{id}` | |

User routes are scoped to the caller's stores: a manager only sees and edits the members of the stores their role covers, and only an Owner can act on an Owner account. `POST`/`PUT /users` take a clear-text `password` (min. 8 characters, hashed server-side) — a raw `password_hash` in the body is ignored, and `password_hash` is never returned. Changing the password or deactivating the account revokes the user's API tokens. Likewise, `POST` ignores any `id` in the body, and creating a shift or availability requires a `store_id` the caller can write to.

### User preferences
| Method | Path |
| --- | --- |
| GET/PUT | `/users/{user_id}/dashboard-prefs` (`?type=admin\|employee`) |
| GET/PUT | `/users/{user_id}/nav-prefs` |

### User shift rates
Full CRUD under `/users/{user_id}/rates` (`/rates/{id}` for show/update/destroy). Unpaginated.

### iCal tokens
Full CRUD under `/users/{user_id}/ical-tokens` (`/ical-tokens/{store_id}` for show/destroy, plus `POST /ical-tokens/{store_id}/regenerate`). Unpaginated.

### Device push tokens
`POST /users/{user_id}/push-tokens` — registers a device's FCM registration token (`{token, platform}`, `platform` one of `android`/`ios`/`web`, optional) so `NotificationService` can also deliver a push notification alongside the existing in-app one. Upserted by token, not by user: the same physical device can migrate from one account to another (e.g. a shared store tablet). `DELETE /users/{user_id}/push-tokens` (body `{token}`) unregisters it on logout/uninstall. No-op server-side until an owner configures Firebase Cloud Messaging (`PUSH_FCM_*` in `.env`, see `config/push.php`) — every other notification path keeps working unchanged either way.

### Notification preferences
`GET /users/{user_id}/notification-preferences` — the push and e-mail settings of each active notification type (grouped by `category`) and the user's quiet hours. The in-app bell is not listed: it always receives everything. Without a stored choice a box shows the type's default.

```json
{ "user_id": 20,
  "preferences": [{ "type": "shift_assigned", "category": "planning", "push": true, "email": true }],
  "quiet_hours": { "enabled": false, "start": "22:00", "end": "07:00" } }
```

`PUT /users/{user_id}/notification-preferences` — both fields optional, saved only when sent; the response is the new state. `preferences` is `{ "<type>": { "push": bool, "email": bool } }` and only the named boxes change; an unknown type or channel, or a non-boolean value, rejects the whole request (422). `quiet_hours` is `{ "enabled": bool, "start": "HH:MM", "end": "HH:MM" }`: start and end are required and must differ when enabled, the range may cross midnight (22:00 → 07:00) and is read in the instance time zone; disabling clears them. During quiet hours push notifications are still sent but flagged quiet (shown without sound or vibration, depending on the browser or device) and e-mails are sent as usual: nothing is held back. Allowed for the user themselves or with `employees.update`.

### Stores
| Method | Path | Notes |
| --- | --- | --- |
| GET | `/stores` | paginated |
| POST | `/stores` | |
| GET/PUT/DELETE | `/stores/{id}` | |

### Store members
Full CRUD under `/stores/{store_id}/members` (`/members/{id}` for show/update/destroy). Unpaginated.

### Shift types
Full CRUD at `/shift-types` (`?store_id=` filter), paginated. A shift type can be enabled on multiple stores: responses include a `store_ids` array; create/update accept either `store_ids` (array) or the legacy single `store_id` (kept for backward compatibility) — see [Shift Scheduling](Shift-Scheduling#shift-types).

### Shifts
Full CRUD at `/shifts` (`?store_id=&user_id=&date=` filters), paginated. `hourly_rate_override`/`net_minutes_override` (both nullable) let a single shift override the automatic rate/net-minutes resolution — see [Shift Scheduling](Shift-Scheduling#manual-shift-adjustment).

### Availabilities
Full CRUD at `/availabilities` (`?store_id=&user_id=` filters), paginated.

### Timeoff requests
Full CRUD at `/timeoff-requests` (`?store_id=&user_id=&status=` filters), paginated.

### Shift swap requests
Full CRUD at `/shift-swap-requests` (`?store_id=&requester_id=&status=` filters), paginated.

### Timeclocks
| Method | Path | Notes |
| --- | --- | --- |
| POST | `/timeclocks/clock-in` | 409 if already clocked in |
| POST | `/timeclocks/clock-out` | computes `duration_minutes`; 404 if no active clock-in |
| GET | `/timeclocks` | paginated, `?store_id=&user_id=&date=` |
| GET/PUT/DELETE | `/timeclocks/{id}` | |

### Shift claims (open-shifts marketplace)
Full CRUD at `/shift-claims` (`?store_id=&user_id=&shift_id=&status=` filters), paginated.

### Notifications
| Method | Path | Notes |
| --- | --- | --- |
| POST | `/notifications/read-all` | mark all read |
| GET | `/notifications` | paginated, `?user_id=` (defaults to current user) |
| GET | `/notifications/{id}` | |
| POST | `/notifications/{id}/read` | mark one read |
| DELETE | `/notifications/{id}` | ⚠️ currently just calls the same "mark read" logic — it does **not** delete the record. Documenting actual behavior, not the implied one. |

### Feedbacks
Full CRUD at `/feedbacks` (`?store_id=&shift_id=` filters), paginated.

### Activity log
`GET /activity` — filters: `level, channel, action, resource_type, user_id, store_id, from, to, query`. Own pagination shape, see [Pagination](#pagination) above.

### Daily Reports bundle
| Method | Path | Notes |
| --- | --- | --- |
| POST | `/daily-reports/{id}/submit` | draft → submitted; author-only unless `daily_reports.submit` |
| POST | `/daily-reports/{id}/validate` | submitted → validated, stamps `validated_by`; requires `daily_reports.approve` |
| GET | `/daily-reports` | paginated, `?store_id=&date=&status=&from=&to=&author_id=` |
| POST | `/daily-reports` | creates as `draft`; membership in `store_id` required unless `daily_reports.create` |
| GET/PUT/DELETE | `/daily-reports/{id}` | author-only for GET/PUT (own draft) unless `daily_reports.view`/`update`; DELETE requires `daily_reports.delete` |

`{id}` above is the **report** id, not the store id — `show`/`update`/`destroy`/`submit`/`validate` don't carry a store in their path, so the client must pass `store_id` explicitly (query or JSON body) for the RBAC/membership check to resolve which store's permissions apply. Omitting it means only a global-scope permission grant can pass.

### Messaging bundle
| Method | Path | Notes |
| --- | --- | --- |
| GET/POST | `/messages/threads` | list current user's threads / create (`store_id`, `subject`, `participant_ids[]`) |
| GET/POST | `/messages/threads/{id}/messages` | list / add (sender = current user) |
| GET/POST | `/messages/threads/{id}/participants` | list / add |
| GET | `/messages/threads/{id}/participants/{user_id}` | |
| GET/DELETE | `/messages/threads/{id}` | show / delete thread |
| DELETE | `/messages/{id}` | delete a single message |

Every `/messages/*` route above requires the token holder to be a participant of the targeted thread (a non-participant gets 404, not 403, so a thread's existence isn't leaked) — enforced by the controller itself, not `ApiPermissionMiddleware`, since this stays self-service regardless of RBAC role (see the exemption note above). `deleteMessage` additionally requires the caller to be that message's sender. `listThreads` always lists the token holder's own threads; there's no way to list another user's threads over the API, even for an Owner.

Both bundle APIs above run inside the same Bearer-token-protected group as the core resources.

## Cron endpoints

Two mechanisms coexist, both outside `/api/v1`:

- `GET /cron/auto-validate` — legacy single-job endpoint, authenticated by a plain `?token=SECRET` query string compared against the `CRON_SECRET` env var (not Bearer auth). Optional `?date=YYYY-MM-DD` and `?all=1`.
- `GET /cron/run/{job}` — generic runner (`CronRunner` + `CronToken`), authenticated by a per-job, expiring token passed as `?token=` or `Authorization: Bearer <token>` (hashed at rest, generated with `php scripts/create-cron-token.php --user-id=1 --job=<name>`). Registered jobs: `auto-validate`, `backup`, `log-purge` (deletes activity log entries older than the configured retention — see Owner Settings; no-op when retention is set to 0/unlimited).

## Not REST resources (miscellaneous)

- `GET /api/v1/pdf/generate` — generates a wiki-style PDF; not a CRUD resource, not inside the Bearer-protected group.
