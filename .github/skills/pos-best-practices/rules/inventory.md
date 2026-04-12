# Inventory Management

## Ledger-Based Stock Tracking

Stock is tracked via an immutable `StockMovement` ledger — **never** a mutable quantity column on the product.

Current stock = `SUM(stock_movements.quantity)` filtered by product and store.

```php
class StockMovement extends Model
{
    use HasUuids;

    protected $fillable = [
        'product_id',
        'variant_id',
        'store_id',
        'quantity',      // Positive = stock in, Negative = stock out
        'type',          // sale, return, purchase, adjustment, transfer
        'reason',        // Free-text explanation (required for adjustments)
        'reference_type', // Polymorphic: Order, PurchaseOrder, etc.
        'reference_id',
        'user_id',       // Who performed the action
    ];

    protected function casts(): array
    {
        return [
            'type' => StockMovementType::class,
        ];
    }
}
```

## Querying Current Stock

Use a subquery or scope to get current stock without loading all movements:

```php
// Product model scope
public function scopeWithStock(Builder $query, string $storeId): Builder
{
    return $query->addSelect([
        'stock_quantity' => StockMovement::selectRaw('COALESCE(SUM(quantity), 0)')
            ->whereColumn('product_id', 'products.id')
            ->where('store_id', $storeId),
    ]);
}

// Usage
$products = Product::withStock($storeId)->get();
// $products->first()->stock_quantity
```

## Stock Movement Types

| Type | Quantity | Trigger |
|------|----------|---------|
| `sale` | Negative | Order completed |
| `return` | Positive | Order refunded |
| `purchase` | Positive | Stock received from supplier |
| `adjustment` | +/- | Manual correction (manager+ only) |
| `transfer` | +/- | Stock moved between stores |

## Stock Adjustments

Adjustments require `manager` role or above and a mandatory reason:

```php
class StockAdjustmentRequest extends FormRequest
{
    public function authorize(): bool
    {
        return $this->user()->isAtLeast(UserRole::Manager);
    }

    public function rules(): array
    {
        return [
            'product_id' => ['required', 'uuid', 'exists:products,id'],
            'store_id' => ['required', 'uuid', 'exists:stores,id'],
            'quantity' => ['required', 'integer', 'not_in:0'],
            'reason' => ['required', 'string', 'max:500'],
        ];
    }
}
```

## Low Stock Alerts

Configure thresholds per product:

```php
// Product model
$table->integer('low_stock_threshold')->default(10);

// Scope for low stock
public function scopeLowStock(Builder $query, string $storeId): Builder
{
    return $query->withStock($storeId)
        ->havingRaw('stock_quantity <= products.low_stock_threshold');
}

// Dashboard query
$lowStockProducts = Product::lowStock($storeId)->get();
```

## Multi-Store Stock Isolation

Stock movements are always scoped to a store. A product can have different stock levels across stores.

```php
// Getting stock for a specific store
$stock = StockMovement::where('product_id', $productId)
    ->where('store_id', $storeId)
    ->sum('quantity');

// Transfer between stores creates two movements
class TransferStockAction
{
    public function execute(string $productId, string $fromStoreId, string $toStoreId, int $quantity): void
    {
        DB::transaction(function () use ($productId, $fromStoreId, $toStoreId, $quantity) {
            StockMovement::create([
                'product_id' => $productId,
                'store_id' => $fromStoreId,
                'quantity' => -$quantity,
                'type' => StockMovementType::Transfer,
                'user_id' => auth()->id(),
            ]);

            StockMovement::create([
                'product_id' => $productId,
                'store_id' => $toStoreId,
                'quantity' => $quantity,
                'type' => StockMovementType::Transfer,
                'user_id' => auth()->id(),
            ]);
        });
    }
}
```

## Stock Validation on Sale

Before completing an order, validate stock availability. For offline orders synced later, allow negative stock but flag for review:

```php
// For real-time (online) orders
$currentStock = StockMovement::where('product_id', $productId)
    ->where('store_id', $storeId)
    ->sum('quantity');

if ($currentStock < $requestedQuantity) {
    throw ValidationException::withMessages([
        'items' => "Insufficient stock for product. Available: {$currentStock}",
    ]);
}

// For synced offline orders — allow but flag
if ($currentStock < 0) {
    // Log or notify manager about negative stock from offline sales
    event(new NegativeStockDetected($productId, $storeId, $currentStock));
}
```

## Inventory Valuation

Calculate inventory value using the cost field on products:

```php
// Total inventory value for a store
$valuation = DB::table('products')
    ->join('stock_movements', 'products.id', '=', 'stock_movements.product_id')
    ->where('stock_movements.store_id', $storeId)
    ->whereNull('products.deleted_at')
    ->selectRaw('SUM(stock_movements.quantity) as qty, products.cost')
    ->groupBy('products.id', 'products.cost')
    ->get()
    ->sum(fn ($row) => max(0, $row->qty) * $row->cost);
```

## Audit Trail

Every stock change is traceable through the movement ledger:
- **Who**: `user_id` on every movement
- **When**: `created_at` timestamp
- **Why**: `type` + `reason` fields
- **What**: `quantity` + polymorphic `reference` to source document
