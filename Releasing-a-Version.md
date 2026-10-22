# Releasing a Version

🌐 **English** · [Français](fr/Publier-une-version) · [日本語](ja/リリースの作成手順)

**Who:** maintainers. A release is published on GitHub so that every instance can detect and apply it from **Settings › Updates** ([Backups and Updates](Backups-and-Updates#updates)).

## How instances find a release

`GithubUpdateService` reads the full list of GitHub Releases of `GITHUB_UPDATE_REPO`. It applies the archive the `Release` workflow attaches to the chosen release, `kintai-vX.Y.Z.zip`: the tag's code, plus `vendor/` (`composer install --no-dev`) and a `release-manifest.json` that names the tag and its commit; the `SHA256SUMS` file comes with it. Before writing anything the instance checks the archive's SHA-256, then that the manifest matches the tag and the commit GitHub reports for it. Any mismatch, or a release without those two files, is refused. These checks catch an altered or truncated archive; they do not protect against a compromised GitHub account.

Because `vendor/` comes from the verified archive, an instance **never runs Composer**.

## Channels

Each instance follows one channel, chosen by the Owner:

| Channel | Offers |
|---|---|
| **Release** | releases published from `main`, not marked prerelease |
| **Beta** | releases published from `main` or `beta` |
| **Alpha** | every release |

The channel of a release comes from its `target_commitish` (source branch), not from the tag. The instance picks the highest version visible to its channel. Only **GitHub Releases** count — not bare tags or commits.

## Branches

- **`develop`** — the default integration branch. Feature and fix branches merge here by pull request; this **never** publishes a release.
- **`alpha`**, **`beta`**, **`main`** — protected release channels (pull request and green CI required, no direct push). A merge into any of them starts `.github/workflows/release.yml`, which tags and publishes a release.

Promote forward with ordinary pull requests: `develop` → `alpha` → `beta` → `main`. Only the last three publish.

## Version number: X.Y.Z, one digit per channel

The version is a plain `X.Y.Z`, no suffix. Each channel owns exactly one digit and resets those to its right:

| Publishing on | Effect | Example |
|---|---|---|
| `alpha` | Z + 1 | `0.3.0` → `0.3.1` |
| `beta` | Y + 1, Z = 0 | `0.3.4` → `0.4.0` |
| `main` | X + 1, Y = 0, Z = 0 | `0.4.2` → `1.0.0` |

Nothing is bumped by hand. The workflow takes the **highest existing `vX.Y.Z` tag**, applies the rule of the channel being published and creates the tag and the release (marked prerelease on alpha and beta). With no tag it starts from `0.0.0`.

The version the running Core reports is the literal in `config/app.php`. On each release, `scripts/set-release-version.php` writes the computed version there **in the commit the tag points to** (never pushed to a branch), so the archive reports its real version. After a self-update, `GithubUpdateService` rewrites the same field with the applied tag. Keep it a plain string literal: the script refuses to publish if it cannot rewrite it. There is no `APP_VERSION` variable and no `version.json`.

## Publishing

1. On your working branch, add the changes to `CHANGELOG.md` under `## [Unreleased]`.
2. Open a pull request into the channel branch and merge it when CI is green.
3. The workflow finds the highest tag, applies the rule, tags, extracts the release notes from `CHANGELOG.md` (the `[Unreleased]` section, or the `[X.Y.Z]` section of the new version if it is empty) and creates the GitHub Release.

After publishing, owners see "Update available"; before applying, each instance makes a database + uploads backup and a code snapshot.

## If something goes wrong

- **Bad release:** `gh release delete vX.Y.Z`, then `git push --delete origin vX.Y.Z` and `git tag -d vX.Y.Z`. Instances that already updated are not rolled back: they restore the backup made just before.
- **The workflow fails:** usually an empty `[Unreleased]` with no section for the computed version — the workflow refuses to publish without notes. Add the entry and push again. Notes over GitHub's size limit are truncated automatically, but keep `[Unreleased]` short and move published entries under a dated section.
- **Private repository:** set `GITHUB_UPDATE_TOKEN` on each instance.

## Bundle releases

Each bundle repository has its own protected `alpha`, `beta` and `main` branches and its own release workflow, and the installer reads its GitHub releases ([Creating a Bundle](Creating-a-Bundle)). Check the README of the bundle's repository for the exact numbering it uses.

---
See also: [Contributing](Contributing), [Backups and Updates](Backups-and-Updates)
