# Photos de magasin

🌐 [English](../Store-Photos) · **Français** · [日本語](../ja/店舗写真)

**Nécessite :** le bundle `store-photos` · **Qui :** les personnes dont le rôle a les permissions *Photos de magasin* (voir / créer / modifier / supprimer — [Rôles et permissions](Roles-et-permissions)). **Où :** menu **Rapports › Photos**.

Un envoi de photos documente l'état de la surface de vente, en général une fois par semaine, pour que le siège puisse le voir sans être sur place.

## Envoyer des photos

1. **Nouvel envoi de photos**.
2. Choisissez le **magasin** et la **semaine**, et ajoutez éventuellement des **notes**.
3. **Sélectionner les photos** (plusieurs à la fois). Une barre de progression montre l'envoi ; une fois terminé, vous arrivez sur l'envoi. Le poids total d'un envoi est limité à **40 Mo** — envoyez moins de photos, ou plus légères, si vous atteignez la limite.
4. Sur la page de l'envoi, vous pouvez **pivoter** une image à gauche ou à droite si elle est sortie de travers.

## Les consulter

La liste montre les envois avec leur magasin, leur semaine et le nombre de photos ; filtrez par jour. Ouvrez-en un pour voir ses images et ses notes. **Supprimer** retire l'envoi, ses photos et son enregistrement (demande la permission *supprimer*).

## Rétention et nettoyage

Les anciennes photos ne s'accumulent pas indéfiniment. Dans **Paramètres des photos** :

| Réglage | Effet |
|---|---|
| **Période de rétention (jours)** | Passé ce nombre de jours (14 par défaut), un envoi est **archivé** : ses photos sont compressées dans une archive et une notification (« Photos archivées ») est envoyée |
| **Délai de nettoyage (jours)** | Après la période de rétention **plus** ce délai (7 par défaut), l'archive est **supprimée définitivement** |

Cela passe par la [tâche planifiée](Taches-planifiees) `photo-retention` ; sans elle, rien n'est archivé ni supprimé. La notification indique combien de jours il reste, pour que vous puissiez télécharger ce dont vous avez besoin avant.

---
Voir aussi : [Rapports journaliers et documents RH](Rapports-journaliers-et-documents-RH), [Catalogue des bundles](Catalogue-des-bundles)
