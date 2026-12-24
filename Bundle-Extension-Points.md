# Bundle Extension Points

🌐 **English** · [Français](Points-d-extension-des-bundles) · [日本語](バンドルの拡張ポイント)

**Who:** bundle authors. Everything a bundle can add to Kintai: menu entries, permissions, widgets, notifications, scheduled jobs, and more. Read only the section you need.

## Extension points (contract 1.1+)

The Core never names a bundle: a bundle **declares** what it adds to the interface by overriding methods of its
entry class, and the Core renders it. Each bundle is queried in isolation — an exception or a value of the wrong
type drops its contribution and is logged, the page keeps working. Require `"kintai_contract": "^1.1"` to use them.

### Navigation: `navigation()`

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

An entry is shown only when the current role has a route, holds the permission declared on that route, and — if
`storeFeature` is set — has that feature enabled. Users can hide it from their navigation preferences.

### Permissions: `permissions()` (contract 1.2)

```php
public function permissions(): array
{
    return [
        'timeoff' => ['view', 'create', 'update', 'delete', 'approve'],  // category => actions
    ];
}
```

Each `category.action` pair becomes a permission key you can put on your routes (`permission: 'timeoff.approve'`)
and that Owners grant from the Roles page while your bundle is active. Names are lowercase `snake_case`. The Core
categories (`employees`, `shifts`, `stores`, `payroll`) can't be redefined, and a category already declared by
another bundle is ignored (logged). The Roles page labels a category with the translation key
`perm_category_{category}` and an action with the Core's label for the common actions (`view`, `create`, `update`,
`delete`, `approve`, …), otherwise with the action name itself as a translation key — ship those keys in your
bundle's `lang/`. Disabling the bundle hides the category from the Roles page but keeps the grants in the
database, so re-enabling it restores them. On the bundle's first install (setup assistant or catalogue), every
declared permission is granted to the Manager role, which uses it on its own stores; updates grant nothing again, so a
right the Owner withdrew stays withdrawn. Require `"kintai_contract": "^1.2"`.

### Per-store features: `storeFeatures()` (contract 1.3)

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

While your bundle is active, each feature is offered as a switch in the "Features" card of the store form. Check
it on your employee pages with `HasStoreFeatureCheck::assertFeature($request, 'timeoff')`, and give the same key
as `storeFeature` to your `NavItem`s so they disappear for stores that turned it off. A store that has never saved
its features has every feature on; disabling your bundle keeps each store's choice, so re-enabling it restores
them. A key already declared by the Core or another bundle is ignored (logged). Require
`"kintai_contract": "^1.3"`.

### Dashboard widgets: `dashboardWidgets()` (contract 1.4)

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

Your widgets are listed in the dashboard's "Customize" panel (on by default) and rendered after the Core's own
widgets, full width, until the user moves or resizes them (each user's order and widths are saved; a widget the user
never placed goes last), for users holding `permission` whose stores have `storeFeature` on. `data` receives the context: `user`,
`store_ids` (the stores the manager handles, or the employee's own stores), `managed_store_ids` (`null` = every
store, manager side), `stores_map` (id => name) and `today`. Load only what the widget shows — `data` runs on every
dashboard view. An exception in `data` or in the view removes that widget only (logged). Render a full card
(`<div class="card card--mt">…</div>`). Core keys can't be reused. A bundle that takes over a widget the Core used
to render keeps its key so users keep their choices (`notebook` kept `team_notes`, `timeoff` kept `pending_timeoff`,
`shift-swap` kept `pending_swaps` and `timeclock` kept `timeclocks_today` and `timeclock` when they were extracted).
Require `"kintai_contract": "^1.4"`.

A manager can also add their own `EMPLOYEE` widgets to the manager dashboard (off by default, offered in "Add a widget",
never the other way round). There the widget is stored under the key `emp_{key}`, and its `data` receives the same
context as on the employee dashboard: the manager's own `store_ids`, with `managed_store_ids` set to `null`. This is
why widget keys are limited to 41 characters.

#### Size and refresh (contract 1.26)

The grid has 12 columns. Declare how your widget should look with optional arguments (the defaults keep the previous
behaviour: full width, height of the content, never refreshed):

```php
new DashboardWidget(key: 'team_notes', /* … */ defaultWidth: 4, defaultHeight: 2, minWidth: 3, maxWidth: 8, refreshInterval: 120)
```

`defaultWidth` is in columns (1–12), `defaultHeight` is a minimum in rows (1–6), `minWidth`/`maxWidth` bound what the user
can choose, `refreshInterval` is in seconds (0 = never, otherwise at least 15). Design the view for narrow cards (3–4 columns:
truncate lists, link to "see all") as well as wide ones.

### View variables: `viewVariables()` (contract 1.5)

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

Use it for the few values your navigation or layout needs on every page — typically the counter named in a
`NavItem`'s `badge`. Each function runs on every authenticated page, so keep it to one cheap query. Names are
lowercase `snake_case`, preferably prefixed with your bundle's name; Core names (`auth_user`, `managed_store_ids`,
`store_features`, …) and names already declared by another bundle are refused, and an exception drops that variable
only (logged). `messaging` shares `unread_messages_count` and `daily-report` `daily_report_staff_stores` this way;
the Core computes none of them itself. Require `"kintai_contract": "^1.5"`.

### Action links: `actions()` (contract 1.6)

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

Slots and the context each one passes to `url`:

| Slot | Where | Context |
|---|---|---|
| `Action::EMPLOYEE_ROW` | "⋮" menu of a row of the staff list | `user_id`, `store_id` (main store) |
| `Action::EMPLOYEE_STORE` | "Reports" card of the employee form, once per store | `user_id`, `store_id`, `store_name` |
| `Action::STORE_REPORT` | Header of a store's employee report | `store_id` |
| `Action::STORE_REPORT_ROW` | Row of a store's employee report, and header of that employee's stats page | `store_id`, `user_id`, `period` |
| `Action::SHIFTS_EMPLOYEE` | Employee schedule toolbar (list, calendar, day) | none |

The Core renders the link in the slot's own style, only for users holding `permission` and, if `storeFeature` is set,
with that feature on. A key already used in the slot is ignored; an exception in `url` drops that link (logged).
The Core adds no link of its own: `shift-swap` ships "Request a swap" this way. Require
`"kintai_contract": "^1.6"`.

### Notifications and activity log labels (contract 1.7)

```php
public function notificationTypes(): array
{
    return ['timeoff_approved' => '✓', 'timeoff_refused' => '✗'];   // type => icon
}
```

Declare the types of the notifications your bundle creates, with their icon; the label is the translation
`notif_{type}` from your bundle's `lang/` files. Core types can't be redefined. Notifications already received keep
their translated label when your bundle is disabled, as long as the translation exists.

Activity log entries you write (`AuditLogger`) get their label the same way: ship `audit_{action}` in your `lang/`
files, dots and dashes replaced by underscores (`timeoff.approved` → `audit_timeoff_approved`). Require
`"kintai_contract": "^1.7"` for `notificationTypes()`; the translation conventions need nothing.

### Notification types: category, channels, automatic "read" (contract 1.23)

```php
public function notificationTypes(): array
{
    return [
        'timeoff_approved' => [
            'icon'           => '✓',
            'category'       => 'requests',                       // planning | requests | messages | reports | system
            'channels'       => ['push' => true, 'email' => true], // defaults of the users' preferences
            'reference_type' => 'timeoff',                         // object designated by the id given to notify()
        ],
        'timeoff_refused' => '✗',                                  // old format: still accepted
    ];
}
```

The enriched format groups the type in the user's notification preferences (profile › Notifications) and sets the
**defaults** of the push and e-mail columns; a user's own choice always wins, and the bell always receives everything.
The old `type => icon` format gets the category `system`, push on, e-mail off and no `reference_type`. A malformed
declaration is ignored and logged, it never prevents the bundle from loading.

Always give `notify()` a **precise link** (the item itself, not the list) and the id of the object as `referenceId`:

```php
$this->notifications->notify($userId, 'timeoff_approved', 'notif_timeoff_approved_body', ['name' => $name], $request->id, route_url('timeoff.show', ['id' => $request->id]));
```

When a user opens the detail page of that object, mark its notifications as read:

```php
$this->notifications->markReadFor($currentUserId, 'timeoff', $request->id);   // an id or a list of ids
```

`markReadFor()` is on `kintai\Contract\Services\NotificationService`; it never throws, so a failure cannot prevent the page
from being displayed. The `referenceType` is the one declared by the type. Require `"kintai_contract": "^1.23"`.

When the bundle has no detail page, link to the list with `?highlight={id}` and give the matching `.data-table` row the
class `tr--highlight` (Core styling), then call `markReadFor()` for the rows displayed.

### Scheduled jobs: `cronJobs()` (contract 1.8)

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

While your bundle is active, an external scheduler (cron-job.org, a server crontab…) runs the job by calling
`/cron/run/{name}` with a cron token the Owner created — preferably in the `Authorization: Bearer <token>` header,
since a `?token=` query string ends up in web server access logs; `?token=` stays accepted for schedulers that can
only call a URL — typical on shared hosting — or, on a server with SSH access, a local crontab runs `php scripts/cron.php {name}` (no token; extra
URL parameters become `--key=value`). Core names (`backup`,
`log-purge`, `license-check`) and names already taken are refused (logged); a class that can't be built is skipped.
`daily-report` ships `auto-validate` this way. Require `"kintai_contract": "^1.8"`.

Since contract 1.20, a job's label (listed by `php scripts/cron.php`) is found by convention in your `lang/` files:
`cron_job_{name}` with dashes turned into underscores (`cron_job_timeoff_reminders`); without it, the name is shown.

### Profile sections: `profileSections()` (contract 1.12)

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

The Core renders your view inside the "My information" form of the profile, before its "Save" button, while your
bundle is active. On save, it writes the `flags` you declared (checkboxes, `0`/`1`, a field missing from the request
keeps its value) into the `users` table — only columns the Core opens to bundles are accepted
(`ProfileSections::WRITABLE_USER_COLUMNS`), anything else is ignored and logged; keep other data in your own tables
and routes. Ship a hidden `0` field before each checkbox so unchecking works. A key already taken is ignored; an
exception while rendering drops that section (logged). The Core has no section of its own: `team-directory` ships
the directory checkboxes this way. Require `"kintai_contract": "^1.12"`.

### Core events: `eventListeners()` (contract 1.13)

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

The Core announces what happens on its side so your bundle can react without the Core knowing about it. One listener
per event class (`kintai\Contract\Event\…`); anything else is ignored and logged. A listener that throws is logged and
never stops the Core action nor the other bundles' listeners. Available events:

| Event | When | Data |
|---|---|---|
| `EmployeeCreated` | right after an account is created: "New employee" form, Excel import quick-create, `POST /api/v1/users` | `user`, `storeId` (store the employee was assigned to, `null` if none — always `null` from the API), `createdBy`, `source` |
| `ShiftSaved` (1.28) | a shift is written by the repository, whatever the path (admin form, API, Excel import, swap, open-shift claim) | `shift` (the saved row), `before` (the row before the change, `null` for a new shift); helpers `isNew()`, `userId()`, `previousUserId()` (employee the shift was taken from) |
| `ShiftDeleted` (1.28) | a shift is deleted, whatever the path | `shift` (the row as it was before deletion); helpers `shiftId()`, `userId()` |
| `OpenShiftClosed` (1.17) | a shift published to the open-shift board stops being so (`is_open` 1 → 0) from the shift form or `PUT /api/v1/shifts/{id}` | `shift` (the saved row), `closedBy` |

`hiring-report` creates the employee's hiring report this way, and `shift-claim` withdraws the pending claims of a
closed open shift. Require `"kintai_contract": "^1.13"` (`^1.17` for `OpenShiftClosed`, `^1.28` for `ShiftSaved`/`ShiftDeleted`).

### Dashboard stat cards: `dashboardStats()` (contract 1.19)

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

The Core shows your card in the stat row at the top of the employee dashboard, after its own cards (today's and
upcoming shifts), sorted by `order`. `value` receives the same context as dashboard widgets (`user`, `store_ids`,
`stores_map`, `today`) and returns what to display; `tone` is one of `DashboardStat::TONES`. With `storeFeature`, the
card only shows when that feature is on. A key already taken is ignored; an exception drops that card (logged).
The Core has no card of its own for bundles: `timeoff` and `shift-swap` ship theirs this way. Require
`"kintai_contract": "^1.19"`.

### Shift form sections: `shiftFormSections()` (contract 1.17)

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

The Core renders your `view` inside the shift form (create page, edit page and the timeline's dialog) and, on the
edit page, your `actionsView` in the action bar. Both sit **inside** the shift form: a button that targets your own
route uses `formaction`/`formmethod` (with `formnovalidate`) — never a nested `<form>`, which browsers ignore. On save,
the Core writes the `fields` you declared into the shift, and only those, among the columns it opens to bundles
(`ShiftFormSections::WRITABLE_SHIFT_COLUMNS`: `is_open`, `open_shift_note`); a field nobody declares is ignored, so a
shift cannot be opened without the bundle. With `storeFeature`, the section only shows when that feature is on. A key
already taken is ignored; an exception while rendering drops that section (logged). The Core has no section of its
own: `shift-claim` ships the open-shift fields and buttons this way. Require `"kintai_contract": "^1.17"`.

### Page overlays: `pageOverlays()` (contract 1.27)

```php
use kintai\Contract\Extension\PageOverlay;

public function pageOverlays(): array
{
    return [
        new PageOverlay(
            key: 'planning_check',
            view: 'planning-check::overlay',                         // your namespaced view = the window's content
            visibleWhen: fn(array $ctx): bool => /* decide server-side: user, now, today, path, store_ids, can() */ true,
            data: fn(array $ctx): array => ['date' => $ctx['today']],
            permission: 'planning_check.submit',
            priority: 10,                                            // smaller = more prioritary
            dismissible: true,                                       // Esc / click outside / [data-overlay-close]
            oncePerSession: false,
            placement: PageOverlay::DIALOG,                          // or PageOverlay::BAR: a non-blocking bar at the bottom of the page
        ),
    ];
}
```

The Core shows **one** overlay at a time (the most prioritary visible one), as an accessible dialog (`role="dialog"`, focus
trapped), in a guard: an exception in `visibleWhen`, `data` or the view removes it and is logged. It never appears on the
sign-in, print or shift-edit pages. Your view must title the window with `id="<?= $overlay_title_id ?>"`. Closing hides it
until the next page; the server decides whether it comes back. Every action of the window goes through your own routes, which
check the permission and the store scope — the overlay is only a presentation. Require `"kintai_contract": "^1.27"`.

### Exports: `exportDatasets()` (contract 1.30)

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

Your data appears on the **Exports** page as JSON, CSV and Excel. The provider implements `ExportRowsProvider`: `rows(ExportQuery $query)` returns one array per row, with the keys of `columns`. The Core has already checked the rights: read only `$query->storeIds`, `$query->userIds` (`null` = every member) and the `$query->from` to `$query->to` period. Require `"kintai_contract": "^1.30"`.

## Providers: data the Core reads from your bundle (contract 1.9+)

Some Core pages need data your bundle owns. Instead of reading your tables, the Core asks a **provider** your bundle
implements. Without an active provider the Core simply shows less — never an error.

### Pending requests: `pendingRequestsProviders()` (contract 1.9)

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

The Core uses it for the "Requests" page (one section per provider, a table built from your columns), the
dashboard's "Pending requests" counter and stale-request alerts — only for users holding `permission`. Column
styles: `TEXT`, `BADGE`, `USER` (user id, shown as a name), `STORE` (store id, shown as a name), `TIME` (`HH:MM`).
Return requests in display order. An exception drops your section only (logged). The Core has no provider of its
own. Require `"kintai_contract": "^1.9"`.
The manager dashboard's "stale requests" alert also reads them: a request pending for more than three days is
listed with its provider's `label()`.

### Absences: `absenceProviders()` (contract 1.10)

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

Return absences of **every** status: the Core filters dates and statuses itself. It uses them to flag a shift
planned during an approved absence, to show absences on the schedule, in the employee's iCal feed and in the
absenteeism statistics. Absences of every declared provider are added up; a failing provider is skipped (logged).
Without any provider (`timeoff` disabled or uninstalled), the Core sees no absence. Require
`"kintai_contract": "^1.10"`.

### Attendance: `attendanceProviders()` (contract 1.11)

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

The Core uses it on the manager dashboard (clock-ins left open, late arrivals compared with the planned shift).
Entries of every declared provider are added up; a failing provider is skipped (logged). Without any provider
(`timeclock` disabled or uninstalled), the Core sees no clock-in. Require `"kintai_contract": "^1.11"`.

### Sales: `salesProviders()` (contract 1.14)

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

The Core reads it for a store's profitability page, and bundles read it through `kintai\Contract\Services\Sales`
(`dailySales($storeId, $from, $to, $statuses)` returns rows sorted by date: `report_date`, `status`, `sales_total`,
`labor_cost`, `customer_count`, `waste_total`) — `salary-report` pre-fills its sales total this way. If your data is
entered as running totals, convert it to the day's values yourself, after the status filter. Days of every declared
provider are merged; a failing provider is skipped (logged). Without any active provider there are no sales, and the
Core hides a store's profitability page. `daily-report` is the sales provider. Require `"kintai_contract": "^1.14"`.

### Shift swaps: `swapProviders()` (contract 1.18)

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

The Core counts an employee's swaps with it ("Swaps" column of a store's employee report, employee stats page).
Swaps of every declared provider are merged; a failing provider is skipped (logged). Without any provider (`shift-swap`
disabled or uninstalled), there is no swap to count. Require `"kintai_contract": "^1.18"`.

---
See also: [Bundle Structure](Bundle-Structure), [Bundle Security](Bundle-Security)
