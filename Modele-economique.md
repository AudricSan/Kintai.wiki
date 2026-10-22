# Modèle économique

🌐 [English](Business-Model) · **Français** · [日本語](ビジネスモデル)

## Open core, service payant

L'intégralité du code de Kintai — le Core et chaque bundle — est en **AGPL-3.0**, et rien dans le dépôt n'est propriétaire. Le revenu vient de trois choses : les **licences** qui relèvent les limites de la formule gratuite, le fait d'**exploiter** Kintai pour des clients qui préfèrent ne pas le faire eux-mêmes, et les **services de support et de mise en place**.

### 1. La formule gratuite et les licences

L'auto-hébergement est gratuit. Sans licence, une instance tourne sur la **formule gratuite** : **1 magasin actif, 15 employés actifs et 4 bundles actifs** à la fois. Les limites sont appliquées localement, sans appel réseau.

Une **licence** relève ces limites. Elle se vend par **paliers** — *Starter*, *Pro* et *Business*. Un palier est un jeu de chiffres sur trois dimensions :

| Dimension | Ce qu'elle plafonne |
|---|---|
| `max_stores` | magasins actifs |
| `max_employees` | employés actifs |
| `max_bundles` | bundles actifs en même temps |

Une dimension que la licence ne mentionne pas est **illimitée**. Les chiffres sont copiés sur la licence au moment de son émission : modifier un palier plus tard ne change jamais les licences déjà vendues. L'Owner saisit la clé dans **Paramètres › Licence**, qui affiche la formule, la date d'expiration et l'utilisation actuelle de chaque limite ([Bundles](Modules-bundles#plan-et-licence)).

Les noms et prix des paliers sont gérés dans le **License Manager** (le projet de licences distinct qui sert Kintai) ; ils ne sont pas figés dans le code, donc cette page ne donne aucun chiffre. Consultez la page d'achat pour les offres en cours.

### 2. Vente automatique

Le License Manager vend les licences tout seul : le client paie par **Stripe Checkout** et reçoit sa clé par e-mail. Un palier peut être un achat **unique** ou un **abonnement** ; un renouvellement prolonge la licence et un **remboursement total la révoque**. Seuls les paliers payants qui ont un prix peuvent être achetés.

### 3. SaaS managé

Le même code open source, exploité et maintenu pour le compte du client : provisionnement automatisé (`scripts/provision.php`), sauvegardes et mises à jour de sécurité gérées, gestion du SSL et du domaine, choix du canal de mise à jour. Voir [Multi-Tenancy](Multi-locataire).

### 4. Services de support et de mise en place

Accompagnement et reprise de données depuis des tableurs ou d'anciens outils ; configuration sur mesure (règles de magasin, cotisations de paie, traductions) ; support prioritaire pour les clients auto-hébergés.

## Avantage concurrentiel

- **Coût maîtrisé :** une pile PHP légère garde les coûts d'hébergement — et les prix — bas.
- **Souplesse hybride :** un client peut démarrer sur le SaaS managé et passer plus tard à l'auto-hébergement, ou l'inverse, sans réécriture.
- **Liberté de sortie :** le code est AGPL et chaque client a sa propre base de données ; les clients restent grâce à la qualité de service, pas parce que leurs données sont verrouillées.

## Stratégie de croissance

- **Entrante :** visibilité open source sur GitHub, contenus techniques, démo publique.
- **Vente directe :** prospection de réseaux multi-sites du commerce, de la restauration et d'autres métiers à shifts qui quittent les tableurs.
- **Écosystème de partenaires :** des tiers peuvent proposer des services « mise en place de Kintai » sur le même open core.

---
Voir aussi : [Vision produit](Vision-produit), [Bundles](Modules-bundles), [Multi-Tenancy](Multi-locataire)
