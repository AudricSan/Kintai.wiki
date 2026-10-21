# 定期タスク

🌐 [English](../Scheduled-Tasks) · [Français](../fr/Scheduled-Tasks) · **日本語**

**対象：** Kintaiをホスティングする担当者。一部の機能は、スケジューラーが定期的にKintaiを呼び出さないと「定刻どおり」には動きません。それ以外の機能は動作しますが、反映が遅れます。

## 利用できるタスク

| タスク | 内容 | 推奨頻度 |
|---|---|---|
| `backup` | 自動バックアップ（保持数の整理を含む） | 毎日（例：`0 3 * * *`） |
| `log-purge` | 古い操作ログの削除 | 毎日 |
| `license-check` | ライセンスの再検証 | 毎日 |
| `notification-purge` | 保存期間を過ぎた既読通知と無効なプッシュ購読の削除 | 毎日 |
| `system-notifications` | オーナーへのアラート（更新、マイグレーション、バックアップ、チャネル、上限） | 1時間ごと |
| `calendar-sync` | シフトの変更を連携済みのGoogleカレンダーへ反映（キュー＋突き合わせ、間隔を広げて再試行） | **毎分** |
| `auto-validate` | *daily-reportバンドル*：日報の自動承認 | 1時間ごと |
| `planning-check-escalate` | *planning-checkバンドル*：締め切り時に承認者へ通知 | 5分ごと |

バンドルはタスクを追加できます。お使いのインスタンスの一覧は `php scripts/cron.php` で表示されます。コアのタスク名は予約されています。

## SSHが使える場合（crontab）

```bash
* * * * * php /var/www/kintai/scripts/cron.php calendar-sync >> /var/log/kintai-cron.log 2>&1
0 3 * * * php /var/www/kintai/scripts/cron.php backup        >> /var/log/kintai-cron.log 2>&1
```

`php scripts/cron.php` だけでタスク一覧を表示します。追加のパラメータは `--キー=値` で渡します。成功時の終了コードは0で、トークンは不要です。セットアップアシスタント（[セットアップアシスタント](Setup-Wizard)）では、お使いのパスに合わせてこれらの行をコピーできる形で表示します。

## 共用ホスティング（SSHなし）

ホスティング会社のスケジューラーから、cronトークン付きのURLを呼び出します。

```
https://your-site.example/cron/run/<タスク>?token=あなたのトークン
```

トークンは `php scripts/create-cron-token.php --job=<タスク>`（または管理画面）で作成します。トークンは1つのタスクに限定され、期限を設定できます。URLに含まれるため、HTTPSを使ってください。

## 何も設定しないと？

Kintaiは動作しますが、`calendar-sync` がないとGoogleカレンダーは更新されません。`system-notifications` がなければ、オーナーへのアラートは次の操作時（最大1時間に1回）に届きます。`planning-check-escalate` がなければ、遅延アラートは締め切り後に最初に読み込まれたページで発生します。

---
関連：[インストール](Installation)、[バックアップと更新](Backups-and-Updates)、[トラブルシューティング](Troubleshooting)
