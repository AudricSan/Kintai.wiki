# リリースの作成手順

🌐 [English](../Releasing-a-Version) · [Français](../fr/Releasing-a-Version) · **日本語**

> 情報源：リポジトリ内の [`docs/releasing.md`](https://github.com/AudricSan/Kintai/blob/main/docs/releasing.md)（[FR](https://github.com/AudricSan/Kintai/blob/main/docs/i18n/releasing.fr.md)／[JA](https://github.com/AudricSan/Kintai/blob/main/docs/i18n/releasing.ja.md) にも翻訳あり）— こちらが最も詳細な正規版です。このページは要約です。

デプロイ済みの各インスタンスは、`GithubUpdateService`（[バックアップとアップデート](Backups-and-Updates) 参照）を通じて `/admin/update` から新バージョンを自動的に検知・適用します。

## 仕組み

- `GithubUpdateService::checkLatestRelease()` は `GET /repos/{GITHUB_UPDATE_REPO}/releases`（最新版のみでなく全リスト）を呼び出し、GitHubが選択されたリリースのタグ向けに自動生成するアーカイブ（`zipball_url`）をダウンロードします。手動でビルドやアップロードを行う必要は一切ありません — GitHub Releaseが存在すれば十分です。
- 各インスタンスは、Ownerが `/admin/update` で選択する3つの**更新チャンネル**のいずれかに従います：**Release**（`main` から、prerelease扱いでないもの）、**Beta**（`main` または `beta` から）、**Alpha**（どのチャンネルでも）。リリースのチャンネルは、タグの文字列ではなく `target_commitish`（ソースブランチ）から読み取られます。
- `alpha`、`beta`、`main` は**保護されたブランチ**です：公開にはPR＋CIのパスが必要で、直接pushはできません。
- カウントされるのは **GitHub Release** のみです（単なるタグやコミットは対象外）。設定ファイル内に `v` プレフィックスは付けません（Gitタグにのみ存在）。

## バージョンスキーマ：`X.Y.Z-<週の文字><サブバージョン>`

古典的なsemverのMAJOR.MINOR.PATCHではなく、**チャンネルごと**の独立した累積カウンター：

- **X** — `main` で公開された安定版リリースの数。
- **Y** — `beta` で公開されたベータ版リリースの数。
- **Z** — `alpha` で公開されたアルファ版リリースの数。

それぞれ、公開先のチャンネルに対してのみ**手動で**「+1」します。プレリリース（alpha/beta）には自動計算される `-<週の文字><サブバージョン>` サフィックスが付きます：文字は現在のISO週（全単射のbase26、`a`＝第1週…`z`＝第26週、`aa`＝第27週…）、サブバージョンは新しいISO週ごとに1にリセットされ、その週にalpha/betaが公開されるたび（両チャンネル合算）にインクリメントされます。`main` 上の安定版リリースにはサフィックスが付きません。

## 新しいバージョンを公開する

1. 作業ブランチ上で：`CHANGELOG.md` の `## [Unreleased]` を日付付きの `## [X.Y.Z] - 日付` にリネームし（その上に新しい空の `## [Unreleased]` を追加）、`composer.json` と `.env` の `APP_VERSION`（および `.env.example`）をバンプします — 対象チャンネルのカウンター**のみ**をインクリメントします。
2. `alpha`、`beta`、または `main` へPRを開きます。CIがグリーンになったらマージします（ブランチ保護により必須）。
3. `.github/workflows/release.yml` が結果のpushで実行されます：タグを計算し（alpha/betaでは週文字／サブバージョンのサフィックス付き）、`CHANGELOG.md` からリリースノートを抽出し、Gitタグ＋GitHub Releaseを作成します — 手動で行うことは他にありません。alpha/betaの公開ごとに**個別の**タグが生成されます（pushのたびに書き換えられるローリングタグはもうありません）。

バージョンを次のチャンネルに昇格させる場合（alpha→beta→release）は、他のブランチ昇格と同様にPRでブランチを前方にマージします。

`scripts/release.ps1` はCHANGELOGノートのプレビュー用（`-DryRun`）としてまだ存在しますが、タグ付け／push／`gh release create` のステップはActionに置き換えられており、保護されたブランチに対しては失敗します — `-DryRun` なしでは実行しないでください。

## トラブルシューティング

誤って公開されたリリースからの復旧（誤ったタグ／Releaseの削除）や、公開後に各デプロイ済みインスタンスで何が起こるか（適用前の自動バックアップ、ベストエフォートでの`composer install`）については、[`docs/releasing.md`](https://github.com/AudricSan/Kintai/blob/main/docs/releasing.md#if-something-goes-wrong) を参照してください。
