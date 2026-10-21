# 打刻と給与

🌐 [English](../Time-Clock-and-Payroll) · [Français](../fr/Time-Clock-and-Payroll) · **日本語**

## 打刻する

`Timeclock`：`user_id`、`store_id`、`shift_id`（予定されたシフトへのnullable可なリンク）、`shift_date`、`clock_in_time`、`clock_out_time`（稼働中はnull）、`duration_minutes`（稼働中はnull）、`clock_in_ip`／`clock_out_ip`、`notes`。

従業員は `/employee/timeclock` から打刻します — 通常のセッション認証エンドポイントです（Bearerトークン方式のAPIではありません）。既に打刻済みの状態で打刻しようとするとコンフリクトエラーが発生します。打刻終了は、稼働中のエントリを閉じ、`duration_minutes` を計算します。

管理者は `/admin/timeclocks` で、打刻エントリの一覧表示、手動修正（`clock_in_time`／`clock_out_time`、再計算された勤務時間）、削除を行えます。

## 給与概算

`ShiftWageCalculator::costOf()`（`src/Core/Services/ShiftWageCalculator.php`）は、シフトの概算給与が表示されるあらゆる箇所で一貫して使用される**唯一の**解決ポイントです — 管理者向け給与報告書、スタッフ一覧の「概算給与」列、従業員ダッシュボードはすべて同じメソッドを呼び出すため、同じシフトはどこでも常に同じ金額になります。解決順序：時給については、シフト単位の手動 `hourly_rate_override` → 個人の `UserShiftTypeRate` → シフトタイプのデフォルト時給 → 0 ；正味分数については `net_minutes_override` → `duration_minutes - pause_minutes` — [シフト計画](Shift-Scheduling#シフトの手動調整) 参照。別のメソッド `calculate()` は、シフトの勤務時間を、重複するシフトタイプの「バンド」に分割します（日跨ぎシフトにも対応）— Excelインポート確定時に `shifts.estimated_salary`／`wage_breakdown` を設定するために使用されます。

## 給与報告書

ルートグループ `/admin/stores/{id}/reports/salary*` および、全店舗横断の一覧 `/admin/reports/salary`（`AdminSalaryReportController`、バンドル `src/Bundles/SalaryReport/`）。

- **期間：** 暦月を選択するか、**カスタム日付範囲**を選択できます — いずれの場合も、期間が変更されるたびに `GET .../reports/salary/calculate` がシフトから勤務時間・給与・控除をリアルタイムで再計算します（ページ読み込み時に一度だけ計算するのではありません）。
- **計算詳細：** 「計算詳細を見る」ボタンをクリックすると、従業員ごと（店舗全体の報告書の場合）またはシフトごと（従業員スコープの報告書の場合）の内訳を示すモーダルが開きます — 従業員スコープの報告書では、**期間内のすべてのシフト**（曜日、日付、タイプ、勤務時間、総／休憩／実勤務時間、時給、金額、合計を含む）が表示され、単なる総額／控除／手取りの集計だけではありません。
- **従業員スコープの報告書：** `/admin/users` の💰ボタンから起動し、店舗全体ではなく1人の従業員に限定した報告書を作成できます — この場合、店舗全体にのみ関連するフィールド（稼働中の人数、新規採用、退職）は非表示になります。
- **編集：** 既に保存済みの報告書を再計算すると、保存済みの値を上書きする前に確認が求められ、シフトの手動での時給／分数の上書き（[シフト計画](Shift-Scheduling#シフトの手動調整) 参照）が黙って破棄されることは決してありません — 再計算ボタンはシフト（それぞれが既に自身の調整値を保持）を再集計するだけです。

## 給与明細

店舗の控除設定が有効で、**かつ**従業員が `subject_to_deductions` としてマークされている場合、給与明細には健康保険／年金／雇用保険／所得税の割合控除に加え、定額の月次住民税が適用され（税率は店舗ごとに設定 — [店舗の管理](Managing-Stores#店舗設定別テーブル同じフォーム) 参照）、手取り額が算出されます。店舗の従業員ページからWebビューおよびPDF出力としてレンダリングされます。

---
関連ページ：[従業員の管理](Managing-Employees)、[店舗の管理](Managing-Stores)、[シフト計画](Shift-Scheduling)、[日報と人事書類](Daily-Reports-and-HR-Documents)
