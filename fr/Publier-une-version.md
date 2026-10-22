# Publier une version

🌐 [English](../Releasing-a-Version) · **Français** · [日本語](../ja/リリースの作成手順)

**Qui :** les mainteneurs. Une release est publiée sur GitHub pour que chaque instance puisse la détecter et l'appliquer depuis **Paramètres › Mises à jour** ([Sauvegardes et mises à jour](Sauvegardes-et-mises-a-jour#mises-à-jour)).

## Comment les instances trouvent une release

`GithubUpdateService` lit la liste complète des Releases GitHub de `GITHUB_UPDATE_REPO`. Il applique l'archive que le workflow `Release` joint à la release choisie, `kintai-vX.Y.Z.zip` : le code du tag, plus `vendor/` (`composer install --no-dev`) et un `release-manifest.json` qui nomme le tag et son commit ; le fichier `SHA256SUMS` l'accompagne. Avant d'écrire quoi que ce soit, l'instance vérifie le SHA-256 de l'archive, puis que le manifeste correspond au tag et au commit que GitHub indique pour lui. Toute divergence, ou une release sans ces deux fichiers, est refusée. Ces contrôles détectent une archive altérée ou tronquée ; ils ne protègent pas contre un compte GitHub compromis.

Comme `vendor/` vient de l'archive vérifiée, une instance **n'exécute jamais Composer**.

## Canaux

Chaque instance suit un canal, choisi par l'Owner :

| Canal | Propose |
|---|---|
| **Release** | les releases publiées depuis `main`, non marquées prerelease |
| **Bêta** | les releases publiées depuis `main` ou `beta` |
| **Alpha** | toutes les releases |

Le canal d'une release vient de son `target_commitish` (branche source), pas du tag. L'instance choisit la version la plus élevée visible pour son canal. Seules comptent les **Releases GitHub** — pas les simples tags ni les commits.

## Branches

- **`develop`** — la branche d'intégration par défaut. Les branches de fonctionnalité et de correction y sont fusionnées par pull request ; cela ne publie **jamais** de release.
- **`alpha`**, **`beta`**, **`main`** — les canaux de release protégés (pull request et CI verte obligatoires, pas de push direct). Une fusion dans l'une d'elles lance `.github/workflows/release.yml`, qui tague et publie une release.

On promeut vers l'avant par de simples pull requests : `develop` → `alpha` → `beta` → `main`. Seules les trois dernières publient.

## Numéro de version : X.Y.Z, un chiffre par canal

La version est un simple `X.Y.Z`, sans suffixe. Chaque canal possède exactement un chiffre et remet à zéro ceux de sa droite :

| Publier sur | Effet | Exemple |
|---|---|---|
| `alpha` | Z + 1 | `0.3.0` → `0.3.1` |
| `beta` | Y + 1, Z = 0 | `0.3.4` → `0.4.0` |
| `main` | X + 1, Y = 0, Z = 0 | `0.4.2` → `1.0.0` |

Rien n'est incrémenté à la main. Le workflow prend le **tag `vX.Y.Z` le plus élevé**, applique la règle du canal publié et crée le tag et la release (marquée prerelease sur alpha et beta). Sans aucun tag, il part de `0.0.0`.

La version que rapporte le Core en cours d'exécution est le littéral de `config/app.php`. À chaque release, `scripts/set-release-version.php` y écrit la version calculée **dans le commit vers lequel pointe le tag** (jamais poussé sur une branche), pour que l'archive rapporte sa vraie version. Après une mise à jour automatique, `GithubUpdateService` réécrit le même champ avec le tag appliqué. Gardez-le en chaîne littérale simple : le script refuse de publier s'il ne peut pas le réécrire. Il n'y a ni variable `APP_VERSION` ni `version.json`.

## Publier

1. Sur votre branche de travail, ajoutez les changements dans `CHANGELOG.md` sous `## [Unreleased]`.
2. Ouvrez une pull request vers la branche du canal et fusionnez-la quand la CI est verte.
3. Le workflow trouve le tag le plus élevé, applique la règle, tague, extrait les notes de release de `CHANGELOG.md` (la section `[Unreleased]`, ou la section `[X.Y.Z]` de la nouvelle version si elle est vide) et crée la Release GitHub.

Après la publication, les Owners voient « Mise à jour disponible » ; avant d'appliquer, chaque instance fait une sauvegarde base + fichiers envoyés et un instantané du code.

## Si quelque chose tourne mal

- **Mauvaise release :** `gh release delete vX.Y.Z`, puis `git push --delete origin vX.Y.Z` et `git tag -d vX.Y.Z`. Les instances qui ont déjà fait la mise à jour ne sont pas rétablies : elles restaurent la sauvegarde faite juste avant.
- **Le workflow échoue :** généralement un `[Unreleased]` vide sans section pour la version calculée — le workflow refuse de publier sans notes. Ajoutez l'entrée et repoussez. Les notes qui dépassent la limite de taille de GitHub sont tronquées automatiquement, mais gardez `[Unreleased]` court et déplacez les entrées publiées sous une section datée.
- **Dépôt privé :** définissez `GITHUB_UPDATE_TOKEN` sur chaque instance.

## Releases des bundles

Chaque dépôt de bundle a ses propres branches protégées `alpha`, `beta` et `main` et son propre workflow de release, et l'installateur lit ses Releases GitHub ([Créer un bundle](Creer-un-bundle)). Consultez le README du dépôt du bundle pour la numérotation exacte qu'il utilise.

---
Voir aussi : [Contribuer](Contribuer), [Sauvegardes et mises à jour](Sauvegardes-et-mises-a-jour)
