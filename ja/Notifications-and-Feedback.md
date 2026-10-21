# 通知とフィードバック

🌐 [English](../Notifications-and-Feedback) · [Français](../fr/Notifications-and-Feedback) · **日本語**

## 通知

`Notification` モデル＋`NotificationService`。トリガーとなるもの：シフト割り当て、休暇の判断（予定に追加／承認／却下）、シフト交換イベント（適用／承諾／拒否／キャンセル）、新着メッセージ。

`NotificationMiddleware` は認証済みのすべてのリクエストで実行され、3つのビュー変数を共有します：未読バッジ件数、（前回確認以降の）トースト通知用の「最近」の通知の短いリスト、ベルのドロップダウン用の最新10件。

閲覧・既読処理：`/notifications`（全件一覧）、`/notifications/{id}/read`、`/notifications/read-all`、そしてリアルタイムトーストのためにフロントエンドが15秒ごとに呼び出す `/notifications/poll` エンドポイント。

### 通知設定とサイレント時間

各ユーザーは **プロフィール › 通知** で、通知の種類ごと（有効な種類を1行ずつ、カテゴリ別に表示）にプッシュ通知とメールを受け取るかを選べます。種類ごとの既定値との差分だけが `notification_preferences` に保存されます。アプリ内のベルは無効にできず、履歴がすべて残ります。さらに **サイレント時間**（例：22:00 → 07:00、インスタンスのタイムゾーン、日付をまたぐ範囲も可）を設定でき、その間もプッシュ通知は届きますが、音やバイブレーションはありません（ブラウザや端末によります）。メールは通常どおり送信されます。通知は保留されないため、再送の必要もありません。同じ設定は `GET|PUT /api/v1/users/{user_id}/notification-preferences` でも利用できます（[APIリファレンス](API-Reference)）。

## フィードバック

`Feedback` モデル（テーブル名 `employee_feedbacks`）— 従業員向けのフィードバックウィジェット（フッターのモーダル）。カテゴリ：`shift`、`schedule`、`app`、`other`。従業員は1〜5段階の星評価、自由記述のメッセージ、匿名の選択を送信でき、任意で自分が勤務した特定のシフトにフィードバックを紐付けられます。

管理者はフィードバックを一覧表示でき（店舗でフィルタ可能、自分が管理する範囲に限定）、エントリを削除できます。

ルート：従業員 `/employee/feedback`、`/employee/feedback/past-shifts`；管理者 `/admin/feedbacks`、`/admin/feedbacks/{id}/delete`；両方のAPIミラー — [APIリファレンス](API-Reference) 参照。

---
関連ページ：[メッセージング](Messaging)、[活動ログと設定](Activity-Log-and-Settings)
