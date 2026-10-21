# APIリファレンス

🌐 [English](../API-Reference) · [Français](../fr/API-Reference) · **日本語**

`/api/v1/*` は、バージョン管理されたステートレスなREST APIです。ほぼすべてのエンドポイントでBearerトークンが必要です。一部は公開されています（下記参照）。

## レート制限

すべての `/api/*` ルート（バンドルのルートを含む）は、既定で **トークンごとに1分あたり300リクエスト** に制限されます。Owner は *Owner 設定 → API* で値を変更できます（`0` で無効）。トークンがない場合は IP アドレスごとに制限され、さらに各 IP はトークンに関係なく上限の10倍までに制限されます。レスポンスには `X-RateLimit-Limit` と `X-RateLimit-Remaining` が含まれ、上限を超えると `Retry-After` ヘッダー（秒）付きの `429` を返します。

## リクエストの検証

書き込み系エンドポイント（ユーザー、店舗、シフト種別、シフト、勤務可能時間、個人時給、表示設定への `POST`/`PUT`）は、各リソースで定義された項目のみを受け付けます。未知の項目や技術的な項目（`id`、`created_at`、`deleted_at`、`password_hash`、シフトの計算項目など）は無視されます。各値は型・形式・範囲が検証され、何も変更しない `PUT` は拒否されます。エラーは項目ごとのメッセージ付きで `422` を返します：

```json
{ "error": "「email」は必須です。", "errors": { "email": "…", "first_name": "…" } }
```

シフトの `duration_minutes`、`cross_midnight`、`starts_at`、`ends_at` は、常に `shift_date`・`start_time`・`end_time` からサーバー側で計算されます。

## 認証

`POST /api/v1/auth/login` — `{email, password}` または `{employee_code, store_code, password}` を受け付け、任意で `token_name` と `expires_in`（秒、正の整数。それ以外は `422 INVALID_EXPIRES_IN`）を指定できます。`expires_in` を省略したトークンは90日後に失効し、90日を超える値は90日に切り詰められます。`201 {token, token_id, expires_at, user}` を返します — **生のトークンは一度だけ返されます**。クライアント側で保存してください。認証のために内部的に作成されたログインセッションは、その後すぐに破棄されます（APIはステートレスです）。

以降のすべてのリクエストでトークンを送信してください：
```
Authorization: Bearer <token>
```

`ApiAuthMiddleware` がこれを検証します：欠落 → `401 MISSING_TOKEN`；見つからない → `401 INVALID_TOKEN`；`expires_at` を過ぎている → `401 EXPIRED_TOKEN`；ユーザーが無効／削除済み → `401 INACTIVE_USER`。成功すると、`auth_user`（完全なユーザーレコード）と `api_token` がリクエストに設定され、コントローラーで利用可能になります。

トークン管理：
- `POST /api/v1/auth/logout` — 現在のトークンを失効。
- `GET /api/v1/auth/me` — 現在のユーザー（パスワードハッシュは除去）。
- `GET /api/v1/auth/tokens` — 自分のトークン一覧（トークン値は除去）。
- `DELETE /api/v1/auth/tokens/{id}` — 特定のトークンを失効（自分のものでない場合は404）。

**公開、トークン不要：** `GET /api/v1/ping`（ヘルスチェック）、`POST /api/v1/auth/login`（レート制限あり：IPごとに5分間で5回まで、Webのログインフォームと同じスロットリング — 超過すると `429`）。

## 認可（RBAC）

トークン認証に加えて、`ApiPermissionMiddleware` が `/api/v1/*` ルート（休暇・シフト交換・打刻・シフト募集・フィードバックといったバンドルのルートを含む）に動的RBACシステムを適用します。各ルートのルールは `config/api-permissions.php` に宣言されています（ルート名 → `PermissionCatalog` の権限キー。例：`employees.view`、`timeoff.approve`）：

- トークンの所有者は、要求されたキーを付与するロールを持っている必要があります。リクエストが店舗を対象とする場合（ルート・クエリ・ボディの `store_id` パラメータ）、そのキーは**その店舗に対して**付与されている必要があります（またはグローバルスコープの割り当てを通じて）。
- **「self」ルール：** 一部のルートは `self` とマークされています — 対象の `user_id`（ルート、クエリ、またはJSONボディのパラメータ）がトークン所有者自身であれば、権限は不要です。たとえば、誰でも**自分自身の**打刻（`POST /timeclocks/clock-in`）や自分の休暇申請の一覧取得（`GET /timeoff-requests?user_id=<自分>`）ができますが、他のユーザーに対する操作にはマップされたキーが必要です。
- マップにないルートは有効なトークンのみを要求します：`auth.*` ルート、および各コントローラでトークン所有者に厳密に限定されている `notifications.*` と `messages.*`。
- Owner システムロールは、暗黙的にすべてのキーを付与します。
- 拒否時のレスポンス：`403 {"error": "Permission insuffisante : <key> requise.", "code": "FORBIDDEN"}`。

ロールとその権限は、Owner が **管理 → ロール**（`/admin/roles`）で管理します。オプションのバンドルが提供する権限カテゴリ（`timeoff`、`swaps`、`timeclock`、`open_shifts`、`feedbacks`）は、バンドルが無効の間はこの画面から非表示になります。すでに保存された権限は保持され、バンドルの再有効化時に再表示されます。

## ページネーション

ほとんどの一覧エンドポイントは `Paginator` を共有します：`?page=`（デフォルト1）と `?limit=`（デフォルト20、最大200、最小1）。レスポンス形式：
```json
{
  "data": [ ... ],
  "meta": { "total": 0, "page": 1, "limit": 20, "pages": 0 }
}
```
**すべての一覧エンドポイントがこれに正確に従うわけではありません** — `GET /api/v1/activity` は独自のページネーション（`page`／`per_page`、デフォルト50、最大500）を持ち、`{data, total, page, per_page}`（`meta` ラッパーなし）を返します。`StoreUserController::index`、`UserShiftRateController::index`、`IcalTokenController::index` は、ページネーションされていない単純な配列を返します。

## エラー形式

- **422 バリデーション**（`ValidationException`）：`{"error": "<message>", "errors": {...}}`
- **404／403／409** その他の `HttpException` サブクラス：対応するステータスコードで `{"error": "<message>"}`
- **405**（一致したルートに対して誤ったHTTPメソッド）：`{"error": "Method Not Allowed"}` ＋ `Allow: GET, POST, ...` ヘッダー
- **500**（予期しない例外）：`{"error": "Internal Server Error"}`、`storage/logs/error.log` とDBの活動ログに記録
- 一部のエンドポイント（特にログイン）は、代わりによりリッチなアドホック形式を使用します：`{"error": "...", "code": "...", "errors": [...]}` — 例：ログイン時の `MISSING_CREDENTIALS`／`INVALID_CREDENTIALS`、`ApiAuthMiddleware` の `{error, code}` 形式の401。

## リソース別エンドポイント

### ユーザー
| メソッド | パス | 備考 |
| --- | --- | --- |
| GET | `/users` | ページネーションあり |
| POST | `/users` | 作成 |
| GET | `/users/{id}` | |
| PUT | `/users/{id}` | |
| DELETE | `/users/{id}` | |

### ユーザー設定
| メソッド | パス |
| --- | --- |
| GET/PUT | `/users/{user_id}/dashboard-prefs`（`?type=admin\|employee`） |
| GET/PUT | `/users/{user_id}/nav-prefs` |

### ユーザーシフト時給
`/users/{user_id}/rates` 配下で完全なCRUD（show/update/destroyは `/rates/{id}`）。ページネーションなし。

### iCalトークン
`/users/{user_id}/ical-tokens` 配下で完全なCRUD（show/destroyは `/ical-tokens/{store_id}`、加えて `POST /ical-tokens/{store_id}/regenerate`）。ページネーションなし。

### デバイスプッシュトークン
`POST /users/{user_id}/push-tokens` — デバイスのFCM登録トークン（`{token, platform}`、`platform` は `android`/`ios`/`web` のいずれか、省略可）を登録し、`NotificationService` が既存のアプリ内通知に加えてプッシュ通知も配信できるようにする。ユーザー単位ではなくトークン単位でupsertされるため、同じ物理デバイスが別アカウントに移っても対応できる（例：店舗共有タブレット）。`DELETE /users/{user_id}/push-tokens`（body `{token}`）はログアウト/アンインストール時に登録解除する。オーナーがFirebase Cloud Messagingを設定する（`.env` の `PUSH_FCM_*`、`config/push.php` 参照）までサーバー側ではno-op — 他の通知経路は変わらず動作する。

### 店舗
| メソッド | パス | 備考 |
| --- | --- | --- |
| GET | `/stores` | ページネーションあり |
| POST | `/stores` | |
| GET/PUT/DELETE | `/stores/{id}` | |

### 店舗メンバー
`/stores/{store_id}/members` 配下で完全なCRUD（show/update/destroyは `/members/{id}`）。ページネーションなし。

### シフトタイプ
`/shift-types`（`?store_id=` フィルタ）で完全なCRUD、ページネーションあり。シフトタイプは複数の店舗で有効化できます：レスポンスには `store_ids` 配列が含まれます。作成／更新では `store_ids`（配列）または従来の単一の `store_id`（後方互換性のため維持）のいずれかを受け付けます — [シフト計画](Shift-Scheduling#シフトタイプ) 参照。

### シフト
`/shifts`（`?store_id=&user_id=&date=` フィルタ）で完全なCRUD、ページネーションあり。`hourly_rate_override`／`net_minutes_override`（いずれもnullable）により、特定のシフトで自動的な時給／正味分数の解決を上書きできます — [シフト計画](Shift-Scheduling#シフトの手動調整) 参照。

### 勤務可能時間
`/availabilities`（`?store_id=&user_id=` フィルタ）で完全なCRUD、ページネーションあり。

### 休暇申請
`/timeoff-requests`（`?store_id=&user_id=&status=` フィルタ）で完全なCRUD、ページネーションあり。

### シフト交換申請
`/shift-swap-requests`（`?store_id=&requester_id=&status=` フィルタ）で完全なCRUD、ページネーションあり。

### 打刻
| メソッド | パス | 備考 |
| --- | --- | --- |
| POST | `/timeclocks/clock-in` | 既に打刻済みの場合409 |
| POST | `/timeclocks/clock-out` | `duration_minutes` を計算；有効な打刻がない場合404 |
| GET | `/timeclocks` | ページネーションあり、`?store_id=&user_id=&date=` |
| GET/PUT/DELETE | `/timeclocks/{id}` | |

### シフト獲得申請（オープンシフトマーケットプレイス）
`/shift-claims`（`?store_id=&user_id=&shift_id=&status=` フィルタ）で完全なCRUD、ページネーションあり。

### 通知
| メソッド | パス | 備考 |
| --- | --- | --- |
| POST | `/notifications/read-all` | すべて既読にする |
| GET | `/notifications` | ページネーションあり、`?user_id=`（デフォルトは現在のユーザー） |
| GET | `/notifications/{id}` | |
| POST | `/notifications/{id}/read` | 1件既読にする |
| DELETE | `/notifications/{id}` | ⚠️ 現在は「既読にする」ロジックを呼び出すだけで、レコードは**削除されません**。想定される動作ではなく、実際の動作を記載しています。 |

### フィードバック
`/feedbacks`（`?store_id=&shift_id=` フィルタ）で完全なCRUD、ページネーションあり。

### 活動ログ
`GET /activity` — フィルタ：`level, channel, action, resource_type, user_id, store_id, from, to, query`。独自のページネーション形式、上記の [ページネーション](#ページネーション) 参照。

### 日報バンドル
| メソッド | パス | 備考 |
| --- | --- | --- |
| POST | `/daily-reports/{id}/submit` | 下書き→提出 |
| POST | `/daily-reports/{id}/validate` | 提出→承認、`validated_by` を記録 |
| GET | `/daily-reports` | ページネーションあり、`?store_id=&date=&status=&from=&to=&author_id=` |
| POST | `/daily-reports` | `draft` として作成 |
| GET/PUT/DELETE | `/daily-reports/{id}` | |

### Messagingバンドル
| メソッド | パス | 備考 |
| --- | --- | --- |
| GET/POST | `/messages/threads` | 一覧（`?user_id=`）／作成（`participant_ids[]`） |
| GET/POST | `/messages/threads/{id}/messages` | 一覧／追加（送信者＝現在のユーザー） |
| GET/POST | `/messages/threads/{id}/participants` | 一覧／追加 |
| GET | `/messages/threads/{id}/participants/{user_id}` | |
| GET/DELETE | `/messages/threads/{id}` | 表示／スレッド削除 |
| DELETE | `/messages/{id}` | 単一メッセージの削除 |

上記の両バンドルAPIは、コアリソースと同じBearerトークン保護グループ内で動作します。

## Cronエンドポイント

現在実際にHTTP経由で到達可能なスケジュールジョブは**1つだけ**です：

- `GET /cron/auto-validate` — `/api/v1` の外にあり、`CRON_SECRET` 環境変数と比較される単純な `?token=SECRET` クエリ文字列で認証されます（Bearer認証ではありません）。任意で `?date=YYYY-MM-DD` と `?all=1`。

より現代的な、トークンスコープ付きのcronの仕組み（`CronRunner` ＋ `CronToken`、ジョブごとの有効期限付きトークンによる `Authorization: Bearer` をサポート）がコード上に存在し、`backup` ジョブを完全に実装していますが、**登録されているルートには一切接続されていません**。`/cron/backup` や `/api/v1/cron/...` というURLが存在すると期待しないでください — 古い内部ドキュメントが示唆する内容にもかかわらず、実際には存在しません。代わりに、認証済みの管理者UI（`/admin/backup`）経由でバックアップをトリガーしてください — [バックアップとアップデート](Backups-and-Updates#スケジュールされたジョブ) 参照。

## RESTリソースではないもの（その他）

- `GET /api/v1/pdf/generate` — wiki形式のPDFを生成します。CRUDリソースではなく、Bearer保護グループにも含まれません。
