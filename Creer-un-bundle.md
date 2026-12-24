# Créer un bundle

🌐 [English](Creating-a-Bundle) · **Français** · [日本語](バンドルを作成する)

Un **bundle** est un module qui ajoute une fonction à Kintai : une page, un widget du tableau de bord, une tâche planifiée. Il vit dans son propre dépôt GitHub et s’installe depuis l’administration de Kintai, sans modifier le code de Kintai.

Vous devez connaître PHP. Vous n’avez pas besoin de connaître Kintai.

## Démarrage rapide

Il vous faut PHP 8.3 ou plus, Composer et Git. Installez une copie de développement de Kintai avec des données de démonstration. Le mot de passe doit avoir au moins 8 caractères :

```bash
git clone -b develop https://github.com/AudricSan/Kintai.git
cd Kintai
composer install
php scripts/provision.php --admin-email=vous@example.com --admin-password="choisissez-en-un-long" --app-url=http://127.0.0.1:8000 --locale=fr --seed
php -S 127.0.0.1:8000 -t public
```

`-b develop` est important : la branche par défaut est plus ancienne et n’a pas les outils pour les bundles.

Dans un second terminal, depuis le même dossier, créez un bundle et installez-le dans votre Kintai :

```bash
php scripts/new-bundle.php my-feature --name="Ma fonction" --dir=.. --author=votre-login-github
php scripts/dev-bundle.php ../kintai-bundle-my-feature --watch
```

Connectez-vous sur <http://127.0.0.1:8000> : « Ma fonction » est dans le menu. Modifiez `Views/index.php` dans votre bundle et rechargez la page.

## Où aller ensuite

| Vous voulez | Lisez |
|---|---|
| Construire un bundle complet, étape par étape | [Votre premier bundle](Votre-premier-bundle) |
| Savoir à quoi sert chaque fichier | [Structure d’un bundle](Structure-d-un-bundle) |
| Ajouter une entrée de menu, un widget, une notification, une tâche planifiée… | [Points d’extension des bundles](Points-d-extension-des-bundles) |
| Créer une table, charger du CSS, traduire | [Données et vues d’un bundle](Donnees-et-vues-d-un-bundle) |
| Protéger une page et la limiter aux magasins d’un gérant | [Sécurité d’un bundle](Securite-d-un-bundle) |
| Tester, ou comprendre pourquoi ça ne marche pas | [Tester un bundle](Tester-un-bundle) |
| Permettre à d’autres de l’installer | [Publier un bundle](Publier-un-bundle) |
| Voir ce qu’apporte chaque version du contrat | [Contrat de bundle](Contrat-de-bundle) |

Le [bundle d’exemple](https://github.com/AudricSan/Kintai/tree/develop/examples/kintai-bundle-coffee-fund) montre tout cela dans un petit projet complet. Les tests de Kintai l’exécutent : il correspond donc toujours au code actuel.

## Les quatre règles

1. **N’utilisez que les classes `kintai\Contract\…` et les vôtres.** Tout le reste de Kintai peut changer sans prévenir.
2. **Protégez chaque route** avec les deux middlewares et une permission. Sans eux, la page est refusée à tout le monde, ou ouverte à tous si elle ne déclare aucune permission.
3. **Aucun script ni style en ligne dans les vues.** Le navigateur les bloque sans aucun message.
4. **Préfixez vos clés de traduction et vos tables** avec le nom de votre bundle, et traduisez en anglais, français et japonais.

Le fichier généré `tests/ContractTest.php` vérifie les règles 1 et 2 et les traductions. Le workflow GitHub généré vérifie la règle 3.

---
Voir aussi : [Architecture technique](Architecture-technique), [Contrat de bundle](Contrat-de-bundle)
