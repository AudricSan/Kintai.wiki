# Bundles

🌐 [English](../Bundles) · **Français** · [日本語](../ja/バンドル)

**Qui :** l'Owner. Le Core de Kintai couvre les shifts, les utilisateurs et les magasins, plus l'infrastructure (connexion, langues, notifications, réglages, tâches planifiées). Tout le reste — pointage, congés, échanges, rapports, messagerie… — est un **bundle** : un module optionnel avec son propre code, ses tables et ses écrans, installé et activé par instance. Voir le [catalogue](Catalogue-des-bundles).

## Marché, installation, activation

- **Catalogue de bundles** (**Paramètres › Bundles › Catalogue de bundles**) : liste les bundles installables d'après les registries que vous avez (onglet **Registries de bundles** : ajouter ou retirer une source). *Installer* télécharge la release GitHub étiquetée du bundle, la vérifie (le registre épingle le commit exact) et l'active. Kintai n'exécute jamais `git` pour cela : cela fonctionne sur un hébergement mutualisé. Les bundles officiels (maintenus par le projet Kintai) sont signalés ; tout autre est marqué **tiers**.
- **Onglet Bundles** (**Paramètres › Bundles**) : activez ou désactivez chaque bundle installé, par instance. Désactiver un bundle masque tout ce qu'il apporte — entrées de menu, widgets, notifications, et les données que le Core lisait par lui (sans `timeoff`, le planning n'avertit plus des congés) — mais ses tables et ses données restent en base.
- **Mises à jour** : le marché montre les versions plus récentes ; le canal de mise à jour (alpha / beta / main) décide lesquelles sont proposées. Un bundle déclare les versions du contrat dont il a besoin (`kintai_contract` dans `bundle.json`) et est refusé si le Core est plus ancien.

## Plan et licence

Sans licence, l'instance est sur la **formule gratuite** : **1 magasin actif, 15 employés actifs et 4 bundles actifs en même temps**. Une licence relève ces limites — chaque licence porte ses propres chiffres, une dimension qu'elle ne mentionne pas étant illimitée : saisissez la clé dans **Paramètres › Licence**, qui affiche aussi votre formule, sa date d'expiration et l'utilisation actuelle. La [tâche](Taches-planifiees) `license-check` la revalide régulièrement, avec un délai de grâce si le serveur de licences est injoignable. Les bundles choisis au-delà du plan pendant l'installation attendent une licence ([Assistant d'installation](Assistant-d-installation)).

## Permissions

Un bundle déclare ses propres permissions ; elles apparaissent dans [Rôles et permissions](Roles-et-permissions) dès qu'il est activé. Celles des bundles désactivés disparaissent de la matrice.

## Écrire le vôtre

Voir [Créer un bundle](Creer-un-bundle) et le [Contrat de bundle](Contrat-de-bundle).

---
Voir aussi : [Catalogue des bundles](Catalogue-des-bundles), [Sauvegardes et mises à jour](Sauvegardes-et-mises-a-jour)
