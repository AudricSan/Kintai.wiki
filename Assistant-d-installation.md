# Assistant d'installation

🌐 [English](Setup-Wizard) · **Français** · [日本語](セットアップアシスタント)

**Qui :** l'Owner, juste après l'[installateur web](Installer-Kintai). **Où :** `/admin/setup`. Tant qu'il n'est pas terminé ou ignoré, un bandeau **« Terminer l'installation »** reste visible.

L'assistant parcourt huit étapes. Chacune peut être faite, **ignorée** ou revue depuis la barre de progression.

1. **Organisation** — nom de l'entreprise, e-mail de support, adresse publique de l'instance (nécessaire aux liens des e-mails et à [Google Calendar](Agendas-iCal-et-Google-Agenda)).
2. **Premier magasin** — nom, fuseau horaire, adresse.
3. **E-mail** — `mail()` ou SMTP ; les réglages sont écrits dans le fichier d'environnement et un **e-mail de test est envoyé avant l'enregistrement**.
4. **Notifications** — état de chaque canal et notification de test ([Notifications](Centre-de-notifications)).
5. **Exploitation** — sauvegarde automatique, canal de mise à jour (alpha / beta / main) et **commandes cron prêtes à copier** ([Tâches planifiées](Taches-planifiees)).
6. **Bundles** — un court questionnaire en langage métier (« Vos employés pointent-ils leurs heures ? »…) recommande des bundles ; une sélection guidée (cartes groupées par thème avec icône, description et bénéfice, recherche instantanée, recommandés pré-cochés, prérequis cochés pour vous) permet d'ajuster. La liste complète reste disponible.
7. **Licence** — facultative. Sans licence, le **plan gratuit autorise 4 bundles actifs**.
8. **Récapitulatif.**

## Bundles au-delà du plan gratuit

Choisir plus de bundles que le plan n'en permet n'est pas refusé : les premiers (dans l'ordre de priorité du questionnaire) sont installés, un message explique pourquoi une licence est nécessaire, et les autres sont mémorisés **« en attente de licence »** et installés automatiquement, dans l'ordre, dès qu'une licence est activée — depuis l'assistant ou depuis la page Licence. Un bundle impossible à installer (pas d'Internet, version incompatible) ne bloque jamais l'installation ; il est listé pour réessayer depuis le [catalogue](Modules-bundles).

Une installation neuve démarre **sans aucun bundle actif** (et non avec tous) ; `scripts/provision.php` fait de même.

---
Voir aussi : [Installation](Installer-Kintai), [Bundles](Modules-bundles), [Catalogue des bundles](Catalogue-des-bundles)
