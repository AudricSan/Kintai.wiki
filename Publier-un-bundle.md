# Publier un bundle

🌐 [English](Publishing-a-Bundle) · **Français** · [日本語](バンドルの公開)

**Pour qui :** les auteurs de bundles. Comment publier une version et permettre à d’autres instances de Kintai de l’installer.

## Publier une version

Le workflow généré, `.github/workflows/release.yml`, publie pour vous :

1. Changez la version dans `bundle.json` **et** dans `getVersion()` de votre classe d’entrée. `ContractTest` échoue si elles diffèrent.
2. Dans `CHANGELOG.md`, renommez `## [Unreleased]` en `## [X.Y.Z]`. Ce texte devient la note de version.
3. Fusionnez dans `main`. Le workflow crée l’étiquette `vX.Y.Z` et sa Release GitHub. Si cette version existe déjà, il ne fait rien.

Il n’y a rien à construire ni à joindre : Kintai télécharge l’archive que GitHub crée à partir de l’étiquette.

## Le rendre installable : votre registre

Un **registre** n'est rien de plus qu'un fichier statique `registry.json` servi en HTTPS simple (l'URL `raw.githubusercontent.com` d'un dépôt GitHub convient très bien, c'est ainsi qu'est servi le registre officiel) — Kintai ne le clone pas non plus, il le récupère simplement par un GET (`BundleRegistryClient`).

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

- `schema_version` — Kintai comprend actuellement `1` et `2` ; une instance qui ne comprend pas un schéma plus récent rejette proprement la liste (avec une entrée de journal) au lieu de la mal interpréter.
- `repository_url` doit être un simple `https://github.com/{owner}/{repo}` — l'installeur en déduit l'URL de recherche de release de l'API GitHub.
- `versions` (schéma 2) est indexé par canal de mise à jour — `release` (seulement les releases non préliminaires publiées depuis `main`), `beta` (`main` ou `beta`, sans `alpha`), `alpha` (tout) — chacun une liste de versions installables, de la plus récente à la plus ancienne. Cela reflète le canal que l'Owner choisit une fois pour tous les bundles installés sur `/admin/bundles/market` (`AppSettingsService::bundleUpdateChannel()`, indépendant du canal `/admin/update` du Core) : la liste qui correspond à ce canal est ce que le catalogue propose comme « dernière version » et ce qu'installe une simple mise à jour. Le **schéma 1** (`versions` comme tableau plat, sans clé de canal) reste accepté pour la compatibilité — Kintai propose alors cette même liste sur tous les canaux, faute de pouvoir savoir de quelle branche vient chaque release. Le registre officiel calcule automatiquement les trois listes du schéma 2 à partir des vraies Releases GitHub de chaque bundle (`target_commitish`/`prerelease`, même règle que les canaux de release de Kintai) — voir `scripts/sync-versions.js` de [`AudricSan/KintaiBundle`](https://github.com/AudricSan/KintaiBundle), qui s'exécute toutes les heures et ouvre une PR dès qu'une nouvelle release change les listes de versions d'un bundle ; vous n'éditez pas `versions` à la main.
- Le `bundle.json` de votre dépôt reste la véritable source de vérité pour la compatibilité (`kintai_contract`) et tout ce qui est lu à l'installation — `versions` ici n'est qu'une indication pour le catalogue sur ce qui est installable et sur quel canal.
- `commits` (facultatif, ajouté au schéma 2 sans changement de version — les anciennes versions de Kintai l'ignorent) associe chaque version au sha complet de 40 caractères du commit pointé par son étiquette, par ex. `"commits": {"1.0.2": "7f99e084…"}`. Quand il est présent, Kintai vérifie l'archive téléchargée par rapport à lui **avant toute extraction** (un zipball GitHub porte son commit dans le commentaire ZIP et dans le nom de son dossier racine) et refuse l'installation en cas d'écart, si bien qu'une étiquette déplacée vers un autre commit (dépôt ou compte compromis) ne peut pas faire passer un autre code derrière le registre. Le registre officiel le remplit automatiquement : la même exécution horaire de `sync-versions.js` épingle le commit de chaque nouvelle release, ne réécrit jamais une épingle existante et échoue bruyamment si une étiquette a bougé — l'épingle n'atteint `main` que par la pull request qu'un mainteneur relit. Kintai lit le commit attendu dans le registre côté serveur (jamais dans la requête) et refuse d'installer si le registre est injoignable pour le vérifier. Un registre qui ne publie pas `commits` continue de fonctionner comme avant (un avertissement est journalisé). Ce n'est pas une signature : cela repose sur la génération de l'archive par GitHub et sur HTTPS, et le registre lui-même reste l'ancre de confiance. Si vous maintenez votre propre registre, `sync-versions.js` d'`AudricSan/KintaiBundle` peut être réutilisé tel quel.

**Hébergez votre propre registre :** placez votre `registry.json` à n’importe quelle adresse accessible en HTTPS. Chacun peut alors ajouter son URL dans `/admin/bundles/registries` et installer votre bundle. Vous n’avez besoin de l’accord de personne.

## Officiel ou tiers

`config/official-bundles.php`, dans le dépôt de Kintai lui-même, est la **seule** source de vérité sur les slugs maintenus par le projet Kintai — un bundle ne peut pas se déclarer officiel lui-même, quel que soit le registre qui le liste. Tout le reste est marqué « tiers » dans le catalogue, et l'installer ou le mettre à jour exige de cocher explicitement `confirm_third_party`, vérifié côté serveur (pas seulement masqué en JavaScript) — attendez-vous à ce que vos utilisateurs voient un avertissement, et concevez votre bundle en supposant qu'ils le liront avant de continuer.

## Limites connues (à la date de rédaction)

- **Un processus, un autoloader Composer.** Il n'y a ni `composer.json` par bundle ni isolation des dépendances — votre bundle s'exécute dans le même processus PHP et la même arborescence d'espaces de noms que la racine `kintai\` de Kintai. Ne dépendez que des noms `kintai\Contract\…` listés dans [Structure d’un bundle](Structure-d-un-bundle) : ce sont les seules classes du Core garanties d'une version de Kintai à l'autre.
- **`requires_bundles` n'est pas encore appliqué.** Une dépendance déclarée envers le slug ou la version d'un autre bundle est acceptée et enregistrée, mais rien ne bloque aujourd'hui l'installation si elle manque ou est trop ancienne — considérez-la comme de la documentation pour l'instant, pas comme une garantie.
- **Pas de désinstallation des données métier.** `/admin/bundles/market` sait installer, mettre à jour et désinstaller les fichiers d'un bundle, son entrée de manifeste et ses lignes de suivi de migrations — mais les tables créées par vos migrations (et leurs données) ne sont jamais supprimées ni touchées à la désinstallation. Les nettoyer, si besoin, est pour l'instant une opération manuelle en base.
- **Les scripts et gestionnaires d'événements en ligne ne fonctionnent pas.** Depuis Kintai Core 0.3.0, la Content-Security-Policy n'a pas de `'unsafe-inline'` pour les scripts : une vue de bundle avec `onclick=`/`onchange=`/`onsubmit=`/`oninput=`, un lien `javascript:` ou un `<script>` sans nonce est bloqué sans bruit par le navigateur. Depuis le contrat 1.22, même chose pour les styles : un attribut `style="…"` ou un `<style>` sans nonce est ignoré (utiliser `style_class()`). Voir [Content Security Policy](Securite-d-un-bundle).
- **GitHub uniquement.** `repository_url` doit pointer vers un dépôt GitHub — ni GitLab, ni serveur Git auto-hébergé, ni archive hors Git.

---
Voir aussi : [Tester un bundle](Tester-un-bundle), [Structure d’un bundle](Structure-d-un-bundle)
