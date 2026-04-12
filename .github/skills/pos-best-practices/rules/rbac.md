# RBAC & Authorization

## Role Hierarchy

Four roles with cascading permissions:

| Role | Access Level |
|------|-------------|
| `cashier` | Process sales, view own shift, view products |
| `manager` | + Process refunds, view all shifts, manage stock, view reports |
| `owner` | + Manage users, configure settings, manage stores, manage discounts/taxes |
| `superadmin` | Full system access, manage all stores, system configuration |

## Role Enum

Define roles as a backed string enum:

```php
enum UserRole: string
{
    case Cashier = 'cashier';
    case Manager = 'manager';
    case Owner = 'owner';
    case Superadmin = 'superadmin';

    public function level(): int
    {
        return match ($this) {
            self::Cashier => 1,
            self::Manager => 2,
            self::Owner => 3,
            self::Superadmin => 4,
        };
    }

    public function isAtLeast(self $role): bool
    {
        return $this->level() >= $role->level();
    }
}
```

## User Model

Add the role column and cast:

```php
// Migration
$table->string('role')->default(UserRole::Cashier->value);

// User model
#[Fillable(['name', 'email', 'password', 'role', 'store_id'])]
class User extends Authenticatable
{
    protected function casts(): array
    {
        return [
            'role' => UserRole::class,
            // ...existing casts
        ];
    }

    public function hasRole(UserRole $role): bool
    {
        return $this->role === $role;
    }

    public function isAtLeast(UserRole $role): bool
    {
        return $this->role->isAtLeast($role);
    }
}
```

## Gate Definitions

Register gates in `AppServiceProvider` for common checks:

```php
Gate::define('manage-users', fn (User $user) => $user->isAtLeast(UserRole::Owner));
Gate::define('manage-stock', fn (User $user) => $user->isAtLeast(UserRole::Manager));
Gate::define('process-refund', fn (User $user) => $user->isAtLeast(UserRole::Manager));
Gate::define('view-reports', fn (User $user) => $user->isAtLeast(UserRole::Manager));
Gate::define('manage-settings', fn (User $user) => $user->isAtLeast(UserRole::Owner));
Gate::define('access-admin', fn (User $user) => $user->isAtLeast(UserRole::Manager));
```

## Policy Pattern

Every model with CRUD operations needs a policy. Use `php artisan make:policy`.

```php
class ProductPolicy
{
    public function viewAny(User $user): bool
    {
        return true; // All roles can view products
    }

    public function create(User $user): bool
    {
        return $user->isAtLeast(UserRole::Manager);
    }

    public function update(User $user, Product $product): bool
    {
        return $user->isAtLeast(UserRole::Manager);
    }

    public function delete(User $user, Product $product): bool
    {
        return $user->isAtLeast(UserRole::Owner);
    }
}
```

## Never Check Roles Inline

Incorrect:
```php
public function store(Request $request)
{
    if ($request->user()->role !== 'manager') {
        abort(403);
    }
}
```

Correct:
```php
public function store(StoreProductRequest $request)
{
    Gate::authorize('create', Product::class);
    // ...
}
```

## Role Middleware

Create middleware for route-level role checks:

```php
// EnsureUserHasRole middleware
public function handle(Request $request, Closure $next, string ...$roles): Response
{
    $allowedRoles = array_map(fn (string $r) => UserRole::from($r), $roles);

    if (! in_array($request->user()->role, $allowedRoles, true)) {
        abort(403, 'Insufficient permissions.');
    }

    return $next($request);
}
```

Route usage:
```php
Route::middleware(['auth', 'role:manager,owner,superadmin'])->group(function () {
    Route::resource('products', ProductController::class);
});

Route::middleware(['auth', 'role:owner,superadmin'])->group(function () {
    Route::resource('users', UserController::class);
});
```

## API Token Scoping

POS terminals authenticate via Sanctum tokens with role-scoped abilities:

```php
// When issuing token for a terminal
$token = $user->createToken('pos-terminal', abilities: [
    'order:create',
    'order:view',
    'product:view',
    'shift:manage',
]);

// Manager terminal gets additional abilities
$token = $user->createToken('pos-terminal', abilities: [
    'order:create',
    'order:view',
    'order:refund',
    'product:view',
    'product:manage',
    'shift:manage',
    'report:view',
]);
```

Check in controllers:
```php
if ($request->user()->tokenCan('order:refund')) {
    // process refund
}
```

## Sharing Auth Data with Frontend

Pass role to Inertia pages for conditional UI rendering:

```php
// HandleInertiaRequests middleware
public function share(Request $request): array
{
    return [
        'auth' => [
            'user' => $request->user() ? [
                'id' => $request->user()->id,
                'name' => $request->user()->name,
                'role' => $request->user()->role->value,
            ] : null,
        ],
    ];
}
```

Frontend role check (never trust client-side checks for security — always authorize server-side):
```tsx
const { auth } = usePage().props;
const canManageUsers = ['owner', 'superadmin'].includes(auth.user.role);
```
