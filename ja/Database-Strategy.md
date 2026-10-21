# データベース戦略

🌐 [English](../Database-Strategy) · [Français](../fr/Database-Strategy) · **日本語**

> 情報源：リポジトリ内の [`docs/database.md`](https://github.com/AudricSan/Kintai/blob/main/docs/i18n/database.ja.md)（[EN](https://github.com/AudricSan/Kintai/blob/main/docs/database.md)／[FR](https://github.com/AudricSan/Kintai/blob/main/docs/i18n/database.fr.md) にも翻訳あり）。

## 概要
Kintaiは唯一のデータアクセス層として **Eloquent ORM**（`illuminate/database` ^13.19）を使用しています。SQLite（デフォルト、設定不要）とMySQL/MariaDB（本番規模）に対応 — `config/database.php` でドライバーを選択する、ドライバー非依存の設計です。

## Eloquent ORM

**初期化** — `DatabaseServiceProvider` が `Illuminate\Database\Capsule\Manager` 経由で起動します。

**モデル**（`src/Domain/Eloquent/`）— 36個の `final` Eloquentモデルがあり、いずれも同じパターンに従います：`$guarded = []`、`$timestamps = false`、リレーション/キャスト以外のロジックは持ちません。ドメイン別の分類：

- **テナンシー：** `User`、`Store`、`StoreUser`
- **シフト管理：** `Shift`、`ShiftType`、`Availability`、`ShiftClaim`、`ShiftSwapRequest`
- **勤怠・給与：** `Timeclock`、`TimeoffRequest`、`UserShiftTypeRate`、`StoreDeductionSetting`
- **日報・人事：** `DailyReport`、`HiringReport`、`ResignationReport`、`SalaryReport`、`Feedback`
- **コミュニケーション：** `MessageThread`、`ThreadMessage`、`ThreadParticipant`、`Notification`
- **システム・設定：** `ActivityEntry`、`AppSetting`、`ApiToken`、`CronToken`、`IcalToken`、`PasswordResetToken`、`ImportAlias`、`StoreFeature`、`StoreImportSetting`、`StorePhotoImage`、`StorePhotoSubmission`、`UserDashboardPref`、`UserNavPref`
- **i18n：** `Language`、`Translation` — レガシーモデル。ランタイムでは読み込まれず、翻訳は `JsonLanguageRepository`/`JsonTranslationRepository` 経由で `lang/*.json` から提供されます。既知の技術的負債であり、削除が予定されています。

常に最新かつ正確な一覧は `ls src/Domain/Eloquent/` を実行して確認してください。

**リポジトリパターン** — `src/Core/Repositories/` にある30個のリポジトリインターフェースが、`RepositoryServiceProvider` で実装にバインドされています。コントローラーやサービスがEloquentモデルを直接扱うことは**禁止**されており、必ず注入済みのリポジトリインターフェース経由で行います。ほとんどの実装はEloquentモデルをラップしますが、`Language`/`Translation` のインターフェースは例外で、代わりにJSONファイルベースのリポジトリにバインドされています（対応する `Database*Repository` はディスク上に残っていますが、JSON移行以前の未使用のデッドコードであり、今後のクリーンアップ対象です）。

## マイグレーションシステム
PHPベースで統一されており、1つのマイグレーションファイルでSQLiteとMySQLの両方をカバーします。生SQLやドライバー別の重複はありません。

- **格納場所：** `database/migrations/php/`（41マイグレーション）
- **実行コマンド：** `php scripts/db-migrate.php`
- **基底クラス：** `kintai\Core\Database\Migration`
- **冪等性：** `$this->schema()->hasTable()` によるガードにより、何度実行しても安全です。

## 対応ドライバー
- **SQLite：** デフォルト。設定不要のファイルベースで、シングルテナントのデプロイに適しています。
- **MySQL / MariaDB：** より高い書き込み並行性や既存のホスティングインフラを活用したい場合に。

> **SQLiteでは `ON DELETE CASCADE` が適用されません** — 依存する行の削除はリポジトリのコード内で明示的に行われ、両ドライバー間で動作の一貫性を保っています。親行を削除する新しいリポジトリを追加する際は、子行も明示的に削除するようにしてください。

## バックアップと可搬性
- 各インスタンスはデータベースとアップロードファイルの両方を含む完全なSQLダンプ（`BackupService`）をトリガーできます — [バックアップとアップデート](Backups-and-Updates) 参照。
- 各テナントは単一かつ自己完結したデータベースであるため、自社ホスティングへの移行はDBダンプとKintaiのソースコードだけで完了し、データ抽出の手順は不要です。

---
関連ページ：[アーキテクチャ](Architecture)、[マルチテナンシー](Multi-Tenancy)
