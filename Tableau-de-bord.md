# Tableau de bord

🌐 [English](Dashboard) · **Français** · [日本語](ダッシュボード)

**Qui :** tout le monde (managers et employés ont des tableaux de bord différents) · **Où :** la page d'accueil après connexion.

Le tableau de bord est une grille de **widgets** : compteurs (shifts du jour, demandes en attente, personnel pointé…), listes, et widgets ajoutés par les bundles actifs. Les widgets disponibles dépendent de vos permissions, des fonctionnalités activées du magasin et des [bundles](Catalogue-des-bundles) installés.

## Personnaliser

Cliquez sur **Personnaliser** pour passer en mode édition :

- **Afficher ou masquer** des widgets avec la liste à cocher (un widget masqué garde sa place s'il revient plus tard).
- **Déplacer** : glissez un widget par sa poignée ⠿, ou utilisez les flèches haut/bas (écrans tactiles, clavier).
- **Redimensionner** sur une **grille de 12 colonnes** : largeur de 1 à 12 colonnes et hauteur minimale de 1 à 6 lignes avec les boutons − / +, dans les limites de chaque widget. La grille passe à 6 colonnes sur tablette et à une seule sur téléphone.
- **Replier** un widget avec ▾, et passer en **densité compacte**.
- **Réinitialiser la disposition** revient au défaut (widgets du Core, puis ceux des bundles).

Chaque modification est enregistrée immédiatement, par utilisateur. Les mêmes préférences existent dans l'API (`GET|PUT /api/v1/users/{user_id}/dashboard-prefs`, voir [Référence API](Reference-API)).

## Plusieurs dispositions et défauts par rôle

**Enregistrer sous** garde la disposition actuelle sous un nom (5 par tableau de bord, noms uniques) ; une liste déroulante permet de basculer, et les modifications suivantes mettent à jour la disposition active. Les **Owners** peuvent faire de leur disposition le défaut d'un **rôle** : les utilisateurs de ce rôle qui n'ont rien enregistré la reçoivent, ceux qui ont déjà personnalisé gardent la leur, et « Réinitialiser » donne à chacun le défaut de son rôle.

## Actualisation en direct et mode mur

Les compteurs se rafraîchissent toutes les 60 s et les listes toutes les 120 s sans recharger la page (les widgets de bundle déclarent leur propre intervalle). L'actualisation est suspendue quand l'onglet est masqué, pendant l'édition, pour un widget replié ou quand le focus est dedans ; **Actualiser** force un passage et l'heure de dernière mise à jour est affichée.

**Activer le mode mur** affiche le tableau de bord en plein écran sans barres (pour un écran d'arrière-boutique) : l'écran reste allumé si le navigateur le permet, **Échap** ou « Quitter le mode mur » en sort. Il fonctionne derrière votre propre session ; si elle expire, un message clair remplace l'écran figé. Le bouton du mode mur est caché sur téléphone (écrans de 768 px ou moins), et **Quitter le mode mur** n'existe que tant que le mode est actif.

---
Voir aussi : [Profil et préférences](Profil-et-preferences), [Bundles](Modules-bundles), [Créer un bundle](Creer-un-bundle) (widgets de tableau de bord)
