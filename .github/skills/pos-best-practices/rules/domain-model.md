# Domain Model & Database

## Core Entities

The POS system revolves around these primary models:

| Model | Purpose | Key Fields |
|-------|---------|------------|
| `Product` | Items for sale | `uuid`, `sku`, `barcode`, `name`, `price`, `cost`, `tax_rate_id`, `category_id` |
| `Category` | Product grouping | `uuid`, `name`, `parent_id` (self-referencing for nesting) |
| `Variant` | Product variations (size, color) | `uuid`, `product_id`, `sku`, `barcode`, `name`, `price_override` |
| `StockMovement` | Immutable inventory ledger | `uuid`, `product_id`, `variant_id`, `store_id`, `quantity`, `type`, `reason`, `reference_id` |
| `Order` | Sales transaction | `uuid`, `order_number`, `store_id`, `register_id`, `cashier_id`, `customer_id`, `status`, `subtotal`, `tax_total`, `discount_total`, `total` |
| `OrderItem` | Line items | `uuid`, `order_id`, `product_id`, `variant_id`, `quantity`, `unit_price`, `discount`, `tax`, `total` |
| `Payment` | Payment records | `uuid`, `order_id`, `method`, `amount`, `reference`, `status` |
| `Register` | Physical POS terminal | `uuid`, `store_id`, `name`, `status` |
| `Shift` | Cash register session | `uuid`, `register_id`, `user_id`, `opened_at`, `closed_at`, `opening_balance`, `closing_balance`, `expected_balance` |
| `Customer` | Optional customer info | `uuid`, `name`, `phone`, `email`, `loyalty_points` |
| `Discount` | Discount rules | `uuid`, `name`, `type` (percentage/fixed), `value`, `active` |
| `TaxRate` | Tax configuration | `uuid`, `name`, `rate`, `is_inclusive` |
| `Store` | Physical location | `uuid`, `name`, `address`, `timezone` |

## UUIDs for Sync

All models that sync with POS terminals must use UUIDs as primary keys. This prevents ID collisions when terminals create records offline.

```php
use Illuminate\Database\Eloquent\Concerns\HasUuids;

class Order extends Model
{
    use HasUuids;
}
```

In migrations:

```php
$table->uuid('id')->primary();
```

## Monetary Columns

Store all monetary values as `decimal(10,2)` in the database. Use integer cents in API responses to avoid floating-point issues on terminals.

```php
// Migration
$table->decimal('price', 10, 2);
$table->decimal('total', 10, 2);

// API Resource — convert to cents
public function toArray(Request $request): array
{
    return [
        'price_cents' => (int) round($this->price * 100),
        'total_cents' => (int) round($this->total * 100),
    ];
}
```

## Soft Deletes

Never hard-delete data referenced by orders or stock movements. Use `SoftDeletes` on:

- `Product`, `Variant`, `Category`, `Customer`, `Discount`, `TaxRate`

```php
use Illuminate\Database\Eloquent\SoftDeletes;

class Product extends Model
{
    use HasUuids, SoftDeletes;
}
```

## Sync Timestamps

Add `synced_at` to all terminal-syncable models for delta sync queries:

```php
$table->timestamp('synced_at')->nullable()->index();
```

## Indexing Strategy

Always index columns used for lookups and sync:

```php
$table->string('sku')->unique();
$table->string('barcode')->nullable()->index();
$table->index('updated_at'); // delta sync queries
$table->index(['store_id', 'updated_at']); // scoped sync
```

## Enum Columns

Use backed string enums for status fields:

```php
enum OrderStatus: string
{
    case Pending = 'pending';
    case Completed = 'completed';
    case Voided = 'voided';
    case Refunded = 'refunded';
}

enum PaymentMethod: string
{
    case Cash = 'cash';
    case Card = 'card';
    case MobilePay = 'mobile_pay';
    case Other = 'other';
}

enum StockMovementType: string
{
    case Sale = 'sale';
    case Return = 'return';
    case Purchase = 'purchase';
    case Adjustment = 'adjustment';
    case Transfer = 'transfer';
}
```

Cast them on the model:

```php
protected function casts(): array
{
    return [
        'status' => OrderStatus::class,
    ];
}
```
