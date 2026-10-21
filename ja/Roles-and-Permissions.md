# 役割と権限

🌐 [English](../Roles-and-Permissions) · [Français](../fr/Roles-and-Permissions) · **日本語**

Kintaiの認可モデルは動的なRBACシステムです。ハードコードされたロール文字列（`staff`/`manager`/`admin`）の代わりに、権限は**役割（ロール）**に付与され（Ownerが作成・編集）、役割はユーザーに**割り当て**られます — グローバルに、または特定の店舗に限定されたスコープで。

## 3つのテーブル

- **`roles`** — `name`、`slug`（自動生成、一意）、`color`、`description`、`is_system`。システムロールは**Owner**のみ存在し、インストール時に作成され、読み取り専用（編集・削除不可）で、あらゆる場所のすべての権限を暗黙的に付与します。
- **`role_permissions`** — 特定の役割がどの権限キー（例：`employees.view`、`payroll.generate`）を付与するか。キーは `PermissionCatalog`（`src/Core/Auth/PermissionCatalog.php`）で定義された「カテゴリ.アクション」のペアです — 下記のカテゴリ一覧を参照。
- **`role_assignments`** — 誰がどの役割を、どこで保持しているか：`user_id`、`role_id`、`scope_type`（`global` または `store`）、`scope_id`（店舗ID、グローバルの場合は `null`）。1人のユーザーが店舗ごとに異なる役割を持つことができ、さらに別途グローバルな割り当てを持つこともできます。

適用は `PermissionService::can($user, $permissionKey, $storeId)`（`src/Core/Auth/PermissionService.php`）で行われます — ユーザーの役割割り当てのいずれかが、正しいスコープでそのキーを付与していればtrue。`PermissionMiddleware`（Web）と `ApiPermissionMiddleware`（API）がこれを利用し、`config/permissions.php` / `config/api-permissions.php` からルート→権限キーの対応を読み込みます。

## 役割の管理 — `/admin/roles`

Owner専用（`AdminRoleController`、`src/UI/Controller/Web/System/AdminRoleController.php`）。

- **一覧**（`/admin/roles`）— すべての役割と保持者数。
- **作成／編集**（`/admin/roles/create`、`/admin/roles/{id}/edit`）— 名前、色、説明、そして権限マトリクス：カテゴリごとに1枚のカード、各権限はトグルスイッチで表示され、カテゴリごとの「付与数／合計数」カウンターと「すべて選択」／「すべて解除」のショートカット付き。Owner役割は読み取り専用で表示されます（編集する権限がない — 構造上すべてを持っているため）。
- **削除** — その役割に保持者（`role_assignments` の行）が残っている限りブロックされます。先にすべての割り当てを削除してください。
- **カテゴリの表示** — 無効化されたバンドルに紐づくカテゴリ（[Feature Flags and Bundles](Activity-Log-and-Settings#feature-flags-and-bundles) 参照）はマトリクスから非表示になりますが、その役割がそのカテゴリで既に付与していた権限キーは保存時にそのまま保持され、バンドルが再度有効化されると再表示されます。

## 権限カテゴリ

| カテゴリ | アクション |
| --- | --- |
| `employees` | view, create, update, delete |
| `shifts` | view, create, update, delete, import, export, validate |
| `stores` | view, create, update, delete |
| `payroll` | view, generate, export |
| `documents` | view, create, update, delete |
| `settings` | update |
| `timeoff` | view, create, update, approve, delete |
| `swaps` | view, create, update, approve, delete |
| `timeclock` | view, update, delete |
| `open_shifts` | view, publish, approve |
| `feedbacks` | view, update, delete |
| `daily_reports` | view, create, update, submit, approve, delete |

常に最新の完全なリストは `PermissionCatalog::CATEGORIES` にあります。新規作成された役割は、何も付与されていない状態から始まります。

## ユーザーへの役割の割り当て

独立した「役割を割り当てる」画面はありません — 割り当ては、店舗メンバーシップや従業員をすでに管理している画面で行われます：

- **店舗にメンバーを追加**（`/admin/stores/{id}/members`、または従業員編集ページの「店舗に割り当て」モーダルから）— 役割の選択ドロップダウンには、システム以外のすべての役割が表示されます（`RoleAssignmentSyncService::assignableStoreRoles()`）。これにより `store` スコープの割り当てが作成されます。
- **メンバーの役割を変更**— 同じドロップダウンが、店舗のメンバー一覧や従業員編集ページの「店舗」テーブルにあります（[Managing Employees](Managing-Employees#the-employee-edit-page) 参照）。
- **Ownerアカウント**— ユーザー作成／編集フォームの「Ownerアカウント」トグルは、単純な `is_admin` フラグの切り替えではなく、システムのOwner役割への `global` スコープの割り当てを作成（または削除）します。ユーザー作成フォームの統合された「役割」セレクターには、Ownerがすべての動的な役割と並んで1つのリストに表示されます。

## スコープの挙動

- **店舗スコープ**の割り当ては、その特定の店舗に対してのみ権限を付与します — `PermissionMiddleware` は、確認対象のキーが実際に付与されている店舗に `managed_store_ids` を絞り込み、コントローラーはそのリストでデータをフィルタリングします。
- **グローバルスコープ**の割り当て（Ownerに限らずどの役割でも）は、店舗の制限なくあらゆる場所で権限を付与します。
- ユーザーは複数の割り当てを蓄積できます（例：Store Aで `manager` 役割、Store Bでカスタムの `cashier` 役割）— 権限は現在付与されているものすべての和集合になります。

## セルフサービスの例外

役割にかかわらず、「自分自身」のデータに関しては権限システムを完全にバイパスする操作がいくつかあります：自分自身の打刻、自分自身の休暇申請、自分自身の日報の作成／提出、自分自身のフィードバック送信。API側の正確なself/membershipルールについては [API Reference](API-Reference#authorization-rbac) を参照してください。

---
関連ページ：[Managing Employees](Managing-Employees)、[Managing Stores](Managing-Stores)、[Security Overview](Security-Overview)、[API Reference](API-Reference#authorization-rbac)
