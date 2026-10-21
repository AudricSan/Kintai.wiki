# アーキテクチャ

🌐 [English](../Architecture) · [Français](../fr/Architecture) · **日本語**

> 情報源：リポジトリ内の [`docs/architecture.md`](https://github.com/AudricSan/Kintai/blob/main/docs/i18n/architecture.ja.md)（[EN](https://github.com/AudricSan/Kintai/blob/main/docs/architecture.md)／[FR](https://github.com/AudricSan/Kintai/blob/main/docs/i18n/architecture.fr.md) にも翻訳あり）。

## 全体設計
Kintaiはモジュール化されたMVCアーキテクチャを採用し、高い可搬性と分離性を実現しています。

### 1. 「オーケストレーテッド・シングルテナント」モデル
Kintaiは共有インフラ型のSaaSではありません。
- **データプレーン：** 各オーナー（テナント）は専用のアプリケーションインスタンスと専用データベースを持ちます。
- **コントロールプレーン：** 中央のオーケストレーション層（Kintai SaaS）が、これらインスタンスのライフサイクル（プロビジョニング、更新、バックアップ）を管理します。

### 2. コアコンポーネント
- **コアアプリケーション：** PSR-12とSOLID原則に基づく独自設計のPHP 8.3フレームワーク。
- **ルーター：** Web・API・Cronの各ルートを扱う独自の正規表現ベースルーター（`src/Core/Router.php`）。
- **コンテナ：** サービス管理のための軽量な依存性注入（DI）コンテナ（`src/Core/Container.php`）、型ヒントによりコンストラクタの依存関係を自動解決します。
- **ミドルウェア：** 認証・国際化・セキュリティなど横断的関心事のためのパイプライン — `config/middleware.php` 参照。

## リクエストのライフサイクル
`public/index.php` が唯一のフロントコントローラーです。`kintai\Core\Application` を構築し、以下を行います：
1. `Container` と `Router` をインスタンス化。
2. コアサービスプロバイダーを順に登録：`DatabaseServiceProvider`、`RepositoryServiceProvider`、`AuthServiceProvider`、`AppServiceProvider`、`LicenseServiceProvider`、`BundleServiceProvider`。
3. `config/app.php`、`config/middleware.php`、`config/routes.php` を読み込み。
4. プロバイダーを起動し、その後 `BundleManager` を起動。
5. 各リクエストで：一致する `Route` を解決し、`MiddlewarePipeline` 経由で「グローバルミドルウェア＋ルート固有ミドルウェア」を実行し、コンテナから解決された `[コントローラークラス, メソッド]` にディスパッチ。
6. 例外は `Application::handleException()` で一元的にレスポンスへ変換されます — 正確なJSON形式は [APIリファレンス](API-Reference#エラー形式) を参照。

## データ層
全体像は [データベース戦略](Database-Strategy) を参照 — Eloquentのみ、リポジトリパターン、SQLite/MySQL。

## モジュール型バンドル
機能は **Core**（常に有効）と **Bundles**（`src/Bundles/*/`）に分かれていますが、いずれもこのAGPL-3.0リポジトリの一部であり、別ライセンスの下に隠された機能はありません。常時有効なコアを超える機能はすべてバンドルとして提供されます：Messaging、Daily Reports、Store Photos、Time Off、Shift Swaps、Open Shifts（シフト獲得）、Resignation Report、Salary Report、Hiring Report、Feedback、Timeclock — Coreは現在、Shift・User・Store、および横断的インフラ（認証、i18n、通知、設定、cronなど）にまで絞られています。

- **検出：** `BundleDiscoveryService` が起動時に `src/Bundles/*/` をスキャンし、`Bundle` を継承するすべての `{Name}\{Name}Bundle` クラスを見つけます — レジストリにハードコードされたものは何もなく（`config/bundles.php` はもう存在しません）、サードパーティのバンドルは `src/Bundles/` に配置するだけで（同じPSR-4規約：`kintai\Bundles\{Name}\{Name}Bundle`）検出されます。
- **フィーチャーフラグ：** 検出されたバンドルが実際に読み込まれるかどうかは `FeatureManager` が決定し、`LicenseServiceProvider` から供給を受けます — これはライセンスの問題ではなく、デプロイ上の設定です。Ownerは**`/admin/bundles`**からインスタンスごとにバンドルを切り替えます（`app_settings.enabled_bundles` に保存）。未設定の場合は `config/license.php` の `enabled_features` にフォールバックします。[フィーチャーフラグとバンドル](Activity-Log-and-Settings#フィーチャーフラグとバンドル)参照。
- **公式 vs サードパーティ：** `config/official-bundles.php` は、Kintaiプロジェクトが実際に開発・保守しているバンドルのスラッグを一覧化しています — この区別における唯一の情報源です。検出されたがこのリストにないバンドルは、`/admin/bundles` でサードパーティとしてフラグ付けされ、メインプロジェクトによって保守されていない旨の警告が表示されます。
- **フックシステム：** Coreはバンドルに対し、UI要素・APIルート・ロジックを注入できる拡張ポイントを提供します（`Bundle::loadRoutesFrom()`、`loadViewsFrom()`）。

## マルチテナンシー
**コードレベルではなくデプロイレベル**で実現されています — [マルチテナンシー](Multi-Tenancy) 参照。

## フロントエンド戦略
- **サーバーサイドレンダリング：** ネイティブPHPビュー（`src/UI/View/`）、`kintai\UI\ViewRenderer` 経由でレンダリング。
- **Vanilla JS & CSS：** ビルド工程もフロントエンドフレームワークもなし — `public/assets/css/src/{components,features}/` と `public/assets/js/modules/`。
- **モバイルファースト：** 外出先でシフトを確認する従業員向けのレスポンシブデザイン。

## API・連携
- **API V1：** サードパーティツールとの連携を可能にするRESTful API（`/api/v1/*`）— 完全な [APIリファレンス](API-Reference) を参照。
- **iCal：** 店舗ごとのトークンで保護された、従業員向けの個人カレンダー — [iCal連携](iCal-and-Store-Photos#ical連携) 参照。

---
関連ページ：[データベース戦略](Database-Strategy)、[マルチテナンシー](Multi-Tenancy)、[セキュリティ概要](Security-Overview)
