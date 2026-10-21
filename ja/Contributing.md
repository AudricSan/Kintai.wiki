# コントリビュート

🌐 [English](../Contributing) · [Français](../fr/Contributing) · **日本語**

完全なコントリビューションガイドラインはリポジトリ内にあります：[`CONTRIBUTING.md`](https://github.com/AudricSan/Kintai/blob/main/docs/i18n/CONTRIBUTING.ja.md)（[EN](https://github.com/AudricSan/Kintai/blob/main/CONTRIBUTING.md)／[FR](https://github.com/AudricSan/Kintai/blob/main/docs/i18n/CONTRIBUTING.fr.md) もあり）— コードとの乖離を防ぐため、ここに複製せずそちらで管理しています。

## クイックリファレンス

- すべてのPHPファイルで `declare(strict_types=1)`；名前空間ルート `kintai\` は `src/` にマッピングされます（PSR-4）。
- コントローラー：`final class`、コンストラクタインジェクション、`method(Request $request): Response` の形のメソッド。ルートパラメータは `$request->param('name')` 経由で読み取り、メソッド引数としては受け取りません。
- 永続化は必ずリポジトリインターフェース（`src/Core/Repositories/*Interface.php`）経由で行います — コントローラーやサービスからEloquentモデルを直接呼び出すことは禁止です。[データベース戦略](Database-Strategy) 参照。
- コード内のコメントはフランス語で記述します。
- 新規／変更された機能には、必ず `tests/Unit/`（該当する場合は `tests/Integration/`）配下にPHPUnitテストが必要です。
- 変更を始める前に新しいgitブランチが必須で、1ブランチにつき1つの目的とします。完全なワークフロールールは `CONTRIBUTING.md` を参照してください。
- `config/database.local.php` を絶対にコミットしないでください。

```bash
composer install
php -S 127.0.0.1:8000 -t public
vendor/bin/phpunit
```

---
関連ページ：[アーキテクチャ](Architecture)、[インストール](Installation)
