# Validation du planning de demain

🌐 [English](Planning-Check) · **Français** · [日本語](翌日シフトの確認)

**Qui :** managers de magasin (soumettent), valideurs, Owners · **Nécessite :** le bundle `planning-check` (contrat `^1.27`) · **Permissions :** `planning_check.view`, `.submit`, `.approve`, `.settings`, toutes à portée magasin.

Avant une heure limite quotidienne, une fenêtre demande au manager si les shifts du lendemain sont corrects. Dès qu'un valideur approuve, un PDF du planning est envoyé aux destinataires du magasin (typiquement le patron).

## Le déroulé

1. **Soumettre** — dès 6 h (par défaut), une fenêtre affiche un aperçu des shifts de demain. Le manager répond **« Oui, le planning est correct »** (le premier manager qui soumet suffit). Sans aucun shift, il doit confirmer explicitement « aucun shift demain ». **« Non, modifier le planning »** ouvre le planning de demain et réduit la fenêtre en barre au bas de la page (« Revenir à la validation »).
2. **Valider** — un détenteur de `planning_check.approve` approuve : le **PDF est généré et envoyé par e-mail** aux destinataires du magasin. Il peut aussi **refuser avec un motif** ; le planning retourne au soumetteur, qui corrige et soumet de nouveau.
3. **Échéance** — sans soumission à l'heure limite (12 h par défaut), les valideurs et les Owners sont prévenus (`planning_check_overdue`). Rien n'est envoyé automatiquement et la fenêtre reste affichée, marquée « en retard ». Sans tâche planifiée, la première page chargée après l'heure limite déclenche l'escalade ; avec la tâche `planning-check-escalate`, elle a lieu à l'heure (voir [Tâches planifiées](Taches-planifiees)).
4. **Renvoi** — si le planning change après l'envoi, l'historique propose « Renvoyer une version mise à jour » (PDF marqué « version mise à jour », historique des envois conservé). Un envoi échoué se réessaie.

## Réglages par magasin

Activation, heure d'apparition de la fenêtre, heure limite, jours concernés (demain doit en faire partie), destinataires du PDF (10 au plus), inclusion des shifts ouverts non attribués, PDF d'essai envoyé à soi. Les permissions s'accordent aux rôles depuis [Rôles et permissions](Roles-et-permissions).

## Notifications

`planning_check_submitted` (aux valideurs), `planning_check_validated` / `_rejected` (au soumetteur), `planning_check_overdue` (valideurs et Owners), `planning_check_failed` (envoi du PDF échoué). Push activé par défaut, e-mail désactivé ; chacune ouvre l'historique et passe en « lu » automatiquement. Voir [Notifications](Centre-de-notifications).

---
Voir aussi : [Planification des shifts](Planning-des-shifts), [Catalogue des bundles](Catalogue-des-bundles)
