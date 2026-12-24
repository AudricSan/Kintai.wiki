# Publishing a Bundle

🌐 **English** · [Français](Publier-un-bundle) · [日本語](バンドルの公開)

**Who:** bundle authors. How to publish a version and let other Kintai instances install it.

## Publish a version

The generated workflow, `.github/workflows/release.yml`, publishes for you:

1. Change the version in `bundle.json` **and** in `getVersion()` of your entry class. `ContractTest` fails if they differ.
2. In `CHANGELOG.md`, rename `## [Unreleased]` to `## [X.Y.Z]`. This text becomes the release notes.
3. Merge into `main`. The workflow creates the `vX.Y.Z` tag and its GitHub Release. If that version already exists, it does nothing.

There is nothing to build or attach: Kintai downloads the archive that GitHub makes from the tag.

## Make it installable: your registry

A **registry** is nothing more than a static `registry.json` file served over plain HTTPS (a GitHub repo's `raw.githubusercontent.com` URL works well, and is how the official one is served) — Kintai never clones it either, just fetches it with a GET (`BundleRegistryClient`).

```json
{
    "schema_version": 2,
    "name": "My registry",
    "bundles": [
        {
            "slug": "your-bundle",
            "name": "Your Bundle",
            "description": "...",
            "repository_url": "https://github.com/you/your-bundle",
            "versions": {
                "release": ["1.0.0"],
                "beta": ["1.1.0", "1.0.0"],
                "alpha": ["1.1.0", "1.0.0"]
            }
        }
    ]
}
```

- `schema_version` — Kintai currently understands `1` and `2`; an instance that doesn't understand a newer schema rejects the listing cleanly (with a log entry) instead of misinterpreting it.
- `repository_url` must be a plain `https://github.com/{owner}/{repo}` — the installer derives the GitHub API release-lookup URL from it.
- `versions` (schema 2) is keyed by update channel — `release` (only non-prerelease releases published from `main`), `beta` (`main` or `beta`, excludes `alpha`), `alpha` (everything) — each a list of installable versions, newest first. This mirrors the channel an Owner picks once for every installed bundle on `/admin/bundles/market` (`AppSettingsService::bundleUpdateChannel()`, independent of the Core's own `/admin/update` channel): whichever list matches that channel is what the catalog UI offers as "latest" and what a plain update installs. **Schema 1** (`versions` as a flat array, no channel key) is still accepted for backward compatibility — Kintai then offers that same flat list on every channel, since there's no way to tell which release came from which branch. The official registry computes schema 2's three lists automatically from each bundle's actual GitHub Releases (`target_commitish`/`prerelease`, same rule as Kintai's own release channels) — see [`AudricSan/KintaiBundle`](https://github.com/AudricSan/KintaiBundle)'s `scripts/sync-versions.js`, which runs hourly and opens a PR whenever a new release changes any bundle's version lists; you don't hand-edit `versions` yourself.
- `bundle.json` inside your repository remains the actual source of truth for compatibility (`kintai_contract`) and everything else read at install time — `versions` here is only ever a hint for the catalog UI about what's installable and on which channel.
- `commits` (optional, added to schema 2 without a version bump — older Kintai versions ignore it) maps each version to the full 40-character sha of the commit its tag points to, e.g. `"commits": {"1.0.2": "7f99e084…"}`. When present, Kintai checks the downloaded archive against it **before extracting anything** (a GitHub zipball carries its commit in the ZIP comment and in the name of its root folder) and refuses the install on a mismatch, so a tag moved to another commit (compromised repository or account) can't slip a different code base past the registry. The official registry fills it in automatically: the same hourly `sync-versions.js` run pins each new release's commit, never rewrites an existing pin, and fails loudly if a tag has moved — the pin only reaches `main` through the pull request a maintainer reviews. Kintai reads the expected commit from the registry server-side (never from the request), and refuses to install if the registry can't be reached to check it. A registry that doesn't publish `commits` keeps working as before (a warning is logged). This is not a signature: it relies on GitHub generating the archive and on HTTPS, and the registry itself remains the trust anchor. If you maintain your own registry, `sync-versions.js` from `AudricSan/KintaiBundle` can be reused as is.

**Host your own registry:** put your `registry.json` anywhere reachable over HTTPS. Anyone can then add its URL in `/admin/bundles/registries` and install your bundle. You need nobody's approval.

## Official vs. third-party

`config/official-bundles.php`, inside Kintai's own repository, is the **only** source of truth for which slugs are maintained by the Kintai project itself — a bundle can't self-declare as official, whichever registry lists it. Anything else is flagged "third-party" in the catalog UI, and installing or updating it requires an explicit `confirm_third_party` checkbox, enforced server-side (not just hidden by JavaScript) — expect your users to see a warning, and design your bundle assuming they'll read it before proceeding.

## Known limitations (as of this writing)

- **One process, one Composer autoloader.** There's no per-bundle `composer.json` or dependency isolation — your bundle runs in the same PHP process and namespace tree as Kintai's own `kintai\` root. Depend only on the `kintai\Contract\…` names listed in [Bundle Structure](Bundle-Structure): they are the only Core classes guaranteed across Kintai versions.
- **`requires_bundles` isn't enforced yet.** Declaring a dependency on another bundle's slug/version is accepted and stored, but nothing currently blocks installation if it's missing or too old — treat it as documentation for now, not a guarantee.
- **No uninstall flow for business data.** `/admin/bundles/market` can install, update, and uninstall a bundle's files/manifest entry/migration tracking rows — but the tables your migrations created (and their data) are never dropped or touched on uninstall. Cleaning those up, if desired, is a manual DB operation for now.
- **Inline scripts and event handlers don't work.** From Kintai Core 0.3.0 the Content-Security-Policy has no `'unsafe-inline'` for scripts: a bundle view with `onclick=`/`onchange=`/`onsubmit=`/`oninput=`, a `javascript:` link or a nonce-less `<script>` is silently blocked by the browser. Since contract 1.22 the same goes for styles: a `style="…"` attribute or a nonce-less `<style>` is ignored (use `style_class()`). See [Content Security Policy](Bundle-Security).
- **GitHub only.** `repository_url` must point at a GitHub repository — no GitLab, no self-hosted Git server, no non-Git archive source.

---
See also: [Testing a Bundle](Testing-a-Bundle), [Bundle Structure](Bundle-Structure)
