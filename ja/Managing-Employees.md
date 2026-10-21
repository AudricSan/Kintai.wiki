# 従業員の管理

🌐 [English](../Managing-Employees) · [Français](../fr/Managing-Employees) · **日本語**

コントローラー：`AdminUserController`（`src/UI/Controller/Web/Staff/AdminUserController.php`）。

## 役割

認可はハードコードされたロール文字列ではなく、動的なRBACシステムです — 完全なモデル（役割、権限カテゴリ、割り当て、スコープ）については [Roles and Permissions](Roles-and-Permissions) を参照してください。要約すると：ユーザーのアクセス権は**役割の割り当て**（`role_assignments`）から得られます。各割り当てはグローバル（Ownerのように無制限）か、特定の店舗にスコープされたものであり、各役割は `/admin/roles` で編集可能な権限セットを付与します。UIにはもうハードコードされた `staff`/`manager`/`admin` セレクターはありません。

`PermissionMiddleware`（Web）によって適用されます：グローバルな割り当て→無制限；店舗スコープの割り当て→該当する権限が付与されている店舗に `managed_store_ids` が絞り込まれる；どちらもない場合→`/employee` にリダイレクト（`AdminMiddleware`）、または閲覧者の役割がカバーしていない特定の操作については `403 Forbidden`。

## 従業員の作成

ルート：`POST /admin/users`（`storeUser()`）。フィールド：氏名、メールアドレス、電話番号、`employee_code`（一意）、その他の人事フィールド — `furigana_last_name`／`furigana_first_name` は**必須**です（`last_name`／`first_name` だけでなく）、性別、税務区分、生年月日、住所、保証人など。メールアドレスと従業員コードは、入力中にリアルタイムで空き状況が確認されます（`user-form-live-check.js`、デバウンス付きAJAXで `/admin/users/check-email` / `/admin/users/check-employee-code` に問い合わせ）。

**メールによる招待は送信されません。** パスワード欄を空欄にした場合、姓＋名＋従業員コード（ASCIIに翻字）から仮パスワードが自動生成されます — 別の手段で従業員に伝える必要があります。`resetPassword()` は単純にパスワードをリテラルの `'0000'` に設定するだけで、こちらもメールは送信されません。`0000`（または8文字未満のパスワード）でログインしたユーザーには、新しいパスワードを設定するまで全ページにリマインダーバナーが、ログインごとにポップアップが表示されます（`PasswordReminderMiddleware`）。アプリは引き続き利用できますが、APIはトークンを発行しません。` があり、メールアドレスが指定されていない場合は `@kintai.local` のプレースホルダーメールを自動生成します。

作成フォームの**役割**セレクターには、すべての動的な役割（Ownerを含む）が1つのリストに表示されます（[Roles and Permissions](Roles-and-Permissions#assigning-a-role-to-a-user) 参照）。Ownerを選択すると、その役割は組織全体に適用されるため店舗セレクターが非表示になります。

## 従業員編集ページ

`/admin/users/{id}/edit`（`editUser()`／`updateUser()`）。`employees.view` だけでアクセス可能ですが、実際に保存するには `employees.update` が必要です — `employees.view` しか持たない閲覧者には、保存が拒否されるフォームではなく、**読み取り専用モード**（フィールド無効化、警告バナー表示、自動保存なし）でページが表示されます。

- **基本情報／連絡先／人事情報** — カードのグリッド（基本情報、個人詳細、連絡先、保証人、ステータス／Ownerトグル／パスワードリセットを含む従業員情報）。編集のたびにバックグラウンドで保存されます（フィールド変更ごとに自動保存、`user-form-autosave.js`）— ページ下部に表示される「保存」／「キャンセル」は明示的なフォールバックであり、保存する唯一の手段ではありません。
- **店舗テーブル** — 従業員が割り当てられている店舗×シフトタイプの組み合わせごとに1行：店舗、役割、社会保険控除（インラインのトグル、自動保存）、シフトタイプ、基本レート、カスタムレート（インライン入力、自動保存）。行をクリックすると、そのメンバーシップの役割変更、控除の切り替え、メンバーの削除を行うポップアップが開きます。「店舗に割り当て」は常時表示のインラインフォームではなく、選択用モーダルを開きます。
- **レポート** — このメンバーが所属する店舗ごとに、退職報告書または給与報告書を開始するためのクイックリンク。

## 検索

`/admin/users` は、ふりがなフィールドに対する**かな／ローマ字対応の検索**をサポートしています（`kana-search.js`）— ローマ字入力でも、カタカナで登録された従業員名にマッチします。

## 店舗への所属

ユーザーは**複数の店舗**に所属できます（複数の `store_user` 行）。それぞれが独自の役割割り当て、`staff_code`、`hire_date`、`contract_type`、`hourly_rates`、`is_active` フラグ、`deduction_overrides` を持ちます。

## 店舗ごとの時給

`UserShiftTypeRate` により、特定の従業員＋シフトタイプの組み合わせ（ユーザー／シフトタイプのペアごとに一意）に対して個人の時給を設定でき、そのシフトタイプのデフォルトの時給を上書きします。従業員編集ページの店舗テーブルから直接設定／削除するか（上記参照、`setUserRate()`／`deleteUserRate()`）、個別のシフト単位で上書きすることもできます — [Shift Scheduling](Shift-Scheduling#manual-shift-adjustment) を参照。統計や給与明細の計算全般で使用されます — [打刻と給与](Time-Clock-and-Payroll) 参照。

---
関連ページ：[Roles and Permissions](Roles-and-Permissions)、[店舗の管理](Managing-Stores)、[打刻と給与](Time-Clock-and-Payroll)
