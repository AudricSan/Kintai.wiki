# Bundles

🌐 [English](../Bundles) · **Français** · [日本語](../ja/Bundles)

**Qui :** l'Owner. Le Core de Kintai couvre les shifts, les utilisateurs et les magasins, plus l'infrastructure (connexion, langues, notifications, réglages, tâches planifiées). Tout le reste — pointage, congés, échanges, rapports, messagerie… — est un **bundle** : un module optionnel avec son propre code, ses tables et ses écrans, installé et activé par instance. Voir le [catalogue](Bundles-Catalog).

## Marché, installation, activation

- **Marché des bundles** (`/admin/bundles/market`) : liste les bundles installables d'après un registre. *Installer* télécharge la release GitHub étiquetée du bundle, la vérifie (le registre épingle le commit exact) et l'active. Kintai n'exécute jamais `git` pour cela : cela fonctionne sur un hébergement mutualisé. Les bundles officiels (maintenus par le projet Kintai) sont signalés ; tout autre est marqué **tiers**.
- **Page Bundles** (`/admin/bundles`) : activez ou désactivez chaque bundle installé, par instance. Désactiver un bundle masque tout ce qu'il apporte — entrées de menu, widgets, notifications, et les données que le Core lisait par lui (sans `timeoff`, le planning n'avertit plus des congés) — mais ses tables et ses données restent en base.
- **Mises à jour** : le marché montre les versions plus récentes ; le canal de mise à jour (alpha / beta / main) décide lesquelles sont proposées. Un bundle déclare les versions du contrat dont il a besoin (`kintai_contract` dans `bundle.json`) et est refusé si le Core est plus ancien.

## Plan et licence

Le **plan gratuit autorise 4 bundles actifs**. Une licence (saisie sur `/admin/license`, revalidée par la tâche `license-check`, 14 jours de grâce si le serveur est injoignable) lève la limite. Les bundles choisis au-delà du plan pendant l'installation attendent une licence ([Assistant d'installation](Setup-Wizard)).

## Permissions

Un bundle déclare ses propres permissions ; elles apparaissent dans [Rôles et permissions](Roles-and-Permissions) dès qu'il est activé. Celles des bundles désactivés disparaissent de la matrice.

## Écrire le vôtre

Voir [Créer un bundle](Creating-a-Bundle) et le [Contrat de bundle](Bundle-Contract).

---
Voir aussi : [Catalogue des bundles](Bundles-Catalog), [Sauvegardes et mises à jour](Backups-and-Updates)
