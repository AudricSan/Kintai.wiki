# Contrat de bundle

🌐 [English](Bundle-Contract) · **Français** · [日本語](バンドルコントラクト)

Le **contrat** (`kintai\Contract`, version actuelle **1.30.0**) est la seule porte entre le Core et un bundle. Il a sa propre version semver, indépendante de celle du Core :

- **mineure** = on ajoute quelque chose (une classe, une méthode facultative, un point d'extension, un champ avec valeur par défaut) ;
- **majeure** = une entrée stable est retirée ou modifiée — annoncé dans le CHANGELOG (« Bundle contract »).

Un bundle indique ce dont il a besoin dans `bundle.json` : `"kintai_contract": "^1.19"`. L'installateur le refuse si le contrat du Core est plus ancien. L'instantané lisible par machine `contract.snapshot.json` (`php scripts/export-contract.php --write`) liste la surface de classes, les fonctions globales, les clés de traduction et les signatures de `Bundle` ; la CI échoue s'il diffère du contrat réel.

## Ce qu'un bundle peut déclarer (points d'extension)

navigation, permissions, fonctionnalités par magasin, widgets et cartes de statistiques de tableau de bord, variables de vue, liens d'action, sections du formulaire de shift, sections du profil, types de notification, tâches planifiées, écouteurs d'événements, fenêtres de page — et les **fournisseurs** dont le Core lit des données : demandes en attente, absences, pointages, ventes, échanges de shifts. Le Core ne garde aucun repli pour un bundle qui ne déclare rien.

## Ce que le Core annonce (événements)

`EmployeeCreated` (1.13), `OpenShiftClosed` (1.17), `ShiftSaved` / `ShiftDeleted` (1.28, à chaque écriture de shift quel que soit le chemin).

## Règles pour les auteurs de bundles

- N'utilisez que les classes `kintai\Contract\…`, les fonctions globales déclarées (`src/Contract/functions.php`) et les clés de traduction déclarées ; les clés propres d'un bundle portent le préfixe de son slug.
- Pas de scripts ni de styles en ligne (CSP avec nonce) ; voir le guide.
- Exécutez en CI le `tests/ContractTest.php` généré.

Détails et exemples complets : [Créer un bundle](Creer-un-bundle).

## Historique (versions mineures)

| Version | Ajout |
|---|---|
| 1.30 | jeux de données exportables (`exportDatasets()`) |
| 1.29 | sélecteur d’employés (`UserPicker`, `UserSelection`) |
| 1.28 | événements `ShiftSaved`, `ShiftDeleted` |
| 1.27 | fenêtres de page (`pageOverlays()`) |
| 1.26 | tailles des widgets (grille de 12 colonnes) et intervalle d'actualisation |
| 1.25 | traductions : clés du Core utilisables, surcharges explicites, préfixe des clés |
| 1.24 | fonctions globales déclarées |
| 1.23 | types de notification enrichis, « lu » automatique |
| 1.22 | styles dynamiques sans `style=""` |
| 1.21 | anonymisation de compte |
| 1.20 | libellés des tâches planifiées par convention |
| 1.19 | cartes de statistiques du tableau de bord (employé) |
| 1.18 | fournisseur d'échanges de shifts |
| 1.17 | sections du formulaire de shift, `OpenShiftClosed` |
| 1.16 | police PDF japonaise |
| 1.15 | envoi d'e-mails |
| 1.14 | fournisseur de ventes |
| 1.13 | écouteurs d'événements, `EmployeeCreated` |
| 1.12 | sections du profil |
| 1.11 – 1.9 | fournisseurs de pointages, d'absences et de demandes en attente |
| 1.8 | tâches planifiées |
| 1.7 – 1.1 | types de notification, liens d'action, variables de vue, widgets, fonctionnalités par magasin, permissions, navigation |
