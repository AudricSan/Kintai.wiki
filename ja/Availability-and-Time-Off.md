# 勤務可能時間と休暇

🌐 [English](../Availability-and-Time-Off) · [Français](../fr/Availability-and-Time-Off) · **日本語**

## 週次の勤務可能時間

`Availability`：`user_id`、`store_id`、`day_of_week`（0〜6）、`start_time`、`end_time`、`is_available`。

従業員の勤務可能時間を編集する**専用の管理者コントローラーはありません** — 従業員自身のプロフィールページからのセルフサービスのみです（`POST /employee/profile/availability`）。保存すると、その店舗の既存の行がすべて置き換えられます：曜日ごとに1行、選択した時間帯で `is_available = 1` にするか、プレースホルダーとして `00:00〜23:59`／`is_available = 0` の行にします。管理者側のツールが必要な場合のためのプログラム的なCRUD用REST API（`AvailabilityController`）も存在します — [APIリファレンス](API-Reference#勤務可能時間) 参照。

## 休暇申請

`TimeoffRequest`：`user_id`、`store_id`、`start_date`、`end_date`、`type`（`vacation`／`sick`／`personal`／`unpaid`／`other`）、`status`（デフォルト `pending`）、`reason`、`admin_note`、`processed_by`／`processed_at`。

- **従業員**は申請を提出し（`/employee/timeoff`、`pending` のまま）、保留中であればキャンセルできます。
- **管理者**（`/admin/timeoff`）は、保留中の申請を承認または却下できます（いずれの場合も従業員に通知）。または、従業員に代わって**直接承認済み**の休暇を作成できます（例：強制的な休暇／病欠）— 申請段階を完全にスキップします。休暇エントリの削除はステータスに関わらず可能で、承認済みの休暇をカレンダーから取り消す際に便利です。

承認済みの休暇は、その従業員のその日付でのシフト作成をブロックします — [シフト計画](Shift-Scheduling#シフトの作成と表示) 参照。

---
関連ページ：[シフト計画](Shift-Scheduling)、[オープンシフトとシフト交換](Open-Shifts-and-Swaps)
