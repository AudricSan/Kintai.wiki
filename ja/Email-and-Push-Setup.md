# メールとプッシュの設定

🌐 [English](../Email-and-Push-Setup) · [Français](../fr/Email-and-Push-Setup) · **日本語**

**対象：** Kintaiをホスティングする担当者。結果は**設定 › 通知**（各チャネルの状態とテスト通知）で確認できます。

## 公開アドレス

メール内のリンク、配信停止リンク、Googleカレンダー連携には、インスタンスの**公開URL**が必要です。`.env` の `APP_URL`、または[セットアップアシスタント](Setup-Wizard)／設定で入力したアドレスです。`APP_URL` が設定されていればそちらが優先されます。

## メール

セットアップアシスタント（保存前にテストメールを送信）または `.env` で設定します。

```
MAIL_DRIVER=smtp        # または native（PHPのmail()）
MAIL_FROM_ADDRESS=kintai@your-domain.example
MAIL_FROM_NAME=Kintai
MAIL_HOST=smtp.example.com
MAIL_PORT=465
MAIL_USERNAME=...
MAIL_PASSWORD=...
MAIL_ENCRYPTION=ssl
```

SPF/DKIMを設定した自社ドメインのアドレスを使ってください。そうでないと迷惑メールになります。送信は短いタイムアウト付きの同期処理で、メールサーバーが遅くても、その送信のきっかけになった操作は止まらず、失敗はログに記録されます。

## ブラウザプッシュ（Web Push、Firebase不要）

設定は不要です。インスタンスの**VAPID鍵**はインストールまたはマイグレーション時に自動生成され、データベースに保存されます。必要条件：

- **HTTPS**（`localhost` を除く）
- PHP拡張 `curl`、`openssl`、`mbstring`
- `openssl.cnf` がないPHP環境（主にWindows）向けに、`config/` に代替ファイルが同梱されています

「VAPID鍵の再生成」（設定 › 通知）を行うとすべての購読が無効になり、ブラウザは次のページ読み込みで再購読します。

## モバイルプッシュ（将来のネイティブアプリ向け）

Firebaseプロジェクトが必要です。`config/push.php`（プロジェクトIDとサービスアカウントの認証情報）を設定して有効にしてください。設定しない場合、このチャネルは「無効」と表示され、他には影響しません。

---
関連：[通知](Notifications)、[定期タスク](Scheduled-Tasks)、[トラブルシューティング](Troubleshooting)
