# Installation

🌐 [English](../Installation) · **Français** · [日本語](../ja/Installation)

Kintai peut être installé de deux façons : l'**installeur web** (auto-hébergé, en quelques clics) ou le **provisioner CLI** (scriptable, par ex. pour un nouveau tenant SaaS). Les deux convergent vers les mêmes étapes : créer/configurer la base de données, exécuter les migrations, créer le compte admin, écrire un fichier de verrou.

## Prérequis

L'installeur web **vérifie ces prérequis avant de démarrer** et liste en clair ce qui manque (version de PHP, extensions, dossiers inscriptibles) :
- PHP 8.3+
- Composer 2.x
- Extensions PHP : `pdo_sqlite` et/ou `pdo_mysql`, `mbstring`, `gd`, `intl`
- SQLite (zéro config) ou MySQL/MariaDB

## Installeur web (`public/install.php`)

1. Visitez l'URL de l'app — si `storage/installed.lock` existe déjà, vous êtes redirigé vers `/` immédiatement (l'installeur refuse de tourner deux fois).
2. Remplissez le formulaire : prénom/nom admin, email, mot de passe (8 caractères min.), driver de base de données (`sqlite` ou `mysql`), et — pour MySQL — hôte/port/base/utilisateur/mot de passe. Une case « exécuter les données de seed » est aussi disponible.
3. À la soumission :
   - **MySQL uniquement** : l'installeur se connecte sans sélectionner de base et exécute `CREATE DATABASE IF NOT EXISTS ... utf8mb4/utf8mb4_unicode_ci`.
   - Écrit `config/database.local.php` — un tableau PHP brut (via `var_export`) avec le driver choisi et les détails de connexion. Ce fichier n'est **jamais commité** dans le dépôt (voir [Stratégie base de données](Database-Strategy)).
   - **SQLite uniquement** : crée `storage/app/` et un fichier `database.sqlite` vide si absent (Eloquent refuse de se connecter à un fichier SQLite qui n'existe pas encore).
   - Démarre le framework et exécute chaque migration en attente (`MigrationRunner::run()`).
   - Si le seed a été demandé, exécute chaque fichier `*.sql` sous `database/seeds/{driver}/` par ordre alphabétique.
   - Crée l'utilisateur admin (bcrypt, coût 12), `is_admin = 1`.
   - Écrit `storage/installed.lock` (un jeton hexadécimal aléatoire de 64 caractères) — c'est ce que les futures requêtes vérifient pour refuser de relancer l'installeur.
4. En cas de succès, vous êtes redirigé vers `/` après 2 secondes.
5. En cas d'exception, l'installeur revient en arrière en supprimant `config/database.local.php` et `storage/installed.lock`, pour permettre de réessayer sans risque.

## Provisioner CLI (`scripts/provision.php`)

Équivalent scriptable de l'installeur web — utilisé pour le provisioning automatisé de tenants (orchestration SaaS) ou des installations auto-hébergées sans interface.

```bash
php scripts/provision.php \
    --admin-email=admin@example.com \
    --admin-password=secret \
    [--admin-first-name=Admin] \
    [--admin-last-name=Demo] \
    [--db-driver=sqlite|mysql] \
    [--db-host=127.0.0.1] \
    [--db-port=3306] \
    [--db-name=kintai] \
    [--db-user=root] \
    [--db-pass=] \
    [--db-prefix=kt_] \
    [--seed] \
    [--force]
```

Chaque option a aussi une variable d'environnement de secours (même nom, en majuscules, ex. `ADMIN_EMAIL`, `DB_DRIVER`). `--admin-email`/`--admin-password` sont obligatoires (le script sort en code 1 si absents) ; `--force` permet de re-provisionner par-dessus un `installed.lock` existant.

Étapes : créer `storage/{app,logs,backups}` → (MySQL) créer la base → écrire `config/database.local.php` → démarrer + migrer → seed optionnel → créer l'admin (bcrypt coût 12) → écrire `storage/app/version.json` (`version`, `installed_at`, `updated_at`) → écrire `storage/installed.lock`.

## Après l'installeur

Vous êtes connecté en tant qu'Owner et dirigé vers l'[Assistant d'installation](Setup-Wizard) (organisation, premier magasin, e-mail, notifications, sauvegardes, bundles, licence). Planifiez ensuite les [tâches](Scheduled-Tasks).

## Exécuter les migrations manuellement

```bash
php scripts/db-migrate.php
```

Démarre le framework et appelle `MigrationRunner::run()`. Il scanne `database/migrations/php/*.php` par ordre alphabétique, ignore les migrations déjà enregistrées dans la table `migrations`, et exécute le reste. Chaque fichier de migration `return` une classe anonyme héritant de `kintai\Core\Database\Migration` avec des méthodes `up()`/`down()`, protégées par des vérifications `hasTable()` pour permettre une relance sans risque.

> **Note :** d'anciennes docs (et les exemples d'usage historiques de ce script) mentionnent un flag `--dry-run`. Dans l'état actuel du code, `scripts/db-migrate.php` **n'accepte aucun argument CLI** — le flag n'est pas implémenté. Pour prévisualiser les migrations en attente, comparez plutôt `database/migrations/php/` à la table `migrations`.

## Ce qui est écrit sur disque

| Chemin | Écrit par | Commité dans git ? |
| --- | --- | --- |
| `config/database.local.php` | Installeur / provisioner | Non — généré à l'installation |
| `storage/app/database.sqlite` | Installeur (driver SQLite uniquement) | Non |
| `storage/installed.lock` | Installeur / provisioner | Non |
| `storage/app/version.json` | Provisioner / processus de mise à jour auto | Non |

Voir [Déploiement](Deployment#fichiers-de-configuration) pour la liste complète des fichiers `config/*.php`.
