# デプロイ

🌐 [English](../Deployment) · [Français](../fr/Deployment) · **日本語**

## 設定ファイル

| ファイル | 制御内容 | 誰が編集するか |
| --- | --- | --- |
| `config/app.php` | アプリ名、デバッグフラグ、タイムゾーン（デフォルト `Asia/Tokyo`）、ロケール（デフォルト `ja`）、URL、バージョン | `.env` 経由 |
| `config/database.php` | `sqlite`（パス `storage/app/database.sqlite`）と `mysql`（`env()` 経由）のデフォルトEloquent接続 | ベースファイル、バージョン管理対象 — 実際のシークレットは絶対に入れない |
| `config/database.local.php` | インストーラー／プロビジョナーによって生成される**実際の**本番ドライバー／認証情報 | **コミットされない** — `DatabaseServiceProvider` が `database.php` の上にマージ |
| `config/middleware.php` | グローバルミドルウェアスタック＋名前付きミドルウェアエイリアス（`auth`、`admin`、`json`、`rate-limit`） | 開発者 |
| `config/routes.php` | 完全なルートテーブル（Web＋API） | 開発者 |
| `config/official-bundles.php` | Kintaiプロジェクトが保守しているバンドルのスラッグを一覧化（サードパーティとの区別） | 開発者 |
| `config/license.php` | `enabled_features` — `/admin/bundles` でまだ何も設定されていない場合のデプロイごとのフォールバックスイッチ（[フィーチャーフラグ](Activity-Log-and-Settings#フィーチャーフラグとバンドル)参照） | バンドルの追加／削除を行うデプロイ担当の管理者 |
| `config/auth.php` | ログイン状態保持クッキーの有効期限（30日）、パスワードハッシュのアルゴリズム／コスト（bcrypt、コスト12） | 開発者 |
| `config/session.php` | セッションクッキー名／有効期限（デフォルト2時間）、secure／httponly／samesiteフラグ | `.env` 経由 |
| `config/mail.php` | メールドライバー（native/SMTP）、送信元アドレス、SMTPホスト／ポート／認証情報 | `.env` 経由 |

## 環境変数（`.env.example`）

- **アプリケーション**：`APP_ENV`、`APP_DEBUG`、`APP_URL`、`APP_TIMEZONE`（デフォルト `Asia/Tokyo`）、`APP_LOCALE`（デフォルト `ja`）、`APP_VERSION`（アプリの `X.Y.0` リリースライン — `config/app.php` の `version` の唯一の情報源。新しいラインを開くときのみ `composer.json` と一緒に手動でバンプする、[Releasing a Version](Releasing-a-Version) 参照。self-updaterのファイル同期からは意図的に除外されているため自動では上がらない）
- **メール／SMTP**：`MAIL_DRIVER`、`MAIL_FROM_ADDRESS`、`MAIL_FROM_NAME`、`MAIL_HOST`、`MAIL_PORT`（465）、`MAIL_USERNAME`、`MAIL_PASSWORD`、`MAIL_ENCRYPTION`（ssl）
- **データベース（MySQL）**：`DB_CONNECTION`、`DB_HOST`、`DB_PORT`（3306）、`DB_DATABASE`、`DB_USERNAME`、`DB_PASSWORD`
- **Redis**（任意、セッション／キュー用）：`REDIS_HOST`、`REDIS_PORT`（6379）、`REDIS_PASSWORD`
- **プロビジョニングCLIブートストラップ**（任意、`scripts/provision.php` のフォールバック）：`ADMIN_FIRST_NAME`、`ADMIN_LAST_NAME`、`ADMIN_EMAIL`、`ADMIN_PASSWORD`
- **自己アップデート（GitHub Releases）**：`GITHUB_UPDATE_REPO`（デフォルト `AudricSan/Kintai` — 公開リポジトリのためトークン不要）、`GITHUB_UPDATE_TOKEN`（リポジトリが非公開になった場合、またはGitHub APIのレート制限を引き上げたい場合のみ必要）

コードの他の箇所で `env()` 経由で実際に読み取られているものの、`.env.example` には**記載されていない**変数もあります — デフォルト以外の値が必要な場合は手動で設定してください：`DB_PREFIX`、`DB_CHARSET`、`DB_COLLATION`、`DB_DRIVER`、`SESSION_NAME`、`SESSION_LIFETIME`、`SESSION_SECURE`、`SESSION_HTTPONLY`、`SESSION_SAMESITE`、`APP_NAME`。

## デプロイトポロジー（SaaS）

KintaiのマネージドSaaSは**オーケストレーテッド・シングルテナント**モデルに従います — 全体像は [マルチテナンシー](Multi-Tenancy) を参照：オーナーごとに1インスタンス＋1データベース、コードレベルでのテナント間データ共有はありません。
