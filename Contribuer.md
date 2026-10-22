# Contribuer

🌐 [English](Contributing) · **Français** · [日本語](コントリビュート)

Merci de votre aide. Kintai est sous licence **AGPL-3.0** ; en contribuant, vous acceptez que votre contribution soit publiée sous les mêmes termes. La version courte se trouve dans [`CONTRIBUTING.md`](https://github.com/AudricSan/Kintai/blob/main/CONTRIBUTING.md) ; cette page est le guide complet.

## Signaler et proposer

- **Bug** — ouvrez une issue avec le modèle *Bug Report* : version de PHP et système, étapes pour reproduire, comportement attendu et observé, lignes utiles de `storage/logs/`.
- **Idée** — ouvrez une issue avec le modèle *Feature Request* et expliquez le besoin. Voir la [Vision produit](Vision-produit) pour ce qui entre dans le projet.
- **Vulnérabilité** — jamais dans une issue publique ; suivez [SECURITY.md](https://github.com/AudricSan/Kintai/blob/main/SECURITY.md).

## Envoyer un changement

1. Forkez le dépôt et créez une branche **pour un seul objectif** (`feat/…`, `fix/…`, `docs/…`).
2. Faites le changement en suivant les conventions ci-dessous.
3. Lancez `./vendor/bin/phpunit` (et l'analyse statique si possible).
4. Ouvrez une pull request vers **`develop`**. La fusionner n'y publie rien. `main`, `alpha` et `beta` sont des canaux de release mis à jour uniquement en promouvant `develop` vers l'avant — voir [Publier une version](Publier-une-version).
5. Ajoutez une ligne sous `## [Unreleased]` dans `CHANGELOG.md`.

Installation locale :

```bash
composer install
php -S 127.0.0.1:8000 -t public     # puis ouvrez /install.php la première fois
./vendor/bin/phpunit
```

## Conventions de code

- PHP 8.3, `declare(strict_types=1)` dans chaque fichier ; la racine d'espace de noms `kintai\` correspond à `src/` (PSR-4).
- Contrôleurs : `final class`, injection par constructeur, `method(Request $request): Response`. Les paramètres de route se lisent avec `$request->param('nom')`, jamais comme arguments de méthode.
- La persistance passe uniquement par des interfaces de repository liées dans `RepositoryServiceProvider` ; jamais un modèle depuis un contrôleur ou un service ([Stratégie base de données](Strategie-base-de-donnees)).
- Les erreurs HTTP utilisent la hiérarchie d'exceptions de `src/Core/Exceptions/`.
- Nouvelles tables : une migration dans `database/migrations/php/` qui fonctionne sur SQLite **et** MySQL. SQLite ici ne fait pas de suppression en cascade — supprimez les enfants explicitement.
- Les commentaires dans le code sont écrits en français ; les messages de commit, pull requests et la documentation en anglais.
- Aucun framework au-delà de `illuminate/database`.
- **Vues :** jamais de `style="…"` en ligne (étendez un module CSS sous `public/assets/css/src/`) ; pas de gestionnaire d'événement en ligne, pas de lien `javascript:`, pas de `<script>` sans nonce — voir [Vue d'ensemble sécurité](Vue-d-ensemble-securite#protections-du-navigateur).
- Les **filtres** s'appliquent instantanément : pas de bouton « Filtrer » ; les champs texte envoient après un court délai, les listes et les dates au changement.
- Les cartes côte à côte utilisent une grille CSS fixe aux éléments étirés pour garder la même hauteur.

## Tests

Chaque fonctionnalité nouvelle ou modifiée vient avec des tests PHPUnit sous `tests/Unit/` (et `tests/Integration/` quand c'est pertinent). La CI lance aussi le lint, l'analyse statique (PHPStan) et deux tests de fumée d'installation neuve : l'installateur web réel sur une base SQLite vide, puis une connexion ; et la même chose pour `scripts/provision.php`. Ces tests de fumée écrivent dans le dossier du projet, donc ils refusent de s'exécuter hors CI ou là où une installation existe — ne les essayez que dans un clone jetable.

## Traductions et documentation

Les textes de l'interface sont dans `lang/{fr,en,ja}.json` ; `php scripts/check-translations.php` signale les clés manquantes ou périmées (non bloquant). Le wiki existe en anglais (référence), en français et en japonais ; `php scripts/check-wiki.php` vérifie que chaque page de la barre latérale existe dans les trois langues, que chacune a sa ligne de langue et que les liens internes se résolvent.

## Écrire un bundle

Voir [Créer un bundle](Creer-un-bundle) et le [Contrat de bundle](Contrat-de-bundle).

---
Voir aussi : [Architecture](Architecture-technique), [Installation](Installer-Kintai), [Publier une version](Publier-une-version)
