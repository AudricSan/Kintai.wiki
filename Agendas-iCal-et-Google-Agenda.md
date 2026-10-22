# Agendas : iCal et Google Calendar

🌐 [English](Calendars-and-iCal) · **Français** · [日本語](カレンダー連携iCalとGoogle)

Deux façons de voir vos shifts dans votre application d'agenda. Les deux se trouvent dans **Profil › iCal**.

| | Abonnement iCal | Liaison Google Calendar |
|---|---|---|
| Compatible avec | Google, Apple, Outlook, Thunderbird… | Google Calendar uniquement |
| Prérequis | aucun | l'Owner a configuré Google (voir plus bas) |
| Rapidité | fixée par l'application d'agenda — **Google ne relit un abonnement que toutes les ~12 à 24 h** | quelques instants après toute modification du planning |
| Sens | Kintai → agenda | Kintai → Google uniquement (modifier dans Google ne change rien dans Kintai) |

## Abonnement iCal

Un flux privé par magasin où vous travaillez, créé à la première visite. Chaque magasin propose les boutons **Ajouter à Google Calendar**, **Ajouter à Outlook**, **Apple / webcal** et **Copier le lien** ; **Régénérer** émet une nouvelle adresse secrète et annule l'ancienne. Le flux (`/ical/{token}/{store_id}/shifts.ics`) ne demande pas de connexion — l'adresse secrète est la seule protection, ne la partagez pas. Il contient les shifts depuis 30 jours (ceux supprimés apparaissent comme annulés) et les congés approuvés en événements « journée entière », dans votre langue. Le flux répond « non modifié » (HTTP 304) aux applications d'agenda quand rien n'a changé.

## Liaison Google Calendar (synchronisation automatique)

1. Cliquez sur **Connecter Google Calendar** et choisissez le nom de l'agenda : le **nom de l'entreprise** ou celui d'**un de vos magasins** (modifiable ensuite).
2. Autorisez sur la page de Google. Kintai crée **son propre agenda dédié** et n'a accès qu'à **cet agenda** — jamais au reste de votre agenda.
3. Vos shifts (titre = type de shift et magasin, lieu = adresse du magasin, fuseau du magasin, notes et lien vers le jour du planning, une couleur par magasin) et vos congés approuvés (journée entière, couleur réservée) apparaissent, de **7 jours en arrière à 90 jours en avant**. Aucune donnée de paie n'est jamais envoyée.

L'onglet affiche le compte, l'agenda, la dernière synchronisation et les éventuels incidents. **Resynchroniser maintenant** remet tout en file ; **Déconnecter** révoque l'accès chez Google et peut aussi supprimer les événements de Kintai. Si Google retire l'accès (vous l'avez supprimé, le jeton a expiré), l'onglet passe en rouge, vous recevez une notification « synchronisation interrompue » et il suffit de vous reconnecter.

## Pour les Owners : configurer Google

Chaque instance utilise **son propre projet Google Cloud** (Kintai ne fournit aucune clé commune) :

1. Dans la [console Google Cloud](https://console.cloud.google.com/), créez un projet et activez l'**API Google Calendar**.
2. Configurez l'écran de consentement OAuth (externe) et ajoutez les périmètres `calendar.app.created`, `openid`, `email`.
3. Créez un **ID client OAuth** de type **Application Web**. Dans *URI de redirection autorisés*, collez l'adresse affichée dans **Paramètres › Agendas** (`https://votre-domaine/profile/calendar/google/callback`).
4. Dans **Paramètres › Agendas**, saisissez l'ID client et le secret, cochez **Autoriser la liaison Google Calendar**, enregistrez, puis cliquez sur **Tester les identifiants**.
5. Planifiez la tâche `calendar-sync` **chaque minute** ([Tâches planifiées](Taches-planifiees)) ; sans elle, rien n'est envoyé à Google.

> Tant que le projet Google est en mode **Test**, les jetons expirent au bout de **7 jours** et seuls les utilisateurs de test déclarés peuvent se connecter. Publiez l'écran de consentement pour un usage durable.

Le secret est stocké chiffré et n'est plus jamais réaffiché ; laisser le champ vide conserve celui qui est enregistré.

---
Voir aussi : [Profil et préférences](Profil-et-preferences), [Notifications](Centre-de-notifications), [Planification des shifts](Planning-des-shifts)
