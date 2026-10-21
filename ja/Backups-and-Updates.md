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

自動バックアップやその他の定期処理は定期タスク（`backup`、`log-purge`、`license-check`、`notification-purge`、`system-notifications`、`calendar-sync`、および `auto-validate` などのバンドルのタスク）で実行されます。`php scripts/cron.php <タスク>` または `/cron/run/<タスク>?token=…` で起動します（[定期タスク](Scheduled-Tasks)参照）。自動バックアップの失敗または長期未実行（2日超）は、オーナーへのシステムアラートになります（[通知](Notifications)）。

---
関連ページ：[リリースの作成手順](Releasing-a-Version)、[データベース戦略](Database-Strategy)
