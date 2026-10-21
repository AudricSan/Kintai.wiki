# Publier une version

🌐 [English](../Releasing-a-Version) · **Français** · [日本語](../ja/Releasing-a-Version)

> Source de vérité : [`docs/releasing.md`](https://github.com/AudricSan/Kintai/blob/main/docs/releasing.md) dans le dépôt (aussi traduit en [FR](https://github.com/AudricSan/Kintai/blob/main/docs/i18n/releasing.fr.md)/[JA](https://github.com/AudricSan/Kintai/blob/main/docs/i18n/releasing.ja.md)) — ce fichier est la version la plus détaillée et canonique ; cette page est un résumé.

Les instances déployées détectent et appliquent automatiquement les nouvelles versions depuis `/admin/update` (voir [Sauvegardes et mises à jour](Backups-and-Updates)), via `GithubUpdateService`.

## Principe

- `GithubUpdateService::checkLatestRelease()` interroge `GET /repos/{GITHUB_UPDATE_REPO}/releases` (la liste complète, pas seulement la dernière) et télécharge l'archive `zipball_url` générée automatiquement pour le tag de la release sélectionnée. Rien à construire ni uploader manuellement — une Release GitHub suffit.
- Chaque instance suit l'un des trois **canaux de mise à jour**, choisi par l'Owner sur `/admin/update` : **Release** (depuis `main`, non marquée prerelease), **Beta** (depuis `main` ou `beta`), **Alpha** (n'importe quel canal). Le canal d'une release est lu depuis son `target_commitish` (branche source) — pas depuis le texte du tag.
- `alpha`, `beta`, et `main` sont des **branches protégées** : publier exige une PR + CI verte, pas de push direct.
- Seules les **Releases GitHub** comptent (pas les tags seuls, pas les commits). Pas de préfixe `v` dans les fichiers de config (seulement sur le tag Git).

## Schéma de version : `X.Y.Z-<lettre semaine><sous-version>`

Compteurs indépendants et cumulatifs **par canal**, pas le semver classique MAJEUR.MINEUR.CORRECTIF :

- **X** — releases stables publiées sur `main`.
- **Y** — releases beta publiées sur `beta`.
- **Z** — releases alpha publiées sur `alpha`.

Chacun bumpé **à la main**, `+1`, uniquement sur le canal que vous publiez. Une prerelease (alpha/beta) reçoit un suffixe `-<lettre semaine><sous-version>` auto-calculé : la lettre est la semaine ISO courante (base26 bijective, `a`=semaine 1 … `z`=semaine 26, `aa`=semaine 27…), la sous-version repart à 1 à chaque nouvelle semaine ISO et s'incrémente à chaque publication alpha/beta de la semaine (les deux canaux confondus). Une release stable sur `main` n'a pas de suffixe.

## Publier une nouvelle version

1. Sur une branche de travail : renommez `## [Unreleased]` en une section datée `## [X.Y.Z] - date` dans `CHANGELOG.md` (ajoutez une nouvelle section `## [Unreleased]` vide au-dessus), bumpez `composer.json` + `APP_VERSION` de `.env` (et `.env.example`) — en incrémentant **uniquement** le compteur du canal ciblé.
2. Ouvrez une PR vers `alpha`, `beta`, ou `main`. Fusionnez une fois la CI verte (exigé par la protection de branche).
3. `.github/workflows/release.yml` s'exécute sur le push résultant : calcule le tag (avec le suffixe lettre-semaine/sous-version sur alpha/beta), extrait les notes de version depuis `CHANGELOG.md`, et crée le tag Git + la Release GitHub — rien d'autre à faire manuellement. Chaque publication alpha/beta produit un tag **distinct** (plus de tag glissant réécrit à chaque push).

Pour promouvoir une version vers le canal suivant (alpha → beta → release), fusionnez la branche en avant via PR, comme toute autre promotion de branche.

`scripts/release.ps1` existe encore pour prévisualiser les notes du CHANGELOG (`-DryRun`), mais ses étapes tag/push/`gh release create` sont remplacées par l'Action et échoueront contre une branche protégée — ne le lancez plus sans `-DryRun`.

## Dépannage

Voir [`docs/releasing.md`](https://github.com/AudricSan/Kintai/blob/main/docs/releasing.md#if-something-goes-wrong) pour récupérer d'une release publiée par erreur (suppression d'un tag/Release erroné) et ce qui se passe sur chaque instance déployée après publication (backup automatique avant application, `composer install` en best-effort).
