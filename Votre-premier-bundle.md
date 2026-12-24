# Votre premier bundle

🌐 [English](Your-First-Bundle) · **Français** · [日本語](はじめてのバンドル)

**Pour qui :** les développeurs qui écrivent leur premier bundle. Vous allez construire une cagnotte café : qui a mis de l’argent, et combien possède chaque magasin. Faites d’abord le [démarrage rapide](Creer-un-bundle#démarrage-rapide), et comptez environ une heure.

Le code terminé est dans [`examples/kintai-bundle-coffee-fund`](https://github.com/AudricSan/Kintai/tree/develop/examples/kintai-bundle-coffee-fund). Le code de cette page en est copié.

## 1. Créer le bundle

Depuis le dossier de Kintai :

```bash
php scripts/new-bundle.php coffee-fund --name="Coffee fund" --dir=.. --author=votre-login-github
php vendor/bin/phpunit -c ../kintai-bundle-coffee-fund/phpunit.xml
```

Les tests passent : vous avez un bundle qui fonctionne, avec une entrée de menu, une permission et une page vide. Tous les chemins ci-dessous partent de `kintai-bundle-coffee-fund`.

## 2. Créer la table

Créez `database/migrations/2026_12_24_000001_create_coffee_fund_contributions_table.php`. La date au début du nom fixe l’ordre d’exécution des migrations.

```php
<?php

declare(strict_types=1);

namespace kintai\Database\Migrations;

use Illuminate\Database\Schema\Blueprint;
use kintai\Contract\Database\Migration;

return new class($this->capsule) extends Migration {
    public function up(): void
    {
        // A migration can be replayed after an uninstall, which keeps the tables: always check first.
        if ($this->schema()->hasTable('coffee_fund_contributions')) {
            return;
        }

        $this->schema()->create('coffee_fund_contributions', function (Blueprint $table) {
            $table->increments('id');
            $table->integer('store_id');
            $table->integer('user_id');
            $table->decimal('amount', 10, 2);
            $table->string('note', 200)->nullable();
            $table->timestamp('created_at')->useCurrent();

            $table->index('store_id');
            $table->foreign('store_id')->references('id')->on('stores')->onDelete('cascade');
            $table->foreign('user_id')->references('id')->on('users')->onDelete('cascade');
        });
    }

    public function down(): void
    {
        $this->schema()->dropIfExists('coffee_fund_contributions');
    }
};
```

## 3. Lire et écrire les données

Créez le modèle, `src/Models/Contribution.php` :

```php
<?php

declare(strict_types=1);

namespace kintai\Bundles\Installed\CoffeeFund\Models;

use Illuminate\Database\Eloquent\Model;

final class Contribution extends Model
{
    protected $table = 'coffee_fund_contributions';
    protected $guarded = [];
    public $timestamps = false;
}
```

Puis le dépôt de données (*repository*), seul endroit qui interroge la table. D’abord son interface, `src/Repositories/ContributionRepositoryInterface.php` :

```php
<?php

declare(strict_types=1);

namespace kintai\Bundles\Installed\CoffeeFund\Repositories;

interface ContributionRepositoryInterface
{
    /**
     * @param int[]|null $storeIds null = every store, [] = no store at all
     * @return list<array<string, mixed>> newest first
     */
    public function forStores(?array $storeIds): array;

    /** @return array<string, mixed>|null */
    public function find(int $id): ?array;

    /**
     * @param array{store_id: int, user_id: int, amount: float, note: ?string, created_at: string} $data
     * @return array<string, mixed> the saved row, with its id
     */
    public function add(array $data): array;

    public function delete(int $id): void;
}
```

Ensuite `src/Repositories/DatabaseContributionRepository.php` :

```php
<?php

declare(strict_types=1);

namespace kintai\Bundles\Installed\CoffeeFund\Repositories;

use kintai\Bundles\Installed\CoffeeFund\Models\Contribution;

final class DatabaseContributionRepository implements ContributionRepositoryInterface
{
    public function forStores(?array $storeIds): array
    {
        $query = Contribution::query()->orderByDesc('created_at')->orderByDesc('id');
        if ($storeIds !== null) {
            $query->whereIn('store_id', $storeIds);
        }

        return array_values($query->get()->toArray());
    }

    public function find(int $id): ?array
    {
        return Contribution::query()->find($id)?->toArray();
    }

    public function add(array $data): array
    {
        return Contribution::query()->create($data)->toArray();
    }

    public function delete(int $id): void
    {
        Contribution::query()->whereKey($id)->delete();
    }
}
```

`null` et `[]` n’ont pas le même sens ici : tous les magasins, et aucun magasin. C’est important à l’étape 6.

## 4. Déclarer ce que le bundle ajoute

Remplacez `src/CoffeeFundBundle.php`. Il enregistre maintenant le dépôt de données et déclare une seconde permission, `manage` :

```php
<?php

declare(strict_types=1);

namespace kintai\Bundles\Installed\CoffeeFund;

use kintai\Bundles\Installed\CoffeeFund\Repositories\ContributionRepositoryInterface;
use kintai\Bundles\Installed\CoffeeFund\Repositories\DatabaseContributionRepository;
use kintai\Contract\Bundle;
use kintai\Contract\Extension\NavItem;

final class CoffeeFundBundle extends Bundle
{
    public function getName(): string
    {
        return 'coffee-fund';
    }

    public function getVersion(): string
    {
        return '0.1.0';
    }

    public function getLabel(): string
    {
        return __('bundle_coffee_fund');
    }

    public function getDescription(): string
    {
        return __('bundle_coffee_fund_desc');
    }

    public function register(): void
    {
        $this->app->container()->singleton(ContributionRepositoryInterface::class, fn() => new DatabaseContributionRepository());
        $this->loadViewsFrom($this->getPath() . '/Views', 'coffee-fund');
        $this->loadRoutesFrom($this->getPath() . '/routes.php');
        $this->loadAssetsFrom('public');
    }

    /** Menu entry. The label is one of the bundle's translation keys. */
    public function navigation(): array
    {
        return [
            new NavItem('coffee_fund', NavItem::MAIN, 'coffee_fund', 'coffee.fund.index', 'coffee.fund.index', 'clipboard', activePaths: ['/coffee-fund']),
        ];
    }

    /** Declares "coffee_fund.view" and "coffee_fund.manage", used in routes.php and listed on the Roles page. */
    public function permissions(): array
    {
        return ['coffee_fund' => ['view', 'manage']];
    }
}
```

## 5. Ajouter les routes

Remplacez `routes.php` :

```php
<?php

declare(strict_types=1);

use kintai\Bundles\Installed\CoffeeFund\Controllers\Api\ContributionController;
use kintai\Bundles\Installed\CoffeeFund\Controllers\Web\CoffeeFundController;
use kintai\Contract\Http\Middleware\ApiAuthMiddleware;
use kintai\Contract\Http\Middleware\ApiPermissionMiddleware;
use kintai\Contract\Http\Middleware\AuthMiddleware;
use kintai\Contract\Http\Middleware\PermissionMiddleware;

/** @var kintai\Contract\Http\Router $router */
/** @var kintai\Contract\Container $container */

// Both middlewares are required: without them the page answers 403 to everyone (up to 0.3.16, it was open to everyone).
// tests/ContractTest.php checks every route of this file.
$router->group('/coffee-fund', function ($r) {
    $r->get('', [CoffeeFundController::class, 'index'], name: 'coffee_fund.index', permission: 'coffee_fund.view');
    $r->post('', [CoffeeFundController::class, 'store'], name: 'coffee_fund.store', permission: 'coffee_fund.manage');
    $r->post('/{id}/delete', [CoffeeFundController::class, 'destroy'], name: 'coffee_fund.delete', permission: 'coffee_fund.manage');
}, middleware: [AuthMiddleware::class, PermissionMiddleware::class]);

$router->group('/api/v1/coffee-fund', function ($r) {
    $r->get('/contributions', [ContributionController::class, 'index'], name: 'api.v1.coffee_fund.contributions', permission: 'coffee_fund.view');
}, middleware: [ApiAuthMiddleware::class, ApiPermissionMiddleware::class]);
```

`permission:` ne fait que nommer le droit nécessaire. Ce sont les deux middlewares qui le vérifient.

## 6. Écrire le contrôleur

Remplacez `src/Controllers/Web/CoffeeFundController.php` :

```php
<?php

declare(strict_types=1);

namespace kintai\Bundles\Installed\CoffeeFund\Controllers\Web;

use kintai\Bundles\Installed\CoffeeFund\Repositories\ContributionRepositoryInterface;
use kintai\Contract\Auth\PermissionService;
use kintai\Contract\Data\StoreRepositoryInterface;
use kintai\Contract\Data\UserRepositoryInterface;
use kintai\Contract\Exceptions\NotFoundException;
use kintai\Contract\Http\Concerns\HasAdminAccess;
use kintai\Contract\Http\Request;
use kintai\Contract\Http\Response;
use kintai\Contract\Services\AuditLogger;
use kintai\Contract\View\ViewRenderer;

final class CoffeeFundController
{
    use HasAdminAccess;

    public function __construct(
        private readonly ViewRenderer $view,
        private readonly ContributionRepositoryInterface $contributions,
        private readonly StoreRepositoryInterface $stores,
        private readonly UserRepositoryInterface $users,
        private readonly PermissionService $permissions,
        private readonly AuditLogger $auditLogger,
    ) {}

    /** GET /coffee-fund */
    public function index(Request $request): Response
    {
        // null = every store, an array = only these ones. Never write "?? []" here: it would turn "every" into "none".
        $storeIds = $this->managedIds($request);
        $user     = $request->getAttribute('auth_user') ?? [];

        $stores = [];
        foreach ($this->availableStores($storeIds) as $store) {
            $stores[(int) $store['id']] = $store + ['total' => 0.0];
        }

        $rows = [];
        foreach ($this->contributions->forStores($storeIds) as $row) {
            $storeId = (int) $row['store_id'];
            if (!isset($stores[$storeId])) {
                continue;
            }
            $stores[$storeId]['total'] += (float) $row['amount'];

            $contributor = $this->users->findById((int) $row['user_id']);
            $rows[] = $row + [
                'store'       => $stores[$storeId],
                'contributor' => trim(($contributor['first_name'] ?? '') . ' ' . ($contributor['last_name'] ?? '')),
                'can_delete'  => $this->permissions->can($user, 'coffee_fund.manage', $storeId),
            ];
        }

        return Response::html($this->view->render('coffee-fund::index', [
            'title'          => __('coffee_fund_title'),
            'stores'         => $stores,
            'manage_stores'  => array_filter($stores, fn(array $s): bool => $this->permissions->can($user, 'coffee_fund.manage', (int) $s['id'])),
            'contributions'  => $rows,
        ], 'layout.app'));
    }

    /** POST /coffee-fund */
    public function store(Request $request): Response
    {
        $storeId = (int) $request->post('store_id', 0);
        $this->assertStoreAccess($request, $storeId);

        $amount = (float) str_replace(',', '.', (string) $request->post('amount', ''));
        if ($amount <= 0 || $this->stores->findById($storeId) === null) {
            return Response::redirect(route_url('coffee_fund.index') . '?error=invalid');
        }

        $userId = (int) ($request->getAttribute('auth_user')['id'] ?? 0);
        $note   = mb_substr(trim((string) $request->post('note', '')), 0, 200);
        $saved  = $this->contributions->add([
            'store_id'   => $storeId,
            'user_id'    => $userId,
            'amount'     => $amount,
            'note'       => $note !== '' ? $note : null,
            'created_at' => date('Y-m-d H:i:s'),
        ]);
        $this->auditLogger->log($request, 'coffee_fund.contribution_added', 'coffee_fund_contribution', (int) $saved['id'], ['amount' => $amount], $storeId, $userId);

        return Response::redirect(route_url('coffee_fund.index') . '?success=added');
    }

    /** POST /coffee-fund/{id}/delete */
    public function destroy(Request $request): Response
    {
        $contribution = $this->contributions->find((int) $request->param('id'));
        if ($contribution === null) {
            throw new NotFoundException(__('coffee_fund_not_found'));
        }
        // The route checks the permission. This checks that it covers the store of this very row.
        $this->assertStoreAccess($request, (int) $contribution['store_id']);

        $this->contributions->delete((int) $contribution['id']);
        $this->auditLogger->log($request, 'coffee_fund.contribution_deleted', 'coffee_fund_contribution', (int) $contribution['id'], [], (int) $contribution['store_id']);

        return Response::redirect(route_url('coffee_fund.index') . '?success=deleted');
    }
}
```

Un gérant ne s’occupe souvent que de certains magasins. La route vérifie qu’il peut gérer une cagnotte *quelque part*. `assertStoreAccess()` vérifie qu’il peut gérer *celle de ce magasin*. Il faut les deux : [Sécurité d’un bundle](Securite-d-un-bundle) explique pourquoi.

`routes.php` cite aussi un contrôleur d’API. Copiez [`ContributionController.php`](https://github.com/AudricSan/Kintai/blob/develop/examples/kintai-bundle-coffee-fund/src/Controllers/Api/ContributionController.php) dans `src/Controllers/Api/`.

## 7. Ajouter la vue et les traductions

Copiez ces fichiers depuis l’exemple :

- [`Views/index.php`](https://github.com/AudricSan/Kintai/blob/develop/examples/kintai-bundle-coffee-fund/Views/index.php), la page : totaux, formulaire et liste
- [`public/css/coffee-fund.css`](https://github.com/AudricSan/Kintai/blob/develop/examples/kintai-bundle-coffee-fund/public/css/coffee-fund.css)
- [`lang/en.json`, `lang/fr.json` et `lang/ja.json`](https://github.com/AudricSan/Kintai/tree/develop/examples/kintai-bundle-coffee-fund/lang)

Trois points à remarquer dans la vue :

- chaque valeur passe par `htmlspecialchars()` ;
- chaque formulaire contient `csrf_field()`, sinon Kintai le refuse ;
- la confirmation de suppression est un attribut `data-confirm`, pas un `onclick`.

## 8. L’essayer

```bash
php scripts/dev-bundle.php ../kintai-bundle-coffee-fund --watch
```

Rechargez Kintai et ouvrez **Cagnotte café** dans le menu. Ajoutez une contribution : le total du magasin change. Ouvrez ensuite <http://127.0.0.1:8000/coffee-fund> dans une fenêtre privée : vous arrivez sur la page de connexion.

## 9. Tester la règle qui compte

Le gérant du magasin 1 ne doit jamais toucher à l’argent du magasin 2. Créez `tests/Controllers/CoffeeFundControllerTest.php` :

```php
<?php

declare(strict_types=1);

namespace kintai\Tests\Bundles\CoffeeFund\Controllers;

use kintai\Bundles\Installed\CoffeeFund\Controllers\Web\CoffeeFundController;
use kintai\Bundles\Installed\CoffeeFund\Repositories\ContributionRepositoryInterface;
use kintai\Contract\Auth\PermissionService;
use kintai\Contract\Data\StoreRepositoryInterface;
use kintai\Contract\Data\UserRepositoryInterface;
use kintai\Contract\Exceptions\ForbiddenException;
use kintai\Contract\Http\Request;
use kintai\Contract\Services\AuditLogger;
use kintai\Contract\View\ViewRenderer;
use PHPUnit\Framework\TestCase;

/** A manager of store 1 must never touch the money of store 2. */
final class CoffeeFundControllerTest extends TestCase
{
    protected function tearDown(): void
    {
        $_POST = [];
    }

    public function testCannotAddMoneyToAStoreOutsideTheirScope(): void
    {
        $contributions = $this->createMock(ContributionRepositoryInterface::class);
        $contributions->expects($this->never())->method('add');

        $this->expectException(ForbiddenException::class);
        $this->controller($contributions)->store($this->request(managedStoreIds: [1], post: ['store_id' => '2', 'amount' => '5']));
    }

    public function testCannotDeleteAContributionOfAnotherStore(): void
    {
        $contributions = $this->createMock(ContributionRepositoryInterface::class);
        $contributions->method('find')->willReturn(['id' => 7, 'store_id' => 2]);
        $contributions->expects($this->never())->method('delete');

        $request = $this->request(managedStoreIds: [1]);
        $request->setRouteParams(['id' => '7']);

        $this->expectException(ForbiddenException::class);
        $this->controller($contributions)->destroy($request);
    }

    private function controller(ContributionRepositoryInterface $contributions): CoffeeFundController
    {
        return new CoffeeFundController(
            new ViewRenderer(sys_get_temp_dir()),
            $contributions,
            $this->createStub(StoreRepositoryInterface::class),
            $this->createStub(UserRepositoryInterface::class),
            (new \ReflectionClass(PermissionService::class))->newInstanceWithoutConstructor(),
            new AuditLogger(),
        );
    }

    /**
     * @param int[]|null $managedStoreIds what PermissionMiddleware would have set
     * @param array<string, string> $post
     */
    private function request(?array $managedStoreIds, array $post = []): Request
    {
        $_POST   = $post;
        $request = new Request();
        $request->setAttribute('auth_user', ['id' => 1]);
        $request->setAttribute('managed_store_ids', $managedStoreIds);

        return $request;
    }
}
```

Relancez les tests de l’étape 1. Si vous retirez `assertStoreAccess()` du contrôleur, ils échouent.

## Et ensuite

- Afficher le total sur le tableau de bord : [Points d’extension des bundles](Points-d-extension-des-bundles).
- Permettre à d’autres de l’installer : [Publier un bundle](Publier-un-bundle).

---
Voir aussi : [Créer un bundle](Creer-un-bundle), [Tester un bundle](Tester-un-bundle)
