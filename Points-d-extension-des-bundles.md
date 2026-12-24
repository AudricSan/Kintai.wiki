# Points d’extension des bundles

🌐 [English](Bundle-Extension-Points) · **Français** · [日本語](バンドルの拡張ポイント)

**Pour qui :** les auteurs de bundles. Tout ce qu’un bundle peut ajouter à Kintai : entrées de menu, permissions, widgets, notifications, tâches planifiées, etc. Lisez seulement la section dont vous avez besoin.

## Points d'extension (contrat 1.1+)

Le Core ne nomme jamais un bundle : un bundle **déclare** ce qu'il ajoute à l'interface en redéfinissant des méthodes de sa classe d'entrée, et le Core l'affiche. Chaque bundle est interrogé isolément — une exception ou une valeur du mauvais type retire sa contribution et est journalisée, la page continue de fonctionner. Exigez `"kintai_contract": "^1.1"` pour les utiliser.

### Navigation : `navigation()`

```php
use kintai\Contract\Extension\NavItem;

public function navigation(): array
{
    return [
        new NavItem(
            key: 'timeoff',                       // unique, also the key of the user's "hide this entry" preference
            section: NavItem::REQUESTS,           // MAIN, PLANNING, HR, REQUESTS, REPORTS or SYSTEM
            label: 'timeoff',                     // translation key (manager view)
            managerRoute: 'admin.timeoff',        // route name, or null if managers have no page
            employeeRoute: 'employee.timeoff',    // route name, or null if employees have no page
            icon: 'leaf',
            employeeLabel: 'my_timeoff',
            activePaths: ['/admin/timeoff', '/employee/timeoff'],
            storeFeature: 'timeoff',              // per-store feature switch, if any
            order: 10,                            // Core entries use multiples of 10
            mobile: true,                         // may be picked for the mobile bottom bar
        ),
    ];
}
```

Une entrée ne s'affiche que si le rôle courant a une route, détient la permission déclarée sur cette route et — si `storeFeature` est renseigné — a cette fonctionnalité activée. Les utilisateurs peuvent la masquer dans leurs préférences de navigation.

### Permissions : `permissions()` (contrat 1.2)

```php
public function permissions(): array
{
    return [
        'timeoff' => ['view', 'create', 'update', 'delete', 'approve'],  // category => actions
    ];
}
```

Chaque paire `catégorie.action` devient une clé de permission que vous pouvez poser sur vos routes (`permission: 'timeoff.approve'`) et que l'Owner accorde depuis la page des rôles tant que votre bundle est actif. Les noms sont en `snake_case` minuscule. Les catégories du Core (`employees`, `shifts`, `stores`, `payroll`) ne peuvent pas être redéfinies, et une catégorie déjà déclarée par un autre bundle est ignorée (journalisé). La page des rôles affiche une catégorie avec la clé de traduction `perm_category_{catégorie}` et une action avec le libellé du Core pour les actions courantes (`view`, `create`, `update`, `delete`, `approve`, …), sinon avec le nom de l'action lui-même comme clé de traduction — fournissez ces clés dans le `lang/` de votre bundle. Désactiver le bundle masque la catégorie de la page des rôles mais conserve les droits en base : le réactiver les restaure. À la première installation du bundle (assistant de configuration ou catalogue), chaque permission déclarée est accordée au rôle Manager, qui l'exerce sur ses propres magasins ; les mises à jour n'accordent plus rien, donc un droit retiré par l'Owner reste retiré. Exigez `"kintai_contract": "^1.2"`.

### Fonctionnalités par magasin : `storeFeatures()` (contrat 1.3)

```php
use kintai\Contract\Extension\StoreFeature;

public function storeFeatures(): array
{
    return [
        new StoreFeature(
            key: 'timeoff',                       // stored in store_features, lowercase snake_case
            label: 'feature_timeoff',             // translation key of the card title
            description: 'feature_timeoff_desc',  // translation key of the card description
            icon: '🏖',
            order: 30,                            // Core features use multiples of 10
        ),
    ];
}
```

Tant que votre bundle est actif, chaque fonctionnalité est proposée comme interrupteur dans la carte « Fonctionnalités » du formulaire de magasin. Vérifiez-la dans vos pages employé avec `HasStoreFeatureCheck::assertFeature($request, 'timeoff')`, et donnez la même clé comme `storeFeature` à vos `NavItem` pour qu'ils disparaissent des magasins qui l'ont désactivée. Un magasin qui n'a jamais enregistré ses fonctionnalités les a toutes activées ; désactiver votre bundle conserve le choix de chaque magasin, que sa réactivation restaure. Une clé déjà déclarée par le Core ou un autre bundle est ignorée (journalisé). Exigez `"kintai_contract": "^1.3"`.

### Widgets du tableau de bord : `dashboardWidgets()` (contrat 1.4)

```php
use kintai\Contract\Extension\DashboardWidget;

public function dashboardWidgets(): array
{
    return [
        new DashboardWidget(
            key: 'team_notes',                    // unique on that dashboard, also the user's preference key
            audience: DashboardWidget::MANAGER,   // MANAGER ("/") or EMPLOYEE ("/employee")
            label: 'widget_team_notes',           // translation key shown in the "Customize" panel
            view: 'notebook::widgets.dashboard',  // your namespaced view (loadViewsFrom())
            data: fn(array $ctx): array => [      // variables passed to the view
                'entries' => $this->app->container()->make(NotebookEntryRepositoryInterface::class)
                    ->findVisibleForStores($ctx['store_ids']),
            ],
            permission: 'notebook.view',
            storeFeature: 'notes',
            order: 10,
        ),
    ];
}
```

Vos widgets sont listés dans le panneau « Personnaliser » du tableau de bord (activés par défaut) et rendus après ceux du Core, en pleine largeur, jusqu'à ce que l'utilisateur les déplace ou les redimensionne (l'ordre et les largeurs sont enregistrés par utilisateur ; un widget jamais placé va en dernier), pour les utilisateurs qui détiennent `permission` et dont les magasins ont `storeFeature` activé. `data` reçoit le contexte : `user`, `store_ids` (les magasins gérés, ou ceux de l'employé), `managed_store_ids` (`null` = tous les magasins, côté gérant), `stores_map` (id => nom) et `today`. Ne chargez que ce que le widget affiche — `data` s'exécute à chaque affichage du tableau de bord. Une exception dans `data` ou dans la vue ne retire que ce widget (journalisé). Rendez une carte complète (`<div class="card card--mt">…</div>`). Les clés du Core ne peuvent pas être réutilisées. Un bundle qui reprend un widget autrefois rendu par le Core garde sa clé pour que les utilisateurs conservent leurs choix (`notebook` a gardé `team_notes`, `timeoff` `pending_timeoff`, `shift-swap` `pending_swaps` et `timeclock` `timeclocks_today` et `timeclock` lors de leur extraction). Exigez `"kintai_contract": "^1.4"`.

Un gérant peut aussi ajouter ses propres widgets `EMPLOYEE` à son tableau de bord gérant (désactivés par défaut, proposés dans « Ajouter un widget », jamais l'inverse). Le widget y est enregistré sous la clé `emp_{clé}` et son `data` reçoit le même contexte que sur le tableau de bord employé : les `store_ids` du gérant lui-même, avec `managed_store_ids` à `null`. C'est pourquoi les clés de widget sont limitées à 41 caractères.

#### Taille et rafraîchissement (contrat 1.26)

La grille compte 12 colonnes. Déclarez l'apparence souhaitée avec des arguments facultatifs (les valeurs par défaut gardent le
comportement précédent : pleine largeur, hauteur du contenu, jamais rafraîchi) :

```php
new DashboardWidget(key: 'team_notes', /* … */ defaultWidth: 4, defaultHeight: 2, minWidth: 3, maxWidth: 8, refreshInterval: 120)
```

`defaultWidth` est en colonnes (1–12), `defaultHeight` est un minimum en lignes (1–6), `minWidth`/`maxWidth` bornent le choix de
l'utilisateur, `refreshInterval` est en secondes (0 = jamais, sinon au moins 15). Concevez la vue pour des cartes étroites
(3–4 colonnes : listes tronquées, lien « voir tout ») comme pour des cartes larges.

### Variables de vue : `viewVariables()` (contrat 1.5)

```php
public function viewVariables(): array
{
    return [
        // name => fn(array $user): mixed, shared with every view of authenticated pages
        'unread_messages_count' => fn(array $user): int =>
            $this->app->container()->make(MessageRepositoryInterface::class)->countUnread((int) $user['id']),
    ];
}
```

Utilisez-le pour les quelques valeurs dont votre navigation ou votre mise en page a besoin sur chaque page — typiquement le compteur nommé dans le `badge` d'un `NavItem`. Chaque fonction s'exécute sur chaque page authentifiée : limitez-vous à une requête légère. Les noms sont en `snake_case` minuscule, de préférence préfixés par le nom de votre bundle ; les noms du Core (`auth_user`, `managed_store_ids`, `store_features`, …) et ceux déjà déclarés par un autre bundle sont refusés, et une exception ne retire que cette variable (journalisé). `messaging` partage ainsi `unread_messages_count` et `daily-report` `daily_report_staff_stores` ; le Core n'en calcule aucune lui-même. Exigez `"kintai_contract": "^1.5"`.

### Liens d'action : `actions()` (contrat 1.6)

```php
use kintai\Contract\Extension\Action;

public function actions(): array
{
    return [
        new Action(
            key: 'salary_report',
            slot: Action::EMPLOYEE_ROW,           // where the link goes, see below
            label: 'salary_report',               // translation key
            url: fn(array $ctx): ?string =>      // null hides the link for this context
                route_url('salary_reports.create', ['id' => $ctx['store_id']]) . '?user_id=' . $ctx['user_id'],
            icon: '💰',
            style: Action::DEFAULT,               // DEFAULT, PRIMARY or DANGER
            permission: 'payroll.generate',
        ),
    ];
}
```

Emplacements et contexte que chacun passe à `url` :

| Emplacement | Où | Contexte |
|---|---|---|
| `Action::EMPLOYEE_ROW` | Menu « ⋮ » d'une ligne de la liste du personnel | `user_id`, `store_id` (magasin principal) |
| `Action::EMPLOYEE_STORE` | Carte « Rapports » du formulaire employé, une fois par magasin | `user_id`, `store_id`, `store_name` |
| `Action::STORE_REPORT` | En-tête du rapport du personnel d'un magasin | `store_id` |
| `Action::STORE_REPORT_ROW` | Ligne du rapport du personnel d'un magasin, et en-tête de la page de statistiques de cet employé | `store_id`, `user_id`, `period` |
| `Action::SHIFTS_EMPLOYEE` | Barre d'outils du planning de l'employé (liste, calendrier, jour) | aucun |

Le Core affiche le lien dans le style de l'emplacement, seulement pour les utilisateurs qui détiennent `permission` et, si `storeFeature` est renseigné, avec cette fonctionnalité activée. Une clé déjà utilisée dans l'emplacement est ignorée ; une exception dans `url` retire ce lien (journalisé). Le Core n'ajoute aucun lien lui-même : `shift-swap` fournit ainsi « Demander un échange ». Exigez `"kintai_contract": "^1.6"`.

### Libellés des notifications et du journal d'activité (contrat 1.7)

```php
public function notificationTypes(): array
{
    return ['timeoff_approved' => '✓', 'timeoff_refused' => '✗'];   // type => icon
}
```

Déclarez les types des notifications que crée votre bundle, avec leur icône ; le libellé est la traduction `notif_{type}` des fichiers `lang/` de votre bundle. Les types du Core ne peuvent pas être redéfinis. Les notifications déjà reçues gardent leur libellé traduit quand votre bundle est désactivé, tant que la traduction existe.

Les entrées du journal d'activité que vous écrivez (`AuditLogger`) obtiennent leur libellé de la même façon : fournissez `audit_{action}` dans vos fichiers `lang/`, points et tirets remplacés par des soulignés (`timeoff.approved` → `audit_timeoff_approved`). Exigez `"kintai_contract": "^1.7"` pour `notificationTypes()` ; les conventions de traduction n'exigent rien.

### Types de notification : catégorie, canaux, « lu » automatique (contrat 1.23)

```php
public function notificationTypes(): array
{
    return [
        'timeoff_approved' => [
            'icon'           => '✓',
            'category'       => 'requests',                       // planning | requests | messages | reports | system
            'channels'       => ['push' => true, 'email' => true], // valeurs par défaut des préférences
            'reference_type' => 'timeoff',                         // objet désigné par l'id passé à notify()
        ],
        'timeoff_refused' => '✗',                                  // ancien format : toujours accepté
    ];
}
```

Le format enrichi range le type dans les préférences de notification de l'utilisateur (profil › Notifications) et fixe
les **valeurs par défaut** des colonnes push et e-mail ; le choix de l'utilisateur l'emporte toujours, et la cloche reçoit
toujours tout. L'ancien format `type => icône` reçoit la catégorie `system`, push activé, e-mail désactivé et aucun
`reference_type`. Une déclaration mal formée est ignorée et journalisée, elle n'empêche jamais le bundle de se charger.

Donnez toujours à `notify()` un **lien précis** (l'élément lui-même, pas la liste) et l'identifiant de l'objet en `referenceId` :

```php
$this->notifications->notify($userId, 'timeoff_approved', 'notif_timeoff_approved_body', ['name' => $name], $request->id, route_url('timeoff.show', ['id' => $request->id]));
```

Quand un utilisateur ouvre la page de détail de cet objet, marquez ses notifications comme lues :

```php
$this->notifications->markReadFor($currentUserId, 'timeoff', $request->id);   // un id ou une liste d'ids
```

`markReadFor()` est sur `kintai\Contract\Services\NotificationService` ; elle ne lève jamais d'exception, une panne ne peut donc
pas empêcher l'affichage de la page. Le `referenceType` est celui déclaré par le type. Exigez `"kintai_contract": "^1.23"`.

Si le bundle n'a pas de page de détail, faites pointer le lien vers la liste avec `?highlight={id}` et donnez la classe
`tr--highlight` (style du Core) à la ligne `.data-table` correspondante, puis appelez `markReadFor()` pour les lignes affichées.

### Tâches planifiées : `cronJobs()` (contrat 1.8)

```php
use kintai\Contract\Cron\CronJob;
use kintai\Contract\Http\Request;
use kintai\Contract\Http\Response;

final class SendRemindersJob implements CronJob
{
    public function __construct(private readonly ReminderService $reminders) {}

    public function getName(): string
    {
        return 'timeoff-reminders';               // lowercase letters, digits, dashes
    }

    public function run(Request $request): Response
    {
        return Response::json(['ok' => true, 'sent' => $this->reminders->sendDue()]);
    }
}

// In your Bundle class:
public function cronJobs(): array
{
    return [SendRemindersJob::class];             // resolved by the container
}
```

Tant que votre bundle est actif, un planificateur externe (cron-job.org, une crontab serveur…) lance la tâche en appelant `/cron/run/{nom}` avec un jeton de cron créé par l'Owner — de préférence dans l'en-tête `Authorization: Bearer <jeton>`, car un paramètre `?token=` finit dans les journaux d'accès du serveur web ; `?token=` reste accepté pour les planificateurs qui ne savent appeler qu'une URL — cas courant en hébergement mutualisé — ou, sur un serveur avec accès SSH, une crontab locale lance `php scripts/cron.php {nom}` (sans jeton ; les paramètres d'URL supplémentaires deviennent `--clé=valeur`). Les noms du Core (`backup`, `log-purge`, `license-check`) et ceux déjà pris sont refusés (journalisé) ; une classe impossible à construire est ignorée. `daily-report` fournit ainsi `auto-validate`. Exigez `"kintai_contract": "^1.8"`.

Depuis le contrat 1.20, le libellé d'une tâche (listé par `php scripts/cron.php`) est trouvé par convention dans vos fichiers `lang/` : `cron_job_{nom}`, tirets remplacés par des soulignés (`cron_job_timeoff_reminders`) ; à défaut, le nom est affiché.

### Sections du profil : `profileSections()` (contrat 1.12)

```php
use kintai\Contract\Extension\ProfileSection;

public function profileSections(): array
{
    return [
        new ProfileSection(
            key: 'directory',
            view: 'team-directory::profile-section',   // rendered with $user (the signed-in user's row)
            flags: ['show_in_directory', 'share_email', 'share_phone', 'share_mobile_phone'],
            order: 10,
        ),
    ];
}
```

Le Core rend votre vue dans le formulaire « Mes informations » du profil, avant son bouton « Enregistrer », tant que votre bundle est actif. À l'enregistrement, il écrit les `flags` déclarés (cases à cocher, `0`/`1` ; un champ absent de la requête garde sa valeur) dans la table `users` — seules les colonnes que le Core ouvre aux bundles sont acceptées (`ProfileSections::WRITABLE_USER_COLUMNS`), le reste est ignoré et journalisé ; gardez vos autres données dans vos propres tables et routes. Placez un champ caché `0` avant chaque case pour que décocher fonctionne. Une clé déjà prise est ignorée ; une exception au rendu retire cette section (journalisé). Le Core n'a aucune section à lui : `team-directory` fournit ainsi les cases de l'annuaire. Exigez `"kintai_contract": "^1.12"`.

### Événements du Core : `eventListeners()` (contrat 1.13)

```php
use kintai\Contract\Event\EmployeeCreated;

public function eventListeners(): array
{
    return [
        EmployeeCreated::class => function (EmployeeCreated $event): void {
            // $event->user (users row, without secrets), $event->storeId (?int), $event->createdBy (?int),
            // $event->source ('form', 'excel_import' or 'api')
        },
    ];
}
```

Le Core annonce ce qui se passe de son côté pour que votre bundle puisse réagir sans que le Core le connaisse. Un écouteur par classe d'événement (`kintai\Contract\Event\…`) ; le reste est ignoré et journalisé. Un écouteur qui lève une exception est journalisé et n'arrête jamais l'action du Core ni les écouteurs des autres bundles. Événements disponibles :

| Événement | Quand | Données |
|---|---|---|
| `EmployeeCreated` | juste après la création d'un compte : formulaire « Nouvel employé », création rapide de l'import Excel, `POST /api/v1/users` | `user`, `storeId` (magasin auquel l'employé a été rattaché, `null` sinon — toujours `null` depuis l'API), `createdBy`, `source` |
| `ShiftSaved` (1.28) | un shift est écrit par le dépôt, quel que soit le chemin (formulaire admin, API, import Excel, échange, reprise d'un shift ouvert) | `shift` (la ligne enregistrée), `before` (la ligne avant modification, `null` pour un shift créé) ; aides `isNew()`, `userId()`, `previousUserId()` (employé à qui le shift a été retiré) |
| `ShiftDeleted` (1.28) | un shift est supprimé, quel que soit le chemin | `shift` (la ligne telle qu'elle était avant la suppression) ; aides `shiftId()`, `userId()` |
| `OpenShiftClosed` (1.17) | un shift publié dans la bourse cesse de l'être (`is_open` 1 → 0) depuis le formulaire de shift ou `PUT /api/v1/shifts/{id}` | `shift` (la ligne enregistrée), `closedBy` |

`hiring-report` crée ainsi le rapport d'embauche de l'employé, et `shift-claim` retire les candidatures en attente d'un shift ouvert fermé. Exigez `"kintai_contract": "^1.13"` (`^1.17` pour `OpenShiftClosed`, `^1.28` pour `ShiftSaved`/`ShiftDeleted`).

### Cartes de statistiques du tableau de bord : `dashboardStats()` (contrat 1.19)

```php
use kintai\Contract\Extension\DashboardStat;

public function dashboardStats(): array
{
    return [
        new DashboardStat('pending_swaps', 'swaps',
            fn(array $context): int => $this->countPendingFor((int) $context['user']['id']),
            icon: '🔄', tone: 'danger', storeFeature: 'swaps', order: 20),
    ];
}
```

Le Core affiche votre carte dans la rangée de statistiques en haut du tableau de bord employé, après ses propres cartes (shifts du jour et à venir), triées par `order`. `value` reçoit le même contexte que les widgets (`user`, `store_ids`, `stores_map`, `today`) et renvoie ce qu'il faut afficher ; `tone` est l'une des valeurs de `DashboardStat::TONES`. Avec `storeFeature`, la carte n'apparaît que si cette fonctionnalité est activée. Une clé déjà prise est ignorée ; une exception retire cette carte (journalisé). Le Core n'a aucune carte à lui pour les bundles : `timeoff` et `shift-swap` fournissent ainsi les leurs. Exigez `"kintai_contract": "^1.19"`.

### Sections du formulaire de shift : `shiftFormSections()` (contrat 1.17)

```php
use kintai\Contract\Extension\ShiftFormSection;

public function shiftFormSections(): array
{
    return [
        new ShiftFormSection(
            key: 'open_shift',
            view: 'shift-claim::shift-form-section',          // rendered with $shift, $mode ('create'|'edit'), $BASE_URL
            fields: ['is_open', 'open_shift_note'],
            actionsView: 'shift-claim::shift-form-actions',   // edit page only, next to "Save"
            storeFeature: 'open_shifts',
        ),
    ];
}
```

Le Core rend votre `view` dans le formulaire de shift (page de création, page de modification et fenêtre de la frise) et, sur la page de modification, votre `actionsView` dans la barre d'actions. Les deux sont **à l'intérieur** du formulaire de shift : un bouton qui vise votre propre route utilise `formaction`/`formmethod` (avec `formnovalidate`) — jamais un `<form>` imbriqué, que les navigateurs ignorent. À l'enregistrement, le Core écrit dans le shift les `fields` déclarés, et eux seuls, parmi les colonnes qu'il ouvre aux bundles (`ShiftFormSections::WRITABLE_SHIFT_COLUMNS` : `is_open`, `open_shift_note`) ; un champ que personne ne déclare est ignoré, donc un shift ne peut pas être ouvert sans le bundle. Avec `storeFeature`, la section n'apparaît que si cette fonctionnalité est activée. Une clé déjà prise est ignorée ; une exception au rendu retire cette section (journalisé). Le Core n'a aucune section à lui : `shift-claim` fournit ainsi les champs et boutons du shift ouvert. Exigez `"kintai_contract": "^1.17"`.

### Fenêtres de page : `pageOverlays()` (contrat 1.27)

```php
use kintai\Contract\Extension\PageOverlay;

public function pageOverlays(): array
{
    return [
        new PageOverlay(
            key: 'planning_check',
            view: 'planning-check::overlay',                         // votre vue namespacée = contenu de la fenêtre
            visibleWhen: fn(array $ctx): bool => /* décision côté serveur : user, now, today, path, store_ids, can() */ true,
            data: fn(array $ctx): array => ['date' => $ctx['today']],
            permission: 'planning_check.submit',
            priority: 10,                                            // plus petit = plus prioritaire
            dismissible: true,                                       // Échap / clic hors fenêtre / [data-overlay-close]
            oncePerSession: false,
            placement: PageOverlay::DIALOG,                          // ou PageOverlay::BAR : barre non bloquante en bas de page
        ),
    ];
}
```

Le Core affiche **une seule** fenêtre à la fois (la plus prioritaire parmi les visibles), sous forme de dialogue accessible
(`role="dialog"`, focus piégé), dans un garde : une exception dans `visibleWhen`, `data` ou la vue la retire et est journalisée.
Elle n'apparaît jamais sur la connexion, l'impression ni l'édition d'un shift. Votre vue doit titrer la fenêtre avec
`id="<?= $overlay_title_id ?>"`. La fermer la masque jusqu'à la page suivante ; le serveur décide si elle revient. Chaque action
de la fenêtre passe par vos propres routes, qui contrôlent la permission et la portée magasin — la fenêtre n'est qu'une
présentation. Exigez `"kintai_contract": "^1.27"`.

### Exports : `exportDatasets()` (contrat 1.30)

```php
use kintai\Contract\Extension\ExportDataset;

public function exportDatasets(): array
{
    return [
        new ExportDataset(
            key: 'coffee_fund_contributions',          // unique, starts with your slug
            label: 'coffee_fund_title',                // translation key
            permission: 'coffee_fund.view',            // needed to export other people's rows
            columns: ['date' => 'coffee_fund_date', 'amount' => 'coffee_fund_amount'],
            provider: $this->app->container()->make(ContributionRows::class),
            selfService: false,                        // true = everyone may export their own rows
        ),
    ];
}
```

Vos données apparaissent dans la page **Exports** en JSON, CSV et Excel. Le fournisseur implémente `ExportRowsProvider` : `rows(ExportQuery $query)` renvoie un tableau par ligne, avec les clés de `columns`. Le Core a déjà vérifié les droits : ne lisez que `$query->storeIds`, `$query->userIds` (`null` = tous les membres) et la période de `$query->from` à `$query->to`. Exigez `"kintai_contract": "^1.30"`.

## Fournisseurs : les données que le Core lit dans votre bundle (contrat 1.9+)

Certaines pages du Core ont besoin de données que possède votre bundle. Au lieu de lire vos tables, le Core interroge un **fournisseur** que votre bundle implémente. Sans fournisseur actif, le Core affiche simplement moins de choses — jamais une erreur.

### Demandes en attente : `pendingRequestsProviders()` (contrat 1.9)

```php
use kintai\Contract\Provider\PendingRequest;
use kintai\Contract\Provider\PendingRequestsProvider;

final class PendingLeaveProvider implements PendingRequestsProvider
{
    public function __construct(private readonly LeaveRepository $leaves) {}

    public function key(): string { return 'timeoff'; }
    public function label(): string { return 'pending_timeoff'; }         // section title (translation key)
    public function emptyLabel(): string { return 'no_pending_request'; }
    public function permission(): string { return 'timeoff.view'; }
    public function storeFeature(): ?string { return 'timeoff'; }
    public function order(): int { return 10; }
    public function manageUrl(): string { return route_url('admin.timeoff'); }

    public function pending(?array $storeIds): array                      // null = every store
    {
        return array_map(fn(array $r) => new PendingRequest(
            id: (int) $r['id'], storeId: (int) $r['store_id'], userId: (int) $r['user_id'], createdAt: $r['created_at'],
            columns: [
                ['label' => 'user', 'value' => (int) $r['user_id'], 'style' => PendingRequest::USER],
                ['label' => 'type', 'value' => $r['type'], 'style' => PendingRequest::BADGE],
                ['label' => 'from', 'value' => $r['start_date']],
            ],
        ), $this->leaves->pendingForStores($storeIds));
    }
}

// In your Bundle class:
public function pendingRequestsProviders(): array
{
    return [new PendingLeaveProvider($this->app->container()->make(LeaveRepository::class))];
}
```

Le Core l'utilise pour la page « Demandes » (une section par fournisseur, un tableau construit à partir de vos colonnes), le compteur « Demandes en attente » du tableau de bord et les alertes de demandes anciennes — uniquement pour les utilisateurs qui détiennent `permission`. Styles de colonne : `TEXT`, `BADGE`, `USER` (identifiant d'utilisateur, affiché comme un nom), `STORE` (identifiant de magasin, affiché comme un nom), `TIME` (`HH:MM`). Renvoyez les demandes dans l'ordre d'affichage. Une exception ne retire que votre section (journalisé). Le Core n'a aucun fournisseur à lui. Exigez `"kintai_contract": "^1.9"`.
L'alerte « demandes anciennes » du tableau de bord gérant les lit aussi : une demande en attente depuis plus de trois jours est listée avec le `label()` de son fournisseur.

### Absences : `absenceProviders()` (contrat 1.10)

```php
use kintai\Contract\Provider\Absence;
use kintai\Contract\Provider\AbsenceProvider;

final class LeaveAbsences implements AbsenceProvider
{
    public function absences(?array $userIds, ?array $storeIds): array   // null = no filter
    {
        return array_map(fn(array $r) => new Absence(
            (int) $r['id'], (int) $r['user_id'], (int) $r['store_id'],
            $r['start_date'], $r['end_date'],                              // Y-m-d, end included
            $r['type'], $r['status'],                                      // Absence::APPROVED, PENDING, REFUSED…
        ), $this->leaves->find($userIds, $storeIds));
    }
}
```

Renvoyez les absences de **tous** les statuts : le Core filtre lui-même dates et statuts. Il s'en sert pour signaler un shift planifié pendant une absence approuvée, pour afficher les absences sur le planning, dans le flux iCal de l'employé et dans les statistiques d'absentéisme. Les absences de tous les fournisseurs déclarés s'additionnent ; un fournisseur en échec est ignoré (journalisé). Sans aucun fournisseur (`timeoff` désactivé ou désinstallé), le Core ne voit aucune absence. Exigez `"kintai_contract": "^1.10"`.

### Présence : `attendanceProviders()` (contrat 1.11)

```php
use kintai\Contract\Provider\Attendance;
use kintai\Contract\Provider\AttendanceProvider;

final class ClockAttendance implements AttendanceProvider
{
    public function attendance(?array $userIds, ?array $storeIds, ?string $from = null, ?string $to = null): array
    {
        return array_map(fn(array $r) => new Attendance(
            (int) $r['id'], (int) $r['user_id'], (int) $r['store_id'],
            $r['shift_date'],                  // Y-m-d, the day worked ($from/$to filter on it, inclusive)
            $r['clock_in'],                    // Y-m-d H:i:s
            $r['clock_out'],                   // Y-m-d H:i:s, or null while still clocked in
        ), $this->clocks->find($userIds, $storeIds, $from, $to));
    }
}
```

Le Core l'utilise sur le tableau de bord gérant (pointages restés ouverts, retards comparés au shift planifié). Les entrées de tous les fournisseurs déclarés s'additionnent ; un fournisseur en échec est ignoré (journalisé). Sans aucun fournisseur (`timeclock` désactivé ou désinstallé), le Core ne voit aucun pointage. Exigez `"kintai_contract": "^1.11"`.

### Ventes : `salesProviders()` (contrat 1.14)

```php
use kintai\Contract\Provider\DailySales;
use kintai\Contract\Provider\SalesProvider;

final class ReportSales implements SalesProvider
{
    public function dailySales(int $storeId, string $from, string $to, ?array $statuses = null): array
    {
        return array_map(fn(array $r) => new DailySales(
            $r['report_date'],                 // Y-m-d ($from/$to inclusive)
            $r['status'],                      // filter on $statuses (when given) before anything else
            (float) $r['sales_total'],         // the day's value, not a running total
            (float) $r['labor_cost'],
            (int) $r['customer_count'],
            (float) $r['waste_total'],
        ), $this->reports->forStore($storeId, $from, $to, $statuses));
    }
}
```

Le Core le lit pour la page de rentabilité d'un magasin, et les bundles le lisent via `kintai\Contract\Services\Sales` (`dailySales($storeId, $from, $to, $statuses)` renvoie des lignes triées par date : `report_date`, `status`, `sales_total`, `labor_cost`, `customer_count`, `waste_total`) — `salary-report` pré-remplit ainsi son total des ventes. Si vos données sont saisies en cumul, convertissez-les vous-même en valeurs du jour, après le filtre sur les statuts. Les jours de tous les fournisseurs déclarés sont fusionnés ; un fournisseur en échec est ignoré (journalisé). Sans aucun fournisseur actif, il n'y a pas de ventes et le Core masque la page de rentabilité du magasin. `daily-report` est le fournisseur de ventes. Exigez `"kintai_contract": "^1.14"`.

### Échanges de shifts : `swapProviders()` (contrat 1.18)

```php
use kintai\Contract\Provider\Swap;
use kintai\Contract\Provider\SwapProvider;

final class RequestSwaps implements SwapProvider
{
    public function swaps(?array $storeIds, ?string $from = null, ?string $to = null): array
    {
        return array_map(fn(array $r) => new Swap(
            (int) $r['id'], (int) $r['store_id'],
            (int) $r['requester_id'], (int) $r['target_user_id'],
            $r['created_at'],                  // Y-m-d H:i:s ($from/$to filter on its date, inclusive)
            $r['status'],                      // every status, the Core filters what it needs
        ), $this->requests->find($storeIds, $from, $to));
    }
}
```

Le Core compte avec lui les échanges d'un employé (colonne « Échanges » du rapport du personnel d'un magasin, page de statistiques de l'employé). Les échanges de tous les fournisseurs déclarés sont fusionnés ; un fournisseur en échec est ignoré (journalisé). Sans aucun fournisseur (`shift-swap` désactivé ou désinstallé), il n'y a aucun échange à compter. Exigez `"kintai_contract": "^1.18"`.

---
Voir aussi : [Structure d’un bundle](Structure-d-un-bundle), [Sécurité d’un bundle](Securite-d-un-bundle)
