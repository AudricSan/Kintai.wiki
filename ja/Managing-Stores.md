# 店舗の管理

🌐 [English](../Managing-Stores) · [Français](../fr/Managing-Stores) · **日本語**

**グローバルオーナー**（`users.is_admin = 1`）のみが店舗の作成・削除を行えます — 店舗マネージャーが試みると `ForbiddenException` が発生します。コントローラー：`AdminStoreController`（`src/UI/Controller/Web/Staff/AdminStoreController.php`）、ビジネスロジックは `StoreService` にあります。

## 店舗の作成・編集

ルートグループ：`/admin/stores*`。店舗は以下の項目を持ちます：

| フィールド | 備考 |
| --- | --- |
| `name`、`code` | `code` は一意 |
| `type` | デフォルト `retail` |
| `timezone`、`currency`、`locale` | デフォルト `UTC`、`EUR`。JPYの場合、別途「円記号のスタイル」設定で、金額が表示されるすべての箇所について漢字（円、従来のデフォルト）か国際記号（¥）かを選択できます |
| `address_street/city/postal/country`、`phone`、`email` | |
| `break_settings`（JSON） | デフォルト `{"min_shift_hours":6,"break_minutes":60}` |
| `opening_hours`（JSON） | |
| `low_staff_hour_start/end`、`min_staff_per_day` | 人員不足の警告に使用 |
| `min_shift_minutes` / `max_shift_minutes` | デフォルト120／480 — シフト作成時に適用 |
| `week_start_day` | デフォルト1（月曜日） |

店舗編集フォームには、基本情報、シフト制限、Excelインポートのマッピング、給与控除率、フィーチャートグルのタブがあり、すべてまとめて保存されます。

## 店舗設定（別テーブル、同じフォーム）

- **控除設定**（`store_deduction_settings`、店舗ごとに1行）：`enabled`、`health_insurance_rate`（4.99%）、`pension_rate`（9.15%）、`employment_insurance_rate`（0.60%）、`income_tax_rate`、`resident_tax_monthly` — 給与明細の控除計算に使用、[打刻と給与](Time-Clock-and-Payroll) 参照。
- **Excelインポート設定**（`store_import_settings`）：`col_start/col_end`、`base_hour`、`minutes_per_col`、`block_size`、`shift_rows`、`sheet_filter_pattern`、`auto_pause_after_minutes`、`auto_pause_minutes` — Excelシフトインポーターが使用、[シフト計画](Shift-Scheduling#excelインポート) 参照。
- **フィーチャートグル**（`store_features`、複合キー `store_id`＋`feature_key`）：`shifts`、`timeclock`、`timeoff`、`swaps`、`open_shifts`、`messages`、`daily_reports` の店舗ごとのオン／オフ。ある店舗に行が1つも存在しない場合、**すべての機能はデフォルトで有効**とみなされます。これは、[フィーチャーフラグとバンドル](Activity-Log-and-Settings#フィーチャーフラグとバンドル) にあるグローバルなバンドルフラグよりも細かい粒度の設定です — Messagingバンドルがグローバルに有効な場合でも、特定の店舗だけメッセージング機能を無効化する、といったことが可能です。

## 店舗への所属

ユーザーはピボットテーブル `store_user` を介して店舗に所属します（時給・所属の詳細は [従業員の管理](Managing-Employees) 参照、役割の選択ドロップダウンが実際に何を割り当てるかは [Roles and Permissions](Roles-and-Permissions) 参照）。所属関連ルート：`/admin/stores/{id}/members`（追加／役割変更／削除）、メンバーごとの控除上書きは `/admin/stores/{id}/members/{mid}/deductions`。

## 統計、収益性、給与明細

`AdminStoreController` は、店舗レベルの統計、収益性、従業員ごとの給与明細ビュー／PDF出力も提供します — 計算の詳細は [打刻と給与](Time-Clock-and-Payroll#給与明細) を参照。

---
関連ページ：[従業員の管理](Managing-Employees)、[Roles and Permissions](Roles-and-Permissions)、[シフト計画](Shift-Scheduling)
