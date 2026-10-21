# Rapports journaliers et documents RH

🌐 [English](../Daily-Reports-and-HR-Documents) · **Français** · [日本語](../ja/Daily-Reports-and-HR-Documents)

## Rapports journaliers (bundle)

Bundle : `src/Bundles/DailyReport/`, clé de fonctionnalité `daily-report` (voir [Feature Flags et Bundles](Activity-Log-and-Settings#feature-flags-et-bundles)).

Chaque rapport suit des KPI par magasin/jour : `sales_total`, `customer_count`, `labor_cost`, `waste_total`, des notes libres, plus un sac JSON `data` pour tout le reste. Un rapport par magasin/jour (contrainte unique).

**Workflow : brouillon → soumis → validé**, régi par `DailyReportPermissionService`, qui s'appuie désormais sur le catalogue de permissions RBAC dynamique (`daily_reports.*` — voir [Roles and Permissions](Roles-and-Permissions) et [API Reference](API-Reference#autorisation-rbac)) plutôt que sur la chaîne héritée `store_user.role`. Les paramètres JSON par magasin (`daily_report_settings`) couvrent toujours tout ce qui n'est pas une question d'autorisation : destinataires email, `auto_send_on_validate`, `auto_validate_time`, heure de rappel, heure d'alerte « pas de rapport », colonnes affichées, mode cumulatif.

- Créer et soumettre **son propre** rapport reste toujours en libre-service : tout membre du magasin peut le faire dès que la fonctionnalité est activée pour ce magasin, sans permission requise (même logique que pointer pour soi-même ou poser son propre congé).
- Éditer, valider, envoyer le mail ou supprimer **n'importe quel** rapport (y compris celui d'un autre) requiert la permission correspondante (`daily_reports.update`/`.approve`/`.delete`) accordée via un rôle — global ou par magasin — depuis `/admin/roles`.
- Consulter la liste/le détail des rapports requiert `daily_reports.view`, ou se limite en libre-service à ses propres rapports pour un simple membre du magasin.
- Une fois validé, le rapport peut être envoyé par email — et si `auto_send_on_validate` est activé, cela se fait automatiquement.

**Export PDF :** `DailyReportPdfService` rend le rapport via mPDF (locale résolue depuis l'auteur → le magasin → français par défaut).

**Envoi email :** `DailyReportMailService` construit un résumé HTML en ligne, y attache le PDF, envoie via le mailer de l'app — uniquement si `mail_recipients` est configuré.

**Auto-validation planifiée :** `DailyReportAutoValidateService`, invoqué par `scripts/auto-validate-reports.php`, prévu pour tourner chaque heure via cron (ou l'endpoint `/cron/auto-validate` — voir [Sauvegardes et mises à jour](Backups-and-Updates#jobs-planifiés)). Pour chaque magasin actif, si l'heure courante correspond à `auto_validate_time` et que le rapport d'hier n'est pas encore validé, il le valide et — si configuré — génère le PDF et l'envoie par email.

Routes : `/admin/stores/{id}/daily-reports*` (création/affichage/édition/soumission/validation/envoi-mail/pdf/suppression/paramètres), une vue globale « tous les rapports » sur `/admin/daily-reports`, et un miroir API complet sous `/api/v1/daily-reports*`.

## Documents RH (chacun son propre bundle)

`HiringReport`, `ResignationReport`, et `SalaryReport` vivent chacun dans son propre bundle (`src/Bundles/HiringReport/`, `src/Bundles/ResignationReport/`, `src/Bundles/SalaryReport/`) — malgré la ressemblance de nom, aucun ne fait partie du bundle DailyReport. Ils partageaient auparavant un contrôleur Core générique unique (`AdminReportController`, avec un dispatch interne `repo(string $type)`) ; ce contrôleur a disparu, remplacé par trois contrôleurs de bundle (`AdminHiringReportController`, `AdminResignationReportController`, `AdminSalaryReportController`) partageant leur logique CRUD/PDF via un trait réutilisable `HasStaffReportCrud`. L'accès est régi par le système standard [Roles and Permissions](Roles-and-Permissions) (`documents.*` pour embauche/démission, `payroll.*` pour salaire).

- **Rapport d'embauche** (採用報告書) : paperasse de nouvel employé — nom, furigana, date de naissance, adresse, garant, etc. Core génère toujours automatiquement un rapport à chaque création d'employé (formulaire standard et création rapide Excel), que ce bundle soit activé ou non — le désactiver ne retire que l'UI de consultation/édition/PDF, pas cette génération ni les données sous-jacentes.
- **Rapport de démission** (退職報告書) : **désactive aussi le compte utilisateur** à la sauvegarde (peut le réactiver plus tard, ou supprimer définitivement le compte avec le rapport).
- **Rapport de salaire** (給与報告書) : un résumé de paie — voir [Pointage et paie](Time-Clock-and-Payroll#rapports-de-salaire) pour la plage de dates personnalisée, le modal de détail de calcul, et les rapports scopés à un employé. Son préremplissage à la création lit les données du bundle DailyReport pour préremplir le total des ventes du mois — une dépendance bundle-à-bundle, donc la création d'un rapport de salaire suppose que DailyReport reste activé.

L'export PDF pour ces trois utilise sa propre configuration mPDF avec **détection explicite de police CJK** (police `NotoSansJP-Regular.ttf` embarquée, avec repli sur les polices japonaises installées sous Windows) — un chemin CJK plus robuste que le service PDF du bundle DailyReport.

Routes : `/admin/stores/{id}/reports/{hiring|resignation|salary}` (CRUD + PDF), plus `/reports/resignation` et `/reports/salary` globaux (tous magasins).

---
Voir aussi : [Pointage et paie](Time-Clock-and-Payroll), [Journal d'activité et paramètres](Activity-Log-and-Settings)
