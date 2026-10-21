# Flux iCal et photos de magasin

🌐 [English](../iCal-and-Store-Photos) · **Français** · [日本語](../ja/iCal-and-Store-Photos)

## Flux iCal

Sur l'onglet « iCal » de la page profil, une URL de calendrier partageable est auto-générée par magasin auquel l'employé appartient (`IcalToken`, créé paresseusement à la première visite). Chaque URL a un bouton « régénérer » qui supprime l'ancien token et en émet un nouveau (32 octets hexadécimaux aléatoires), invalidant l'URL précédente.

Le flux lui-même (`/ical/{token}/{store_id}/shifts.ics`) est une **route publique** protégée uniquement par le token opaque — aucune connexion requise. Il émet un calendrier RFC 5545 avec une indication de rafraîchissement d'1 heure, un événement par shift des 30 derniers jours et au-delà (les shifts récemment supprimés apparaissent comme `CANCELLED`), plus un événement journée entière par demande de congé approuvée.

## Photos de magasin

Une fonctionnalité de check-in photo hebdomadaire par magasin (ex. documenter l'état du magasin sur une cadence hebdomadaire) — son propre bundle, `src/Bundles/StorePhoto/`.

Une « soumission » (`StorePhotoSubmission`) a un libellé de semaine, des notes, et une période de rétention configurable (14 jours par défaut, réglable via le paramètre d'app `photo_retention_days`), et contient une ou plusieurs images (`StorePhotoImage`). Les admins créent une soumission et uploadent des images (jpg/jpeg/png/gif/webp uniquement) soit toutes d'un coup, soit incrémentalement via AJAX. Les images uploadées sont automatiquement compressées côté serveur à 300 Ko maximum (qualité JPEG progressivement réduite, puis redimensionnement si nécessaire) avant écriture sur disque — les images avec transparence (PNG alpha, GIF) sont réencodées en PNG sans perte pour la préserver. Un fichier que GD ne peut pas décoder comme image est rejeté (422) plutôt que sauvegardé sans vérification. Seuls les admins peuvent supprimer une soumission (retire fichiers + lignes DB).

Routes : `/admin/photos*` (liste, paramètres, création, upload, affichage, suppression).

---
Voir aussi : [Rapports journaliers et documents RH](Daily-Reports-and-HR-Documents), [Journal d'activité et paramètres](Activity-Log-and-Settings)
