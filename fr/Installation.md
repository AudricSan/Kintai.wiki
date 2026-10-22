# Installation

🌐 [English](../Installation) · **Français** · [日本語](../ja/インストール)

**Qui :** la personne qui héberge Kintai. Deux façons d'installer, avec le même résultat : l'**installateur web** (par clics) ou le **provisionneur en ligne de commande** (scriptable).

## Avant de commencer

Il vous faut un serveur web (Apache ou Nginx, ou XAMPP sur un poste) qui sert le dossier `public/`, et :

| Prérequis | Détail |
|---|---|
| PHP | 8.3 ou plus récent |
| Extensions obligatoires | `pdo`, `mbstring`, et au moins un pilote de base de données : `pdo_sqlite` ou `pdo_mysql` |
| Extensions recommandées | `openssl`, `zip`, `curl`, `gd` — sans elles l'installateur fonctionne, mais certaines fonctions sont dégradées (téléchargement de bundles, push, envoi d'images) |
| Dossiers inscriptibles | `config/`, `storage/`, et le fichier `.env` (ou la racine du projet pour qu'il puisse être créé) |
| Base de données | SQLite (rien à installer) ou MySQL / MariaDB |

L'archive de release contient déjà le dossier `vendor/`. Composer n'est nécessaire que si vous installez depuis le dépôt Git : lancez d'abord `composer install`.

L'installateur vérifie tout cela à son ouverture. Il liste chaque point avec une coche ou une croix ; une croix bloquante (« Prérequis manquants : l'installation est impossible ») désactive le bouton d'installation tant que vous ne l'avez pas corrigée.

## Installateur web

1. Ouvrez `https://votre-site.example/install.php`. Si Kintai est déjà installé, vous êtes renvoyé vers l'accueil : l'installateur ne s'exécute jamais deux fois.
2. Choisissez la **langue** de l'instance. Elle devient la langue par défaut de tout le monde, jusqu'à ce que chacun choisisse la sienne. Changer de langue ne fait que réafficher la page.
3. Renseignez le **compte propriétaire** : prénom, nom, e-mail, mot de passe (8 caractères minimum) et sa confirmation. Le propriétaire (Owner) a tous les droits.
4. Choisissez la **base de données** :
   - **SQLite** — rien d'autre à remplir ; le fichier est créé dans `storage/app/`.
   - **MySQL / MariaDB** — hôte, port, nom de la base (lettres, chiffres, `_` et `$`, 64 caractères maximum), utilisateur et mot de passe. La base est créée si elle n'existe pas.
5. Cochez éventuellement **Ajouter des données de démonstration** (2 magasins, 6 comptes, 2 semaines de planning). Les comptes sont listés à la fin de l'installation, tous avec le même mot de passe, connu de tous et affiché sur la page. Pour essayer Kintai uniquement — jamais sur une vraie instance.
6. Cliquez sur **Installer Kintai**.

Ensuite, dans cet ordre : la langue est enregistrée dans `.env` ; la base est préparée ; `config/database.local.php` est écrit ; toutes les migrations s'exécutent ; les données de démonstration sont ajoutées si demandé ; le propriétaire est créé ; l'adresse publique du site est enregistrée (elle sert aux liens des e-mails) ; le marqueur d'installation `storage/installed.lock` est écrit.

Si quoi que ce soit échoue, l'installateur **annule tout ce qu'il a écrit** et affiche une erreur expliquée ; le détail technique va dans `storage/logs/error.log`. Vous pouvez corriger la cause et réessayer. Un fichier SQLite qui contient déjà des tables est refusé plutôt qu'écrasé.

En cas de succès, vous êtes connecté en tant que propriétaire et redirigé vers l'[Assistant d'installation](Assistant-d-installation) après quelques secondes (immédiatement accessible par le lien quand des comptes de démonstration sont affichés).

## Provisionneur en ligne de commande

Pour les installations scriptées ou sans interface (et pour provisionner un client, voir [Multi-Tenancy](Multi-Tenancy)) :

```bash
php scripts/provision.php \
    --admin-email=admin@example.com \
    --admin-password='un-mot-de-passe-long' \
    [--admin-first-name=Admin] [--admin-last-name=Owner] \
    [--app-url=https://kintai.example.com] \
    [--locale=en|fr|ja] \
    [--db-driver=sqlite|mysql] \
    [--db-host=127.0.0.1] [--db-port=3306] [--db-name=kintai] \
    [--db-user=root] [--db-pass=] [--db-prefix=kt_] \
    [--seed] [--force]
```

- `--admin-email` et `--admin-password` sont obligatoires ; le mot de passe suit la même règle des 8 caractères.
- Chaque option peut aussi venir d'une variable d'environnement (`ADMIN_EMAIL`, `ADMIN_PASSWORD`, `APP_URL`, `APP_LOCALE`, `DB_DRIVER`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`, `DB_PREFIX`…).
- `--seed` ajoute les données de démonstration ; `--force` autorise l'exécution malgré un marqueur d'installation existant.

## Après l'installation

1. Terminez l'[Assistant d'installation](Assistant-d-installation) (organisation, premier magasin, e-mail, notifications, sauvegardes, licence, bundles).
2. Mettez en place les [tâches planifiées](Taches-planifiees).
3. Configurez l'[e-mail et le push](E-mail-et-push).
4. Changez le mot de passe par défaut `0000` de tout compte créé depuis la liste du personnel — Kintai le rappelle aux personnes concernées tant qu'elles ne l'ont pas fait.

## Appliquer les migrations à la main

Après avoir copié vous-même de nouveaux fichiers (la [mise à jour](Sauvegardes-et-mises-a-jour) intégrée le fait pour vous) :

```bash
php scripts/db-migrate.php --dry-run   # liste les migrations en attente (Core et bundles), ne change rien
php scripts/db-migrate.php             # les applique
```

## Ce que l'installation laisse sur le disque

| Chemin | Contenu | Dans Git ? |
|---|---|---|
| `config/database.local.php` | pilote et identifiants de la base | non |
| `.env` | au minimum la langue de l'instance (`APP_LOCALE`) | non |
| `storage/app/database.sqlite` | la base (SQLite uniquement) | non |
| `storage/installed.lock` | marqueur d'installation | non |

Voir [Déploiement](Deploiement) pour les fichiers de configuration et les variables d'environnement, et [Dépannage](Depannage) en cas de problème.
