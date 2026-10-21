# メッセージング

🌐 [English](../Messaging) · [Français](../fr/Messaging) · **日本語**

バンドル：`src/Bundles/Messaging/`、フィーチャーキー `messaging`（[フィーチャーフラグとバンドル](Activity-Log-and-Settings#フィーチャーフラグとバンドル) 参照）。

## スレッドとメッセージ

永続化は `MessageRepositoryInterface` を通じて行われます（独立したEloquentモデルはありません — スレッド／メッセージ／参加者はリポジトリレベルの概念であり、Eloquentクラスではありません）。メッセージを送信すると、スレッド＋最初のメッセージ＋参加者の行が作成され（作成者は既読、受信者は未読としてマーク）、その後 [通知システム](Notifications-and-Feedback#通知) を通じて受信者に通知されます。返信すると、メッセージが追加され、他の参加者は未読に戻され、通知されます。

同じコントローラーが `/admin/messages*` と `/employee/messages*` の両方を提供し、閲覧者が管理する店舗に表示範囲を限定します。店舗ごとのフィーチャートグルにより、特定の店舗の従業員に対して「メッセージ」を無効化できます（[店舗の管理](Managing-Stores#店舗設定別テーブル同じフォーム) 参照）— ただし管理者／マネージャーはこれによってブロックされることはありません。

## リアルタイム更新（SSE）

`/messages/{id}/stream` はServer-Sent-Events接続を開きます：SSEヘッダーを設定し、他のリクエストをブロックしないようPHPセッションロックを解放し、その後最大25秒間、1秒ごとに新しいメッセージをポーリングしてSSEイベントとしてプッシュします（再接続のための `Last-Event-ID`／`?since=` サポート付き）。アイドル時にはハートビートを送信します。クライアントの `EventSource` は、25秒のウィンドウが閉じると自動的に再接続します。

## ルート

管理者：`/admin/messages*`（作成、送信、一覧、スレッド表示／返信、スレッド／メッセージの削除）。従業員：`/employee/messages*`（同様の構成）。API：`/api/v1/messages/threads*` — [APIリファレンス](API-Reference#messagingバンドル) 参照。

---
関連ページ：[通知とフィードバック](Notifications-and-Feedback)
