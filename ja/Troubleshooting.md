# トラブルシューティング

🌐 [English](../Troubleshooting) · [Français](../fr/Troubleshooting) · **日本語**

**対象：** Kintaiをホスティングする担当者。まずログを確認してください：`storage/logs/error.log` と操作ログ画面。

| 症状 | 考えられる原因 | 対処 |
|---|---|---|
| 白い画面／HTTP 500 | PHPエラー、拡張の不足、書き込み不可のフォルダ | `storage/logs/error.log` を確認。PHP 8.3以上、拡張 `pdo_sqlite`/`pdo_mysql`、`mbstring`、`gd`、`intl`、`curl`、`openssl` を確認し、`storage/` を書き込み可能にする |
| インストーラーが「インストール済み」と表示 | `storage/installed.lock` が存在 | 正常な動作。再インストールするにはロックと `config/database.local.php` を削除（**破棄してよいインスタンスのみ**） |
| 更新後に新機能がない | マイグレーション未適用 | `php scripts/db-migrate.php` を実行（更新画面は自動で実行） |
| スタイルやスクリプトが古い | ブラウザ／サービスワーカーのキャッシュ | 一度強制再読み込み。アプリはリリースごとにキャッシュを更新 |
| メールが届かない | SMTP設定、公開URLなし、迷惑メール | [メールとプッシュの設定](Email-and-Push-Setup)。設定 › 通知でチャネルの状態を確認し、テスト送信 |
| ブラウザプッシュが届かない | HTTPSでない、拡張不足、許可の拒否、アプリ未インストールのiPhone | 同じページを参照。最後の手段としてVAPID鍵を再生成 |
| Googleカレンダーが更新されない | `calendar-sync` が未設定、トークン失効、プロジェクトが「テスト」 | [カレンダー](Calendars-and-iCal)。プロフィールのタブで最終同期とエラーを確認 |
| Googleのテストで「Invalid client」 | クライアントID／シークレットの誤り | Google Cloudコンソールから再度コピー |
| 定期タスクが何もしない | パスやPHPバイナリの誤り、トークンなし | `php scripts/cron.php <タスク>` を手動で実行して出力を確認（[定期タスク](Scheduled-Tasks)） |
| バンドルがインストールできない | サーバーからインターネットに出られない、コントラクト非互換、プランの上限 | マーケットに理由が表示されます。コアを更新するかライセンスを取得 |
| 見られるはずのページで403 | ロールが未割り当て | [ロールと権限](Roles-and-Permissions)を参照（オーナーにも管理者フラグだけでなくロールの割り当てが必要） |
| 画像をアップロードできない | `upload_max_filesize`、`gd` がない | PHPの上限を上げ、`gd` を有効にする |

解決しない場合は、ログの抜粋とKintaiのバージョン（設定 › 更新）を添えてGitHubでissueを作成してください。
