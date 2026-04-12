# Reporting & Analytics

## Core Principle

Reports are computed from immutable transaction data (orders, payments, stock movements) — **never** from mutable counters. This ensures reports are always accurate and auditable.

## Key Reports

### Daily Sales Summary

```php
class DailySalesReport
{
    public function generate(string $storeId, CarbonInterface $date): array
    {
        $orders = Order::where('store_id', $storeId)
            ->whereDate('created_at', $date)
            ->where('status', OrderStatus::Completed)
            ->get();

        $payments = Payment::whereIn('order_id', $orders->pluck('id'))
            ->get()
            ->groupBy('method');

        return [
            'date' => $date->toDateString(),
            'total_orders' => $orders->count(),
            'gross_sales' => $orders->sum('subtotal'),
            'tax_collected' => $orders->sum('tax_total'),
            'discounts_given' => $orders->sum('discount_total'),
            'net_sales' => $orders->sum('total'),
            'refunds' => Order::where('store_id', $storeId)
                ->whereDate('created_at', $date)
                ->where('status', OrderStatus::Refunded)
                ->sum('total'),
            'payments_by_method' => $payments->map(fn ($group) => [
                'count' => $group->count(),
                'total' => $group->sum('amount'),
            ]),
        ];
    }
}
```

### Product Performance

```php
$topProducts = OrderItem::query()
    ->join('orders', 'order_items.order_id', '=', 'orders.id')
    ->where('orders.store_id', $storeId)
    ->where('orders.status', OrderStatus::Completed)
    ->whereBetween('orders.created_at', [$startDate, $endDate])
    ->selectRaw('
        order_items.product_id,
        SUM(order_items.quantity) as total_quantity,
        SUM(order_items.total) as total_revenue
    ')
    ->groupBy('order_items.product_id')
    ->orderByDesc('total_revenue')
    ->with('product:id,name,sku')
    ->limit(20)
    ->get();
```

### Cashier Performance

```php
$cashierStats = Order::where('store_id', $storeId)
    ->where('status', OrderStatus::Completed)
    ->whereBetween('created_at', [$startDate, $endDate])
    ->selectRaw('
        cashier_id,
        COUNT(*) as order_count,
        SUM(total) as total_sales,
        AVG(total) as avg_order_value
    ')
    ->groupBy('cashier_id')
    ->with('cashier:id,name')
    ->orderByDesc('total_sales')
    ->get();
```

### Inventory Valuation

```php
$valuation = Product::query()
    ->withStock($storeId)
    ->whereNull('deleted_at')
    ->get()
    ->map(fn ($p) => [
        'product' => $p->name,
        'sku' => $p->sku,
        'quantity' => $p->stock_quantity,
        'cost' => $p->cost,
        'value' => max(0, $p->stock_quantity) * $p->cost,
    ]);
```

## Date Range Filtering

Always use timezone-aware queries. Convert user's local dates to UTC for database queries:

```php
class ReportRequest extends FormRequest
{
    public function rules(): array
    {
        return [
            'start_date' => ['required', 'date'],
            'end_date' => ['required', 'date', 'after_or_equal:start_date'],
        ];
    }

    public function dateRange(): array
    {
        $tz = auth()->user()->store->timezone ?? config('app.timezone');

        return [
            Carbon::parse($this->start_date, $tz)->startOfDay()->utc(),
            Carbon::parse($this->end_date, $tz)->endOfDay()->utc(),
        ];
    }
}
```

## Export to CSV/PDF

Manager+ roles can export report data:

```php
class ExportSalesReport
{
    public function toCsv(Collection $data): StreamedResponse
    {
        return response()->streamDownload(function () use ($data) {
            $handle = fopen('php://output', 'w');
            fputcsv($handle, ['Date', 'Orders', 'Gross Sales', 'Tax', 'Net Sales']);

            foreach ($data as $row) {
                fputcsv($handle, [
                    $row['date'],
                    $row['total_orders'],
                    number_format($row['gross_sales'], 2),
                    number_format($row['tax_collected'], 2),
                    number_format($row['net_sales'], 2),
                ]);
            }

            fclose($handle);
        }, 'sales-report.csv', ['Content-Type' => 'text/csv']);
    }
}
```

## Caching Expensive Queries

Use tagged cache with time-based invalidation for dashboard widgets:

```php
$todaySales = Cache::tags(['reports', "store:{$storeId}"])
    ->remember("daily-sales:{$storeId}:" . today()->toDateString(), 300, function () use ($storeId) {
        return Order::where('store_id', $storeId)
            ->whereDate('created_at', today())
            ->where('status', OrderStatus::Completed)
            ->sum('total');
    });
```

Invalidate when orders change:

```php
// In CreateOrderAction or observer
Cache::tags(["store:{$order->store_id}", 'reports'])->flush();
```

## Report Controller Pattern

One controller, multiple report types:

```php
class ReportController extends Controller
{
    public function show(Request $request, string $report): Response
    {
        Gate::authorize('view-reports');

        $data = match ($report) {
            'sales' => app(DailySalesReport::class)->generate($request->user()->store_id, today()),
            'products' => app(ProductPerformanceReport::class)->generate(...),
            'cashiers' => app(CashierPerformanceReport::class)->generate(...),
            'inventory' => app(InventoryValuationReport::class)->generate(...),
            default => abort(404),
        };

        return Inertia::render("admin/reports/{$report}", [
            'report' => $data,
            'filters' => $request->only(['start_date', 'end_date']),
        ]);
    }
}
```

## Best Practices

1. **Never use mutable counters** — always aggregate from source data
2. **Index date columns** used in report WHERE clauses
3. **Paginate large result sets** — don't load all orders into memory
4. **Use `selectRaw` with aggregates** instead of loading models and computing in PHP
5. **Cache dashboard metrics** with short TTL (5 min) and tag-based invalidation
6. **Timezone-aware dates** — store in UTC, convert for display
7. **Limit date ranges** — prevent users from requesting multi-year reports that timeout
