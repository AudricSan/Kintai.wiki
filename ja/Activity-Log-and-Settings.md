# 活動ログと設定

🌐 [English](../Activity-Log-and-Settings) · [Français](../fr/Activity-Log-and-Settings) · **日本語**

## 活動ログ

`ActivityEntry` モデル（テーブル `activity_log`）、`/admin/activity` で閲覧可能 — レベル、チャンネル、アクション、リソースタイプ、ユーザー、店舗、日付範囲、フリーテキストでフィルタ可能、100件／ページでページネーション。別タブでは生の `storage/logs/error.log` ファイルを直接テールします（DBベースの活動ログとは別物）。

記録されるアクションは、アプリのほぼすべての書き込み操作に及びます：日報、人事レポート、メッセージ、フィードバック、店舗写真、言語／翻訳の編集、iCalトークンの再生成、PDF／iCalエクスポート、Excelシフトインポート、オーナー設定の変更など。

## アプリ設定

背後のモデル名は `AppSetting`（汎用的なキー・バリューテーブル）ですが、実際の管理画面は **Owner Settings**（`/admin/owner-settings`、`is_admin` 制限）です。現在設定可能な項目：`app_subtitle`（「Kintai」ブランディングの下に表示される会社名）、`app_login_notice`（ログインページのメッセージ）、`app_support_email`、`backup_max_keep`（0〜365）、`backup_auto_enabled`。同じキー・バリューストアは、他の機能固有の設定（例：[店舗写真](iCal-and-Store-Photos#店舗写真) の `photo_retention_days`／`photo_cleanup_delay`）にも使用されます。

## 言語／翻訳

`/admin/languages`（`is_admin` 制限）は、設定済み言語の一覧を管理します（追加／デフォルト設定／有効・無効切り替え／削除 — 現在のデフォルト言語は無効化・削除できず、最後の有効な言語も削除できません）。

**実際の翻訳編集はJSONファイルベース**であり、DBテーブルではありません：`JsonTranslationRepository` が `lang/{locale}.json`（および言語一覧用の `lang/languages.json`）を読み書きし、キーをソートしてきれいに整形します。「編集」ページでは、ある言語の翻訳キーをページネーション／検索でき、AJAX経由で単一キーの追加・更新・削除が行えます（`^[a-z0-9_.]+$` で検証）。

## フィーチャーフラグとバンドル

バンドルは自動検出されます（`BundleDiscoveryService` が `src/Bundles/*/` をスキャン — 手動でリスト化する設定ファイルはありません）。検出されたバンドルが実際に読み込まれるかどうかは別の話で、`FeatureManager` が決定します：起動時に `LicenseServiceProvider` が `enabled_features` をそこに読み込み、インスタンスに何も設定されていない場合は `config/license.php` の `enabled_features` 配列にフォールバックします。`BundleServiceProvider` は、そのフィーチャーキーが有効な場合にのみバンドルのルート／サービスをマウントします。

**Ownerはアプリ内の `/admin/bundles`** でバンドルを有効化・無効化します（`BundleSettingsController`）。設定はインスタンスごとに `app_settings.enabled_bundles` に保存され、通常の（公式）バンドルであれば設定ファイルの編集や再起動は不要です。`config/official-bundles.php` は、Kintaiプロジェクトが実際に保守しているバンドルのスラッグを一覧化しています。検出されたがこのリストにないバンドルは `/admin/bundles` でサードパーティとしてフラグ付けされ、メインプロジェクトによって保守されていない旨の警告が表示されます。これは、[店舗ごとのフィーチャートグル](Managing-Stores#店舗設定別テーブル同じフォーム)とは異なる、より粗い粒度のスイッチです。店舗ごとのフィーチャートグルは、バンドルがグローバルに有効であっても、特定の店舗で機能（例：「メッセージ」）を無効化できます。

---
関連ページ：[アーキテクチャ](Architecture#モジュール型バンドル)、[セキュリティ概要](Security-Overview)
