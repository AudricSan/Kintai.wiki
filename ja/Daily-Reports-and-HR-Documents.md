# 日報と人事書類

🌐 [English](../Daily-Reports-and-HR-Documents) · [Français](../fr/Daily-Reports-and-HR-Documents) · **日本語**

## 日報（バンドル）

バンドル：`src/Bundles/DailyReport/`、フィーチャーキー `daily-report`（[フィーチャーフラグとバンドル](Activity-Log-and-Settings#フィーチャーフラグとバンドル) 参照）。

各レポートは店舗・日ごとのKPIを記録します：`sales_total`、`customer_count`、`labor_cost`、`waste_total`、自由記述のメモ、その他何でも入れられるJSONの `data` フィールド。店舗・日ごとに1レポート（一意制約により強制）。

**ワークフロー：下書き → 提出 → 承認**。`DailyReportPermissionService` によって管理されますが、これは今や店舗ごとの旧来の `store_user.role` 文字列ではなく、動的RBAC権限カタログ（`daily_reports.*` — [Roles and Permissions](Roles-and-Permissions) および [API Reference](API-Reference#認可rbac) 参照）を参照します。店舗ごとのJSON設定（`daily_report_settings`）は、認可に関わらない項目（メール送信先、`auto_send_on_validate`、`auto_validate_time`、リマインダー時刻、「レポートなし」警告時刻、表示列、累積モード）を引き続き管理します。

- **自分自身の**レポートの作成・提出は常にセルフサービスです：その店舗で機能が有効になっていれば、店舗のメンバーは誰でも権限なしに行えます（自分で打刻する、自分の休暇を申請するのと同じ考え方）。
- **誰の**ものであれレポートの編集・承認・メール送信・削除には、`/admin/roles` でロール（グローバルまたは店舗単位）を通じて付与される対応する権限（`daily_reports.update`／`.approve`／`.delete`）が必要です。
- レポート一覧・詳細の閲覧には `daily_reports.view` が必要で、権限がない一般メンバーは自分自身のレポートのみセルフサービスで閲覧できます。
- 承認されると、レポートをメール送信できます — `auto_send_on_validate` が設定されている場合は自動的に行われます。

**PDF出力：** `DailyReportPdfService` がmPDF経由でレポートをレンダリングします（ロケールは作成者→店舗→フランス語デフォルトの順で解決）。

**メール送信：** `DailyReportMailService` がインラインHTMLのサマリーを作成し、PDFを添付して、アプリのメーラー経由で送信します — `mail_recipients` が設定されている場合のみ。

**自動承認スケジュール：** `DailyReportAutoValidateService`。`scripts/auto-validate-reports.php` によって呼び出され、cron（または `/cron/auto-validate` エンドポイント — [バックアップとアップデート](Backups-and-Updates#スケジュールされたジョブ) 参照）経由で毎時実行される想定です。各アクティブな店舗について、現在時刻が `auto_validate_time` と一致し、昨日のレポートがまだ承認されていない場合、承認を行い — 設定されていれば — PDFを生成してメール送信します。

ルート：`/admin/stores/{id}/daily-reports*`（作成／表示／編集／提出／承認／メール送信／PDF／削除／設定）、`/admin/daily-reports` にグローバルな「全レポート」ビュー、そして `/api/v1/daily-reports*` に完全なAPIミラー。

## 人事書類（それぞれが独自のバンドル）

`HiringReport`、`ResignationReport`、`SalaryReport` はそれぞれ独自のバンドルに存在します（`src/Bundles/HiringReport/`、`src/Bundles/ResignationReport/`、`src/Bundles/SalaryReport/`）— 名前は似ていますが、いずれもDailyReportバンドルには含まれません。以前は単一の汎用Coreコントローラー（`AdminReportController`、内部で `repo(string $type)` によるディスパッチ）を共有していましたが、そのコントローラーは廃止され、3つのバンドルコントローラー（`AdminHiringReportController`、`AdminResignationReportController`、`AdminSalaryReportController`）に置き換えられました。これらは再利用可能なトレイト `HasStaffReportCrud` を通じてCRUD／PDFロジックを共有しています。アクセスは標準の [Roles and Permissions](Roles-and-Permissions) システムによって管理されます（採用／退職には `documents.*`、給与には `payroll.*`）。

- **採用報告書：** 新規採用の書類 — 氏名、ふりがな、生年月日、住所、保証人など。このバンドルが有効かどうかに関わらず、Coreは従業員が作成されるたびに（通常フォームおよびExcelクイック作成の両方で）自動的に採用報告書を生成し続けます — バンドルを無効化しても、閲覧／編集／PDFのUIが失われるだけで、この自動生成や基礎データは失われません。
- **退職報告書：** 保存時に**ユーザーアカウントも無効化**します（後で再度有効化するか、報告書とともにアカウントを完全に削除することも可能）。
- **給与報告書：** 給与サマリーです — カスタム日付範囲、計算詳細モーダル、従業員スコープの報告書については [打刻と給与](Time-Clock-and-Payroll#給与報告書) を参照してください。作成フォームの初期値は、当月の売上合計を事前入力するためにDailyReportバンドルのデータを読み取ります — バンドル間の依存関係であり、給与報告書の作成にはDailyReportが有効のままであることが前提となります。

これら3つのPDF出力は、独自のmPDF設定を使用し、**明示的なCJKフォント検出**を行います（バンドルされた `NotoSansJP-Regular.ttf`、フォールバックとしてWindowsにインストールされた日本語フォント）— DailyReportバンドルのPDFサービスよりも堅牢なCJK対応です。

ルート：`/admin/stores/{id}/reports/{hiring|resignation|salary}`（CRUD＋PDF）、および全店舗横断の `/reports/resignation` と `/reports/salary`。

---
関連ページ：[打刻と給与](Time-Clock-and-Payroll)、[活動ログと設定](Activity-Log-and-Settings)
