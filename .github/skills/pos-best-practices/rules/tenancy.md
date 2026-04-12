# Multi-Tenancy (stancl/tenancy)

This project uses **Tenancy for Laravel** (`stancl/tenancy`) with a **single database, separate schemas** approach. Each tenant gets its own PostgreSQL schema within the same database.

## Architecture Overview

```
┌─────────────────────────────────────────────────┐
│                 Single Database                  │
├──────────┬──────────┬──────────┬────────────────┤
│  public  │ tenant_a │ tenant_b │   tenant_c     │
│ (central)│ (schema) │ (schema) │   (schema)     │
├──────────┼──────────┼──────────┼────────────────┤
│ tenants  │ products │ products │   products     │
│ domains  │ orders   │ orders   │   orders       │
│ users*   │ stock_   │ stock_   │   stock_       │
│ plans    │ movements│ movements│   movements    │
│          │ ...      │ ...      │   ...          │
└──────────┴──────────┴──────────┴────────────────┘
* users may be central or tenant — see RBAC section
```

- **Central schema (`public`)**: tenants table, domains, plans, superadmin users
- **Tenant schemas**: all POS domain tables (products, orders, stock, registers, etc.)

## Installation & Configuration

```php
// config/tenancy.php
return [
    'tenant_model' => App\Models\Tenant::class,

    'database' => [
        'manager_class' => Stancl\Tenancy\Database\DatabaseManager::class,

        // Single-database schema separation
        'based_on' => null,
        'prefix' => 'tenant_',
        'suffix' => '',

        // Schema-based tenancy (PostgreSQL)
        'schema_manager_class' => Stancl\Tenancy\Database\SchemaManager::class,
    ],

    'bootstrappers' => [
        Stancl\Tenancy\Bootstrappers\DatabaseTenancyBootstrapper::class,
        Stancl\Tenancy\Bootstrappers\CacheTenancyBootstrapper::class,
        Stancl\Tenancy\Bootstrappers\QueueTenancyBootstrapper::class,
    ],
];
```

## 1. Tenant Identification

Tenants are identified via **domain** (subdomain) or **path prefix** depending on the route context.

### Domain Identification (Admin/Web)

```php
// config/tenancy.php
'identification' => [
    'resolvers' => [
        Stancl\Tenancy\Resolvers\DomainTenantResolver::class,
    ],
],
```

Each tenant has a subdomain:
```
acme.irra-pos.com    → tenant "acme"
bestshop.irra-pos.com → tenant "bestshop"
```

### Header/Token Identification (API)

POS terminal API requests identify the tenant via the Sanctum token (token is scoped to a tenant):

```php
// Custom resolver for API routes
class TokenTenantResolver implements TenantResolver
{
    public function resolve(Request $request): Tenant
    {
        $user = $request->user();

        if (! $user || ! $user->tenant_id) {
            throw new TenantCouldNotBeIdentifiedException;
        }

        return Tenant::findOrFail($user->tenant_id);
    }
}
```

### Tenant Model

```php
use Stancl\Tenancy\Database\Models\Tenant as BaseTenant;
use Stancl\Tenancy\Contracts\TenantWithDatabase;
use Stancl\Tenancy\Database\Concerns\HasDatabase;
use Stancl\Tenancy\Database\Concerns\HasDomains;

class Tenant extends BaseTenant implements TenantWithDatabase
{
    use HasDatabase, HasDomains;

    public static function getCustomColumns(): array
    {
        return [
            'id',
            'name',
            'plan',
            'settings',
            'created_at',
            'updated_at',
        ];
    }

    protected function casts(): array
    {
        return [
            'settings' => 'json',
        ];
    }
}
```

### Central Domain Configuration

```php
// config/tenancy.php
'central_domains' => [
    'irra-pos.com',
    'www.irra-pos.com',
    'localhost',  // development
],
```

## 2. Global Scopes

### BelongsToTenant Trait

All tenant-scoped models must use a trait that automatically scopes queries and sets the `tenant_id` on creation.

> **Note**: With schema-based separation, the schema itself provides isolation. The global scope pattern below is a **defense-in-depth** measure for any models in the central database that reference a tenant, or if you later switch to a column-based approach for specific shared tables.

```php
namespace App\Concerns;

use App\Models\Tenant;
use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

trait BelongsToTenant
{
    public static function bootBelongsToTenant(): void
    {
        static::addGlobalScope('tenant', function (Builder $query) {
            if (tenancy()->initialized) {
                $query->where($query->getModel()->getTable() . '.tenant_id', tenant()->getTenantKey());
            }
        });

        static::creating(function (Model $model) {
            if (tenancy()->initialized && ! $model->tenant_id) {
                $model->tenant_id = tenant()->getTenantKey();
            }
        });
    }

    public function tenant(): BelongsTo
    {
        return $this->belongsTo(Tenant::class);
    }
}
```

### When to Use BelongsToTenant

Use this trait on central-database models that are tenant-aware:

```php
// Central model that references a tenant
class User extends Authenticatable
{
    use BelongsToTenant;
}
```

For models **inside tenant schemas** (products, orders, stock movements, etc.), the schema-level isolation already provides scoping — no global scope needed. The database connection is switched to the tenant schema automatically.

### Schema-Isolated Models (No Global Scope Needed)

```php
// These models live in tenant schemas — isolation is automatic
class Product extends Model
{
    use HasUuids, SoftDeletes;
    // No BelongsToTenant needed — schema isolation handles it
}

class Order extends Model
{
    use HasUuids;
    // No BelongsToTenant needed
}
```

## 3. Tenant Middleware

### Route Groups

Separate routes into central and tenant contexts:

```php
// routes/web.php — Central routes (superadmin, landing, auth)
Route::middleware(['web'])->group(function () {
    Route::inertia('/', 'welcome')->name('home');
});

// routes/tenant.php — Tenant-scoped routes (admin, back-office)
Route::middleware([
    'web',
    InitializeTenancyByDomain::class,
    PreventAccessFromCentralDomains::class,
])->group(function () {
    Route::middleware(['auth', 'verified'])->group(function () {
        Route::inertia('dashboard', 'admin/dashboard')->name('dashboard');

        Route::middleware(['role:manager,owner,superadmin'])->prefix('admin')->name('admin.')->group(function () {
            Route::resource('products', Admin\ProductController::class);
            Route::resource('orders', Admin\OrderController::class)->only(['index', 'show']);
            // ... other admin routes
        });
    });
});

// routes/api_tenant.php — Tenant-scoped API routes (POS terminals)
Route::middleware([
    'api',
    InitializeTenancyByRequestData::class, // or custom token resolver
])->prefix('api/v1/pos')->group(function () {
    Route::middleware(['auth:sanctum'])->group(function () {
        Route::apiResource('products', Api\V1\Pos\ProductController::class)->only(['index', 'show']);
        Route::apiResource('orders', Api\V1\Pos\OrderController::class);
        Route::post('orders/sync', [Api\V1\Pos\OrderSyncController::class, 'store']);
    });
});
```

### Middleware Registration

```php
// bootstrap/app.php
->withMiddleware(function (Middleware $middleware) {
    $middleware->group('tenant', [
        \Stancl\Tenancy\Middleware\InitializeTenancyByDomain::class,
        \Stancl\Tenancy\Middleware\PreventAccessFromCentralDomains::class,
    ]);

    $middleware->group('tenant-api', [
        \Stancl\Tenancy\Middleware\InitializeTenancyByRequestData::class,
    ]);
})
```

### Central vs Tenant Route Files

Configure in the tenancy service provider:

```php
// TenancyServiceProvider
public function boot(): void
{
    $this->configureRequests();
    $this->configureJobs();
    $this->configureRoutes();
}

protected function configureRoutes(): void
{
    $this->app->booted(function () {
        if (file_exists(base_path('routes/tenant.php'))) {
            Route::namespace('App\Http\Controllers')
                ->middleware([
                    'web',
                    InitializeTenancyByDomain::class,
                    PreventAccessFromCentralDomains::class,
                ])
                ->group(base_path('routes/tenant.php'));
        }
    });
}
```

## 4. Scoped Resources

### Tenant-Scoped Eloquent Resources

API resources automatically return data from the current tenant schema — no additional filtering needed when schema isolation is active:

```php
class ProductController extends Controller
{
    public function index(Request $request): AnonymousResourceCollection
    {
        // Automatically queries the current tenant's schema
        $products = Product::query()
            ->with(['category', 'taxRate', 'variants'])
            ->cursorPaginate(100);

        return ProductResource::collection($products);
    }
}
```

### Tenant-Scoped Inertia Pages

Admin controllers render data scoped to the current tenant:

```php
class ProductController extends Controller
{
    public function index(Request $request): Response
    {
        // Product::all() only returns current tenant's products
        $products = Product::query()
            ->with(['category'])
            ->withStock($request->user()->store_id)
            ->when($request->search, fn ($q, $s) => $q->where('name', 'like', "%{$s}%"))
            ->paginate(25)
            ->withQueryString();

        return Inertia::render('admin/products/index', [
            'products' => $products,
            'filters' => $request->only(['search', 'category']),
        ]);
    }
}
```

### Scoped File Storage

Each tenant's uploads are stored in isolated directories:

```php
// config/tenancy.php bootstrappers
Stancl\Tenancy\Bootstrappers\FilesystemTenancyBootstrapper::class,
```

```php
// config/filesystems.php
'disks' => [
    'tenant' => [
        'driver' => 'local',
        'root' => storage_path('app/tenant'),
    ],
],
```

Files automatically store under `storage/app/tenant/{tenant_id}/`.

### Scoped Cache

Cache keys are automatically prefixed per tenant when `CacheTenancyBootstrapper` is enabled:

```php
// This cache key is automatically scoped to the current tenant
Cache::remember('daily-sales', 300, fn () => Order::today()->sum('total'));
// Actually stored as: tenant_{id}_daily-sales
```

### Scoped Queues

Jobs dispatched within a tenant context automatically run in that tenant's context:

```php
// CacheTenancyBootstrapper and QueueTenancyBootstrapper handle this
dispatch(new ProcessDailySalesReport($storeId));
// Job will initialize the correct tenant when processing
```

## Migrations

### Central Migrations

Central migrations go in `database/migrations/` (normal location):

```php
// database/migrations/xxxx_create_tenants_table.php
Schema::create('tenants', function (Blueprint $table) {
    $table->string('id')->primary();
    $table->string('name');
    $table->string('plan')->default('basic');
    $table->json('settings')->nullable();
    $table->timestamps();
    $table->json('data')->nullable(); // stancl/tenancy custom columns
});

Schema::create('domains', function (Blueprint $table) {
    $table->id();
    $table->string('domain')->unique();
    $table->string('tenant_id');
    $table->timestamps();
    $table->foreign('tenant_id')->references('id')->on('tenants')->cascadeOnUpdate()->cascadeOnDelete();
});
```

### Tenant Migrations

Tenant-specific migrations go in `database/migrations/tenant/`:

```
database/migrations/
├── 0001_01_01_000000_create_users_table.php        (central)
├── 0001_01_01_000001_create_cache_table.php         (central)
├── xxxx_create_tenants_table.php                    (central)
├── xxxx_create_domains_table.php                    (central)
└── tenant/
    ├── 0001_create_products_table.php
    ├── 0002_create_categories_table.php
    ├── 0003_create_orders_table.php
    ├── 0004_create_stock_movements_table.php
    ├── 0005_create_registers_table.php
    └── ...
```

Run tenant migrations:

```bash
# Migrate all tenants
php artisan tenants:migrate

# Migrate a specific tenant
php artisan tenants:migrate --tenants=acme

# Rollback
php artisan tenants:migrate:rollback

# Fresh (dangerous — drops all tenant schemas)
php artisan tenants:migrate:fresh
```

## Superadmin Cross-Tenant Access

Superadmins can switch tenant context for management:

```php
class TenantSwitchController extends Controller
{
    public function __invoke(Request $request, Tenant $tenant): RedirectResponse
    {
        Gate::authorize('access-all-tenants'); // superadmin only

        // Store selected tenant in session for superadmin impersonation
        session(['impersonating_tenant' => $tenant->id]);

        tenancy()->initialize($tenant);

        return redirect()->route('admin.dashboard');
    }
}
```

## Testing with Tenancy

Always create and initialize a tenant in tests:

```php
beforeEach(function () {
    $this->tenant = Tenant::create([
        'id' => 'test',
        'name' => 'Test Tenant',
    ]);

    tenancy()->initialize($this->tenant);
});

afterEach(function () {
    tenancy()->end();
});

test('products are scoped to tenant', function () {
    Product::factory()->count(3)->create();

    expect(Product::count())->toBe(3);

    // Switch to another tenant
    $other = Tenant::create(['id' => 'other', 'name' => 'Other']);
    tenancy()->initialize($other);

    expect(Product::count())->toBe(0);
});
```

## Best Practices

1. **Never bypass tenant scoping** — always let the middleware/bootstrapper handle schema switching
2. **Central tables only for truly global data** — tenants, domains, plans, billing, superadmin users
3. **All POS domain models in tenant schemas** — products, orders, stock, registers, customers, shifts
4. **Use `tenancy()->central()` carefully** — only when you genuinely need to query central data within tenant context
5. **Seed per-tenant** — use `tenants:seed` for tenant-specific seeders
6. **Cache tags per tenant** — the `CacheTenancyBootstrapper` handles this automatically
7. **Test both tenant isolation and cross-tenant boundaries**
8. **Never hardcode schema names** — always use the tenant model's methods
9. **Run `tenants:migrate` in CI/CD** alongside normal `migrate`
