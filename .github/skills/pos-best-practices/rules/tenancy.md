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

## Common Pitfalls and Their Fixes

### 1. Queued Jobs Lose Tenant Context

**Problem**: Jobs dispatched from a tenant request execute in the queue worker without any tenant initialized. Queries hit the central `public` schema, returning wrong data or throwing "table not found" errors.

**Why it happens**: Queue workers are long-running CLI processes — they don't go through HTTP middleware, so no tenant is bootstrapped unless you explicitly handle it.

**Fix**: Ensure `QueueTenancyBootstrapper` is in your bootstrappers list. This serializes the tenant ID into the job payload and re-initializes tenancy when the worker picks up the job.

```php
// config/tenancy.php — bootstrappers array
'bootstrappers' => [
    Stancl\Tenancy\Bootstrappers\DatabaseTenancyBootstrapper::class,
    Stancl\Tenancy\Bootstrappers\CacheTenancyBootstrapper::class,
    Stancl\Tenancy\Bootstrappers\QueueTenancyBootstrapper::class, // ← required
],
```

If you dispatch a job **outside** an initialized tenant context (e.g., from a central command that loops over tenants), manually set the tenant on the job:

```php
foreach (Tenant::all() as $tenant) {
    tenancy()->initialize($tenant);

    dispatch(new ProcessDailySalesReport($tenant->stores->pluck('id')));

    tenancy()->end();
}
```

**Verification**: Log `tenant()->getTenantKey()` at the start of your job's `handle()` method and confirm it matches expectations in the queue worker output.

---

### 2. Cache Key Collisions Between Tenants

**Problem**: Two tenants cache under the same key (e.g., `daily-sales`), so Tenant B reads Tenant A's cached data.

**Why it happens**: `CacheTenancyBootstrapper` was not registered, or code runs outside tenant context (e.g., a scheduled command) without initializing tenancy first.

**Fix**: Ensure `CacheTenancyBootstrapper` is in the bootstrappers list — it automatically prefixes all cache keys with the tenant ID.

```php
// config/tenancy.php — bootstrappers array
Stancl\Tenancy\Bootstrappers\CacheTenancyBootstrapper::class,
```

**Never manually prefix cache keys** — let the bootstrapper handle it:

```php
// ✅ Correct — bootstrapper prefixes automatically
Cache::remember('daily-sales', 300, fn () => Order::today()->sum('total'));

// ❌ Wrong — manual prefix leads to inconsistency
Cache::remember("tenant_{$tenantId}_daily-sales", 300, fn () => ...);
```

If you need to access central cache from within tenant context, use `Cache::store('central')` with a dedicated central cache store configured in `config/cache.php`.

---

### 3. Forgetting Tenant Initialization in CLI / Scripts

**Problem**: Artisan commands, scheduled tasks, or tinker sessions query the central schema instead of a tenant schema because tenancy was never initialized.

**Why it happens**: CLI processes don't pass through HTTP middleware. There is no domain to resolve, so the tenant is never bootstrapped.

**Fix**: Always initialize tenancy explicitly in Artisan commands and scheduled tasks:

```php
// In an Artisan command
public function handle(): int
{
    $tenant = Tenant::findOrFail($this->argument('tenant'));
    tenancy()->initialize($tenant);

    // Now all queries run against the tenant's schema
    $this->info('Products: ' . Product::count());

    tenancy()->end();

    return self::SUCCESS;
}
```

For scheduled commands that run per-tenant:

```php
// app/Console/Kernel.php or routes/console.php
Schedule::call(function () {
    Tenant::all()->each(function (Tenant $tenant) {
        tenancy()->initialize($tenant);
        dispatch(new GenerateEndOfDayReport());
        tenancy()->end();
    });
})->dailyAt('23:55');
```

For **tinker**, initialize before querying:

```bash
php artisan tinker --execute '
    tenancy()->initialize(\App\Models\Tenant::find("acme"));
    \App\Models\Product::count();
'
```

---

### 4. Cross-Tenant Data Leakage

**Problem**: A request or job accidentally exposes or mutates another tenant's data.

**Common causes**:
- Forgetting to call `tenancy()->end()` before switching to another tenant in a loop
- Using `withoutGlobalScope('tenant')` carelessly on central models
- Caching Eloquent models or query results in a singleton/static property that persists across requests (e.g., Octane or Swoole)
- Raw DB queries (`DB::select(...)`) that don't respect schema context

**Fixes**:

1. **Always pair `initialize` / `end` in loops**:
```php
foreach (Tenant::all() as $tenant) {
    tenancy()->initialize($tenant);
    // ... work ...
    tenancy()->end(); // ← don't forget
}
```

2. **Avoid removing tenant global scopes** unless you're a superadmin performing a deliberate cross-tenant operation guarded by authorization:
```php
// ❌ Dangerous — leaks data across tenants
User::withoutGlobalScope('tenant')->get();

// ✅ Only with explicit authorization
Gate::authorize('access-all-tenants');
User::withoutGlobalScope('tenant')->get();
```

3. **Never cache Eloquent models in static/singleton properties** — they'll bleed across tenants in long-running processes (Octane, queue workers):
```php
// ❌ Static cache survives across tenants
private static ?Collection $cachedProducts = null;

// ✅ Use the cache bootstrapper instead
Cache::remember('products', 60, fn () => Product::all());
```

4. **Use the tenant DB connection for raw queries** instead of the default `DB` facade:
```php
// ✅ Respects current tenant schema
DB::connection('tenant')->select('SELECT * FROM products');
```

---

### 5. Foreign Keys Across Schemas

**Problem**: A tenant-schema table tries to reference a central-schema table (e.g., `users` in `public`) with a foreign key, and the migration fails or the constraint doesn't work as expected.

**Why it happens**: PostgreSQL foreign keys across schemas require fully qualified table names (`public.users`), which Laravel's `foreignId()->constrained()` doesn't produce by default.

**Fix**: Avoid cross-schema foreign keys entirely. Instead, store the reference as a plain column without a database-level constraint, and enforce integrity at the application level:

```php
// Tenant migration — references a central user
Schema::create('shifts', function (Blueprint $table) {
    $table->uuid('id')->primary();

    // ✅ Store the user ID without a cross-schema FK constraint
    $table->foreignId('cashier_user_id');
    // Do NOT use ->constrained('users') — it targets the wrong schema

    $table->timestamps();
});
```

If you absolutely need referential integrity, move the referenced data into the tenant schema (e.g., replicate minimal user info) or use database triggers. But the recommended approach is **application-level validation**:

```php
// In a Form Request or service class
$user = User::on('central')->findOrFail($request->cashier_user_id);
```

---

### 6. File Storage Not Tenant-Aware

**Problem**: File uploads from different tenants overwrite each other or are accessible cross-tenant because they all write to the same storage directory.

**Why it happens**: `FilesystemTenancyBootstrapper` is not registered, or code uses a non-tenant disk (e.g., the default `local` or `public` disk).

**Fix**: Register the filesystem bootstrapper and always use the `tenant` disk for tenant uploads:

```php
// config/tenancy.php — bootstrappers array
Stancl\Tenancy\Bootstrappers\FilesystemTenancyBootstrapper::class,
```

```php
// ✅ Correct — uses the tenant-scoped disk
Storage::disk('tenant')->put('receipts/receipt_001.pdf', $pdfContent);

// ❌ Wrong — writes to shared storage
Storage::disk('local')->put('receipts/receipt_001.pdf', $pdfContent);
```

Configure `suffix_base` in the filesystem bootstrapper config so each tenant's files are stored under `storage/app/tenant/{tenant_id}/`:

```php
// config/tenancy.php
'filesystem' => [
    'suffix_base' => 'tenant',
    'disks' => [
        'local', 'public', // disks that should be made tenant-aware
    ],
    'root_override' => [
        'local' => '%storage_path%/app/tenant/%tenant_id%',
        'public' => '%storage_path%/app/public/tenant/%tenant_id%',
    ],
],
```

**Serving tenant files**: If using `public` disk, register a route that verifies the authenticated user's tenant before returning the file — never expose the raw storage path.

---

### 7. Running Central Migrations with `tenants:migrate`

**Problem**: Running `php artisan tenants:migrate` picks up central migrations, creating duplicate `users` or `cache` tables inside tenant schemas.

**Fix**: Tenant migrations must live in a separate directory (`database/migrations/tenant/`). Configure this path in `config/tenancy.php`:

```php
// config/tenancy.php
'migration_parameters' => [
    '--path' => [database_path('migrations/tenant')],
    '--realpath' => true,
],
```

Verify the separation:
```bash
# Central only
php artisan migrate --path=database/migrations

# Tenant only
php artisan tenants:migrate
```

---

### 8. Broadcast / WebSocket Channels Not Tenant-Scoped

**Problem**: Tenants receive real-time events from other tenants because channel names collide (e.g., `orders.{orderId}`).

**Fix**: Always prefix broadcast channel names with the tenant ID:

```php
// In your broadcastable event
public function broadcastOn(): array
{
    return [
        new PrivateChannel('tenant.' . tenant()->getTenantKey() . '.orders.' . $this->order->id),
    ];
}
```

And authorize accordingly:

```php
// routes/channels.php
Broadcast::channel('tenant.{tenantId}.orders.{orderId}', function (User $user, string $tenantId, string $orderId) {
    return $user->tenant_id === $tenantId
        && $user->can('view', Order::find($orderId));
});
```

---

### 9. Session Conflicts in Shared Cookie Domain

**Problem**: Users logged into Tenant A's subdomain are also (incorrectly) authenticated on Tenant B's subdomain because cookies are set on the root domain.

**Fix**: Configure the session cookie domain to be null (so it defaults to the current subdomain) rather than a wildcard root domain:

```php
// config/session.php
'domain' => null, // ← each subdomain gets its own session cookie
```

If you explicitly set `SESSION_DOMAIN=.irra-pos.com`, sessions will be shared across all subdomains — **do not do this** in a multi-tenant setup.

---

### 10. N+1 Queries When Iterating Over Tenants

**Problem**: Superadmin dashboards or global reports loop over tenants, firing hundreds of unoptimized queries.

**Fix**: Batch tenant operations and use eager loading within each tenant context:

```php
// ❌ N+1 — queries products per tenant inside the loop
$stats = Tenant::all()->map(function (Tenant $tenant) {
    tenancy()->initialize($tenant);
    $count = Product::count(); // fires a query per tenant
    tenancy()->end();
    return ['tenant' => $tenant->id, 'products' => $count];
});

// ✅ Better — dispatch a job per tenant and aggregate results asynchronously
Tenant::all()->each(function (Tenant $tenant) {
    dispatch(new CollectTenantStats($tenant));
});
```

For synchronous cross-tenant reports, use `tenancy()->runForMultiple()` if available, or run raw cross-schema SQL via the central connection:

```php
// PostgreSQL cross-schema query (read-only reporting)
$results = DB::select("
    SELECT t.id AS tenant_id, count(p.id) AS product_count
    FROM public.tenants t
    LEFT JOIN LATERAL (
        SELECT id FROM tenant_{t.id}.products
    ) p ON true
    GROUP BY t.id
");
```

---

### 11. Forgetting `tenancy()->end()` Causes State Pollution

**Problem**: After processing one tenant in a loop or test, the next iteration still operates in the previous tenant's context because `tenancy()->end()` was never called.

**Fix**: Always use try/finally to guarantee cleanup:

```php
foreach (Tenant::all() as $tenant) {
    tenancy()->initialize($tenant);
    try {
        // ... tenant work ...
    } finally {
        tenancy()->end();
    }
}
```

In tests, use `afterEach` to reset:

```php
afterEach(function () {
    if (tenancy()->initialized) {
        tenancy()->end();
    }
});
```

---

### 12. Seeder Runs Against Wrong Schema

**Problem**: `php artisan db:seed` populates the central schema instead of tenant schemas, or vice versa.

**Fix**: Use separate seeders for central and tenant contexts:

```bash
# Central seeding
php artisan db:seed --class=DatabaseSeeder

# Tenant seeding
php artisan tenants:seed --class=TenantDatabaseSeeder
```

Ensure tenant seeders are in the correct namespace and reference tenant-schema models only:

```php
// database/seeders/TenantDatabaseSeeder.php
class TenantDatabaseSeeder extends Seeder
{
    public function run(): void
    {
        // These models target the current tenant schema
        Category::factory()->count(10)->create();
        Product::factory()->count(50)->create();
    }
}
```
