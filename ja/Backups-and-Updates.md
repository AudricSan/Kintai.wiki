# バックアップとアップデート

🌐 [English](../Backups-and-Updates) · [Français](../fr/Backups-and-Updates) · **日本語**

バックアップとアップデートの管理画面は、**バックアップ**（`/admin/backup`、作成／復元／削除）と**アップデート**（`/admin/update`、自己アップデートUI）の2つの別々のタブに分割されました。

## バックアップ

`BackupService`：
- **作成** — `storage/app/database.sqlite`（SQLite）、または手書きのMySQLダンプ（`SHOW TABLES`／`SHOW CREATE TABLE`／`INSERT INTO ... VALUES`、`mysqldump` は使用しません）のいずれかに加え、`storage/uploads` とメタデータファイルをzip化し、`storage/backups/backup_<timestamp>.zip` に保存します。
- **保持期間** — `enforceRetention()` は、設定された `backup_max_keep`（[アプリ設定](Activity-Log-and-Settings#アプリ設定) 参照）を超える古いバックアップを削除します。
- **復元** — まず自動的に安全のためのバックアップを作成し、その後対象のzip（DB＋アップロード）を展開して復元します。
- **コードスナップショット** — 別途、`createCodeSnapshot()` がアプリツリー全体（`storage/`、`vendor/`、`.git/` を除く）をzip化し、アップデート前の安全策とします。

## 自己アップデート

`GithubUpdateService` がGitHub Releasesからのアップデートを統括します（公開側については [リリースの作成手順](Releasing-a-Version) 参照）：

1. `checkLatestRelease()` が最新のGitHub Releaseタグとインストール済みバージョン（`config/app.php`）を比較します。
2. `applyUpdate()`：安全のためのバックアップ＋コードスナップショットを作成 → リリースのzipballをダウンロード → 展開 → ファイルを同期（新規／変更されたファイルをコピーし、リリースから削除されたファイルを削除。ただし `storage/`、`vendor/`、`.git/`、`config/database.local.php`、`.env` には**一切触れません**）→ 保留中のマイグレーションを実行 → `composer.lock` が変更されていれば `composer install` を条件付きで実行（ベストエフォート；失敗しても致命的とはみなされず、WindowsとApacheにおける `proc_open` の既知の不安定性を回避します）。
3. 進捗は管理者UIにストリーミングされます。マニフェストファイルがインストール済み内容を追跡し、リリースからファイルが消えた場合に次回のアップデートで何をクリーンアップすべきかを把握します。

## スケジュールされたジョブ

- **`auto-validate`** — 現在実際にHTTPルートに接続されている唯一のcronジョブです：`GET /cron/auto-validate`、`CRON_SECRET` 環境変数と比較される単純な `?token=SECRET` クエリパラメータで認証されます（Bearer／APIトークン認証ではありません）。`DailyReportAutoValidateService` を実行します — [日報](Daily-Reports-and-HR-Documents#日報バンドル) 参照。
- **`backup`** — より現代的な `CronRunner`／`CronJobInterface`／`CronToken` の仕組みがコード上に存在します（`BackupJob` は完全に実装されており、専用の `cron_tokens` テーブルに対するBearer方式の認証、ジョブごとにスコープされ有効期限のあるトークンをサポート）— **しかし現在どのルートにも接続されていません**。実際に動作する `/cron/backup`（または `/api/v1/cron/...`）は存在せず、ユニットテストのみが `CronRunner` を直接実行します。現時点でバックアップをスケジュール実行したい場合は、認証済みの管理者UI経由でトリガーするか、Webルート `admin.backup.create` を自動化してください。

---
関連ページ：[リリースの作成手順](Releasing-a-Version)、[データベース戦略](Database-Strategy)
