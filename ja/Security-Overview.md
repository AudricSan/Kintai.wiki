# セキュリティ概要

🌐 [English](../Security-Overview) · [Français](../fr/Security-Overview) · **日本語**

> 情報源：リポジトリ内の [`docs/security-overview.md`](https://github.com/AudricSan/Kintai/blob/main/docs/i18n/security-overview.ja.md)（[EN](https://github.com/AudricSan/Kintai/blob/main/docs/security-overview.md)／[FR](https://github.com/AudricSan/Kintai/blob/main/docs/i18n/security-overview.fr.md) にも翻訳あり）。

## アーキテクチャによるセキュリティ
- **テナント分離：** 「オーナーごとに1インスタンス」というモデルにより、テナント間のデータ漏洩を設計段階で防止します — [マルチテナンシー](Multi-Tenancy) 参照。
- **依存関係の最小化：** 外部パッケージを減らすことで攻撃対象領域を最小化します。
- **物理的分離：** データベースは論理的または物理的に分離されており、単一データベースが侵害された場合の影響を抑えます。

## 主なセキュリティ対策
- **認証：** Webはセッションベース認証（`SessionMiddleware`）、APIはBearerトークン認証（`ApiAuthMiddleware`）— [APIリファレンス](API-Reference#認証) 参照。
- **認可：** 完全に動的なロールベースアクセス制御（RBAC）：ロールとその権限はデータベースに保存され、Owner が `/admin/roles` で管理します。`PermissionMiddleware`（ウェブ）と `ApiPermissionMiddleware`（API v1）が、店舗ごとのスコープ付きでルート単位の権限キーを適用します — [APIリファレンス](API-Reference#認可rbac) 参照。
- **暗号化：** 安全なパスワードハッシュ化（bcrypt、コスト12）と、機微な設定情報の暗号化。
- **CSRF・XSS対策：** 組み込みの `CsrfMiddleware` と、ビュー層での厳格なエスケープ処理。
- **監査ログ：** シフト変更、設定変更、ユーザー作成などすべての重要な操作が、ユーザーID・日時・IPアドレスとともに記録されます — [活動ログ](Activity-Log-and-Settings#活動ログ) 参照。

## ネットワーク・インフラ
- **SSL/TLS：** すべてのSaaSインスタンスでHTTPSを必須化。
- **セキュリティヘッダー：** HSTS、Content Security Policy（CSP）、X-Frame-Optionsを `SecurityHeadersMiddleware` でデフォルト有効化。
- **レートリミット：** `RateLimiterMiddleware` がログインおよび機微なAPIエンドポイントをブルートフォース攻撃から保護します。

## シークレット管理
- **インスタンスごとのシークレット：** プロビジョニング時にSaaSオーケストレーターが管理します。
- **環境分離：** シークレットはバージョン管理には一切コミットされず、分離された `.env` ファイルや安全なシークレットストア（例：Vault）に保管されます。

## コンプライアンス
- **GDPR対応：** データの可搬性、忘れられる権利、物理的分離により、SaaSにおけるGDPR対応が容易になります。
- **各国の労働法：** 現地の規制に準拠した、労働時間・休憩の厳密な記録をアーキテクチャレベルでサポートします。

## 既知のギャップ（追跡済み、理想論ではありません）
- MessagingバンドルとDailyReportバンドルの `/api/v1/*` ルートには以前 `ApiAuthMiddleware` が欠けていました — **修正済み**。詳細は[変更履歴](https://github.com/AudricSan/Kintai/blob/main/CHANGELOG.md)、および `tests/Unit/Bundles/BundleApiRoutesAuthTest.php` の回帰テストを参照。
- `backup` cronジョブ（`CronRunner` + `BackupJob`）は完全に実装されていますが、現在どのHTTPルートにも接続されていません — [バックアップとアップデート](Backups-and-Updates#スケジュールされたジョブ) 参照。

---
関連ページ：[マルチテナンシー](Multi-Tenancy)、[アーキテクチャ](Architecture)
