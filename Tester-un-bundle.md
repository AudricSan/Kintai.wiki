# Tester un bundle

🌐 [English](Testing-a-Bundle) · **Français** · [日本語](バンドルのテスト)

**Pour qui :** les auteurs de bundles. Comment faire tourner votre bundle dans un vrai Kintai, le tester, et trouver pourquoi il ne marche pas.

## L’essayer dans Kintai : `dev-bundle.php`

Lancez ces commandes depuis le dossier de Kintai, avec le chemin de votre bundle :

| Commande | Effet |
|---|---|
| `php scripts/dev-bundle.php ../kintai-bundle-my-feature` | Installe ou met à jour le bundle, puis l’active |
| `… --watch` | Recommence à chaque fichier enregistré |
| `… --fresh` | Supprime d’abord les tables du bundle **et leurs données**, puis les recrée |

La commande copie votre dossier dans `storage/bundles/` avec le même installateur que le catalogue : le manifeste est vérifié, les migrations s’exécutent et, à la première installation, le rôle Gérant reçoit vos permissions. Modifiez toujours votre dossier, jamais la copie.

**Migrations.** Une migration ne s’exécute qu’une fois. `--watch` se met donc en pause quand un fichier de `database/migrations` change, pour ne pas exécuter une migration à moitié écrite. Quand elle est prête, arrêtez avec Ctrl+C et relancez. Si la migration modifiée avait déjà été exécutée, ajoutez `--fresh`.

**Nouvelles permissions.** Elles ne sont accordées aux gérants qu’à la première installation. Après en avoir ajouté une, cochez-la dans la page **Rôles**, ou testez en tant qu’Owner.

## Lancer les tests

Depuis le dossier de votre bundle :

```bash
php ../Kintai/vendor/bin/phpunit
```

Vos tests utilisent les vraies classes de Kintai, pas des copies, et le PHPUnit de Kintai : le bundle n’a rien à installer. `tests/bootstrap.php` cherche Kintai dans la variable d’environnement `KINTAI_PATH`, puis dans le fichier `.kintai-path` écrit par le générateur, puis dans un dossier `Kintai` voisin.

`tests/ContractTest.php` est généré pour vous. Il vérifie que :

- le manifeste est valide et correspond à votre classe d’entrée ;
- vous n’utilisez que les classes et fonctions du contrat ;
- chaque route est protégée ;
- vos clés de traduction existent dans les trois langues, avec votre préfixe.

Une route volontairement accessible sans connexion doit être citée par son nom : `RouteProtectionChecker::violations($file, ['my_feature.public'])`.

Pour vos propres tests, partez de ceux de l’exemple : [un dépôt de données sur une base en mémoire](https://github.com/AudricSan/Kintai/blob/develop/examples/kintai-bundle-coffee-fund/tests/Repositories/DatabaseContributionRepositoryTest.php) et [un contrôleur](https://github.com/AudricSan/Kintai/blob/develop/examples/kintai-bundle-coffee-fund/tests/Controllers/CoffeeFundControllerTest.php).

Sur GitHub, le fichier généré `.github/workflows/tests.yml` lance ces tests à chaque envoi sur `main` et à chaque pull request. Il cherche aussi les scripts et styles en ligne dans vos vues.

## Ça ne marche pas

| Ce que vous voyez | Cause probable |
|---|---|
| Le bundle n’est pas dans le menu | Il n’est pas activé dans `/admin/bundles`, ou votre compte n’a pas la permission de la route de l’entrée |
| « the plan's bundle limit is reached » | Le plan gratuit permet 4 bundles actifs. Mettez `LICENSE_BYPASS=true` dans votre `.env` de développement |
| `/admin/bundles` le dit incompatible | `kintai_contract` dans `bundle.json` demande un contrat plus récent que celui de votre Kintai |
| Un bouton ne fait rien, sans erreur | Un `onclick` bloqué par le navigateur : voir [Sécurité d’un bundle](Securite-d-un-bundle) |
| Des couleurs ou des largeurs sont ignorées | Un attribut `style="…"` : utilisez votre fichier CSS ou `style_class()` |
| L’envoi du formulaire ramène à la page de connexion (« session expirée ») | Il manque `csrf_field()` dans le formulaire |
| Une traduction affiche sa clé | La clé manque dans `lang/`. `ContractTest` liste les clés absentes |
| Un gérant ne voit aucun magasin, ou les voit tous | `managed_store_ids` est mal lu : voir [Sécurité d’un bundle](Securite-d-un-bundle) |
| Erreur 500 | Lisez `storage/logs/error.log` dans le dossier de Kintai |

Si votre bundle empêche Kintai de démarrer, corrigez le fichier et relancez `dev-bundle.php` : la commande ne charge pas la copie cassée.

---
Voir aussi : [Sécurité d’un bundle](Securite-d-un-bundle), [Dépannage](Depannage)
