# Admin / Back-Office Pages

## Page Organization

Admin pages live under `resources/js/pages/admin/` with feature-based grouping:

```
resources/js/pages/admin/
├── dashboard.tsx
├── products/
│   ├── index.tsx          (list)
│   ├── create.tsx         (create form)
│   ├── edit.tsx           (edit form)
│   └── show.tsx           (detail view)
├── categories/
│   ├── index.tsx
│   └── create.tsx
├── orders/
│   ├── index.tsx
│   └── show.tsx
├── inventory/
│   ├── index.tsx          (stock levels)
│   ├── adjustments.tsx    (adjustment history)
│   └── transfers.tsx      (inter-store transfers)
├── reports/
│   ├── sales.tsx
│   ├── products.tsx
│   └── cashiers.tsx
├── registers/
│   ├── index.tsx
│   └── shifts.tsx
├── customers/
│   ├── index.tsx
│   └── show.tsx
├── users/
│   ├── index.tsx
│   ├── create.tsx
│   └── edit.tsx
└── settings/
    ├── store.tsx
    ├── tax-rates.tsx
    └── discounts.tsx
```

## Route Structure

Admin routes are grouped with auth + role middleware:

```php
// routes/web.php or routes/admin.php
Route::middleware(['auth', 'verified', 'role:manager,owner,superadmin'])
    ->prefix('admin')
    ->name('admin.')
    ->group(function () {
        Route::inertia('dashboard', 'admin/dashboard')->name('dashboard');
        Route::resource('products', Admin\ProductController::class);
        Route::resource('categories', Admin\CategoryController::class);
        Route::resource('orders', Admin\OrderController::class)->only(['index', 'show']);
        Route::resource('customers', Admin\CustomerController::class);

        // Manager+ routes
        Route::resource('inventory/adjustments', Admin\StockAdjustmentController::class);
        Route::get('reports/{report}', [Admin\ReportController::class, 'show'])->name('reports.show');

        // Owner+ routes
        Route::middleware(['role:owner,superadmin'])->group(function () {
            Route::resource('users', Admin\UserController::class);
            Route::resource('settings/tax-rates', Admin\TaxRateController::class);
            Route::resource('settings/discounts', Admin\DiscountController::class);
        });
    });
```

## Controller Pattern

Admin controllers render Inertia pages with server-side data:

```php
class ProductController extends Controller
{
    public function index(Request $request): Response
    {
        $products = Product::query()
            ->with(['category'])
            ->withStock($request->user()->store_id)
            ->when($request->search, fn ($q, $s) => $q->where('name', 'like', "%{$s}%"))
            ->when($request->category, fn ($q, $c) => $q->where('category_id', $c))
            ->when($request->sort, fn ($q) => $q->orderBy($request->sort, $request->direction ?? 'asc'))
            ->paginate(25)
            ->withQueryString();

        return Inertia::render('admin/products/index', [
            'products' => $products,
            'categories' => Inertia::optional(fn () => Category::select('id', 'name')->get()),
            'filters' => $request->only(['search', 'category', 'sort', 'direction']),
        ]);
    }

    public function create(): Response
    {
        return Inertia::render('admin/products/create', [
            'categories' => Category::select('id', 'name')->get(),
            'taxRates' => TaxRate::select('id', 'name', 'rate')->get(),
        ]);
    }

    public function store(StoreProductRequest $request): RedirectResponse
    {
        Gate::authorize('create', Product::class);

        Product::create($request->validated());

        return redirect()->route('admin.products.index')
            ->with('success', 'Product created.');
    }
}
```

## Server-Side Filtering & Sorting

Always filter and sort on the server. Pass filter state through query parameters:

```php
// Controller
$products = Product::query()
    ->when($request->search, fn ($q, $s) => $q->where('name', 'like', "%{$s}%"))
    ->when($request->status, fn ($q, $s) => $q->where('status', $s))
    ->orderBy($request->get('sort', 'created_at'), $request->get('direction', 'desc'))
    ->paginate(25)
    ->withQueryString();
```

Frontend uses Inertia `router.get()` with preserveState:

```tsx
function handleSearch(value: string) {
    router.get(route('admin.products.index'), { search: value }, {
        preserveState: true,
        replace: true,
    });
}
```

## Form Pages

Use Inertia `useForm` with server-side validation:

```tsx
const form = useForm({
    name: '',
    sku: '',
    barcode: '',
    price: '',
    category_id: '',
    tax_rate_id: '',
});

function handleSubmit(e: React.FormEvent) {
    e.preventDefault();
    form.post(route('admin.products.store'));
}
```

## Dashboard Widgets

The dashboard shows role-appropriate data:

```php
public function __invoke(Request $request): Response
{
    $storeId = $request->user()->store_id;

    return Inertia::render('admin/dashboard', [
        'todaySales' => Inertia::defer(fn () => Order::where('store_id', $storeId)
            ->whereDate('created_at', today())
            ->where('status', OrderStatus::Completed)
            ->sum('total')),

        'lowStockCount' => Inertia::defer(fn () => Product::lowStock($storeId)->count()),

        'activeRegisters' => Inertia::defer(fn () => Register::where('store_id', $storeId)
            ->whereHas('shifts', fn ($q) => $q->whereNull('closed_at'))
            ->count()),

        'recentOrders' => Inertia::defer(fn () => Order::where('store_id', $storeId)
            ->with('cashier:id,name')
            ->latest()
            ->take(10)
            ->get()),
    ]);
}
```

## Reusable Components

Build shared admin components under `resources/js/components/admin/`:

- `DataTable` — sortable, filterable table with pagination
- `PageHeader` — consistent header with breadcrumbs and actions
- `StatCard` — dashboard metric card
- `FilterBar` — search + filter controls
- `ConfirmDialog` — confirmation modal for destructive actions

## Admin Layout

Use a dedicated admin layout with sidebar navigation:

```tsx
// resources/js/layouts/admin-layout.tsx
export default function AdminLayout({ children }: { children: React.ReactNode }) {
    return (
        <div className="flex min-h-screen">
            <AdminSidebar />
            <main className="flex-1 p-6">
                {children}
            </main>
        </div>
    );
}
```

Apply via Inertia layout:

```tsx
DashboardPage.layout = (page: React.ReactNode) => <AdminLayout>{page}</AdminLayout>;
```
