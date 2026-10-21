# インストール

🌐 [English](../Installation) · [Français](../fr/Installation) · **日本語**

Kintaiは2つの方法でインストールできます：**Webインストーラー**（自社ホスティング向け、クリック操作のみ）または**CLIプロビジョナー**（スクリプト実行可能、例：新規SaaSテナント向け）。どちらも同じステップに収束します：データベースの作成／設定、マイグレーションの実行、管理者アカウントの作成、ロックファイルの書き込み。

## 前提条件

Webインストーラーは**開始前にこれらの要件を確認**し、不足しているもの（PHPのバージョン、拡張、書き込み可能なフォルダ）を分かりやすく表示します：
- PHP 8.3以上
- Composer 2.x
- PHP拡張：`pdo_sqlite` および／または `pdo_mysql`、`mbstring`、`gd`、`intl`
- SQLite（設定不要）またはMySQL/MariaDB

## Webインストーラー（`public/install.php`）

1. アプリのURLにアクセスします — `storage/installed.lock` が既に存在する場合、即座に `/` にリダイレクトされます（インストーラーは2回実行されることを拒否します）。
2. フォームに入力：管理者の姓名、メールアドレス、パスワード（8文字以上）、データベースドライバー（`sqlite` または `mysql`）、MySQLの場合はホスト／ポート／データベース名／ユーザー／パスワード。「シードデータを実行する」チェックボックスもあります。
3. 送信すると：
   - **MySQLのみ**：インストーラーはデータベースを選択せずに接続し、`CREATE DATABASE IF NOT EXISTS ... utf8mb4/utf8mb4_unicode_ci` を実行します。
   - `config/database.local.php` を書き込みます — 選択したドライバーと接続情報を持つ、単純なPHP配列（`var_export` 経由）。このファイルはリポジトリに**コミットされません**（[データベース戦略](Database-Strategy)参照）。
   - **SQLiteのみ**：`storage/app/` を作成し、存在しない場合は空の `database.sqlite` ファイルを作成します（Eloquentはまだ存在しないSQLiteファイルへの接続を拒否するため）。
   - フレームワークを起動し、保留中のすべてのマイグレーションを実行します（`MigrationRunner::run()`）。
   - シードが要求された場合、`database/seeds/{driver}/` 配下のすべての `*.sql` ファイルをソート順に実行します。
   - 管理者ユーザーを作成します（bcrypt、コスト12）、`is_admin = 1`。
   - `storage/installed.lock`（ランダムな64文字の16進トークン）を書き込みます — 今後のリクエストはこれを確認してインストーラーの再実行を拒否します。
4. 成功すると、2秒後に `/` にリダイレクトされます。
5. 例外が発生した場合、インストーラーは `config/database.local.php` と `storage/installed.lock` を削除してロールバックし、安全に再試行できるようにします。

## CLIプロビジョナー（`scripts/provision.php`）

Webインストーラーのスクリプト版 — 自動化されたテナントのプロビジョニング（SaaSオーケストレーション）や、インターフェースなしの自社ホスティングセットアップに使用します。

```bash
php scripts/provision.php \
    --admin-email=admin@example.com \
    --admin-password=secret \
    [--admin-first-name=Admin] \
    [--admin-last-name=Demo] \
    [--db-driver=sqlite|mysql] \
    [--db-host=127.0.0.1] \
    [--db-port=3306] \
    [--db-name=kintai] \
    [--db-user=root] \
    [--db-pass=] \
    [--db-prefix=kt_] \
    [--seed] \
    [--force]
```

すべてのオプションには環境変数によるフォールバックもあります（同名、大文字、例：`ADMIN_EMAIL`、`DB_DRIVER`）。`--admin-email`／`--admin-password` は必須です（未指定の場合スクリプトは終了コード1で終了）。`--force` は既存の `installed.lock` を上書きして再プロビジョニングすることを許可します。

手順：`storage/{app,logs,backups}` を作成 → （MySQLの場合）データベースを作成 → `config/database.local.php` を書き込み → 起動＋マイグレーション → 任意でシード → 管理者を作成（bcryptコスト12）→ `storage/app/version.json`（`version`、`installed_at`、`updated_at`）を書き込み → `storage/installed.lock` を書き込み。

## インストーラーの後

オーナーとしてサインインした状態で[セットアップアシスタント](Setup-Wizard)（組織、最初の店舗、メール、通知、バックアップ、バンドル、ライセンス）に移動します。その後、[定期タスク](Scheduled-Tasks)を設定してください。

## マイグレーションを手動で実行する

```bash
php scripts/db-migrate.php
```

フレームワークを起動し、`MigrationRunner::run()` を呼び出します。`database/migrations/php/*.php` をアルファベット順にスキャンし、`migrations` テーブルに既に記録済みのマイグレーションをスキップして、残りを実行します。各マイグレーションファイルは、`up()`／`down()` メソッドを持つ `kintai\Core\Database\Migration` を継承した無名クラスを `return` し、`hasTable()` チェックで保護されているため、繰り返し実行しても安全です。

> **注：** 古いドキュメント（およびこのスクリプトの過去の使用例）では `--dry-run` フラグが言及されています。現在のコードベースでは、`scripts/db-migrate.php` は**一切のCLI引数を受け付けません** — このフラグは実装されていません。保留中のマイグレーションをプレビューするには、代わりに `database/migrations/php/` と `migrations` テーブルを比較してください。

## ディスクに書き込まれる内容

| パス | 書き込み元 | gitにコミットされるか |
| --- | --- | --- |
| `config/database.local.php` | インストーラー／プロビジョナー | いいえ — インストール時に生成 |
| `storage/app/database.sqlite` | インストーラー（SQLiteドライバーのみ） | いいえ |
| `storage/installed.lock` | インストーラー／プロビジョナー | いいえ |
| `storage/app/version.json` | プロビジョナー／自己アップデート処理 | いいえ |

`config/*.php` の全ファイル一覧と役割については [デプロイ](Deployment#設定ファイル) を参照してください。
