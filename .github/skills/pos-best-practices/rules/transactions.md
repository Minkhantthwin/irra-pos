# Transaction & Payment Processing

## Order Lifecycle

Orders follow a strict lifecycle:

```
pending → completed → (refunded | voided)
```

- **Pending**: Order created but not yet finalized (items being added)
- **Completed**: Payment received, stock deducted, receipt generated
- **Voided**: Cancelled before completion (no stock/payment impact)
- **Refunded**: Reversed after completion (stock returned, payment refunded)

## Immutable Completed Orders

Once an order is completed, it is **never modified**. Corrections are handled via:

1. **Full refund** → new corrected order
2. **Partial refund** → refund order referencing original + new order for correct items

```php
class Order extends Model
{
    public function isModifiable(): bool
    {
        return $this->status === OrderStatus::Pending;
    }

    public function refund_reference(): BelongsTo
    {
        return $this->belongsTo(Order::class, 'refund_reference_id');
    }
}
```

## Atomic Order Creation

All order creation must be wrapped in a database transaction to ensure consistency:

```php
class CreateOrderAction
{
    public function execute(array $data): Order
    {
        return DB::transaction(function () use ($data) {
            $order = Order::create([
                'idempotency_key' => $data['idempotency_key'],
                'store_id' => $data['store_id'],
                'register_id' => $data['register_id'],
                'cashier_id' => auth()->id(),
                'customer_id' => $data['customer_id'] ?? null,
                'status' => OrderStatus::Completed,
                'order_number' => $this->generateOrderNumber($data['store_id']),
            ]);

            // Create line items
            $subtotal = 0;
            $taxTotal = 0;

            foreach ($data['items'] as $itemData) {
                $item = $order->items()->create([
                    'product_id' => $itemData['product_id'],
                    'variant_id' => $itemData['variant_id'] ?? null,
                    'quantity' => $itemData['quantity'],
                    'unit_price' => $itemData['unit_price_cents'] / 100,
                    'tax' => $this->calculateTax($itemData),
                    'total' => ($itemData['unit_price_cents'] * $itemData['quantity']) / 100,
                ]);

                $subtotal += $item->total;
                $taxTotal += $item->tax;

                // Deduct stock
                StockMovement::create([
                    'product_id' => $itemData['product_id'],
                    'variant_id' => $itemData['variant_id'] ?? null,
                    'store_id' => $data['store_id'],
                    'quantity' => -$itemData['quantity'],
                    'type' => StockMovementType::Sale,
                    'reference_type' => Order::class,
                    'reference_id' => $order->id,
                ]);
            }

            $order->update([
                'subtotal' => $subtotal,
                'tax_total' => $taxTotal,
                'total' => $subtotal + $taxTotal,
            ]);

            // Record payments
            foreach ($data['payments'] as $paymentData) {
                $order->payments()->create([
                    'method' => $paymentData['method'],
                    'amount' => $paymentData['amount_cents'] / 100,
                    'status' => 'completed',
                ]);
            }

            return $order;
        });
    }
}
```

## Split Tender (Multiple Payment Methods)

Support multiple payment methods per order (e.g., partial cash + partial card):

```php
// Validation: total payments must equal order total
$totalPayments = collect($data['payments'])->sum('amount_cents');
$orderTotal = collect($data['items'])->sum(fn ($i) => $i['unit_price_cents'] * $i['quantity']);

if ($totalPayments < $orderTotal) {
    throw ValidationException::withMessages([
        'payments' => 'Total payments must cover the order total.',
    ]);
}
```

## Monetary Math

All monetary calculations use integer cents internally to avoid floating-point errors:

```php
// Correct — cents-based calculation
$itemTotal = $unitPriceCents * $quantity;
$taxAmount = (int) round($itemTotal * $taxRate);

// Store as decimal in DB
$order->total = $itemTotal / 100;
```

Never use `float` for money. Convert to cents at the boundary (API input), compute in cents, convert back for display/storage.

## Register Sessions (Shifts)

Each cashier opens a shift when starting work at a register:

```php
class OpenShiftAction
{
    public function execute(Register $register, User $user, int $openingBalanceCents): Shift
    {
        // Only one open shift per register
        $existingShift = $register->shifts()->whereNull('closed_at')->first();

        if ($existingShift) {
            throw ValidationException::withMessages([
                'register' => 'Register already has an open shift.',
            ]);
        }

        return Shift::create([
            'register_id' => $register->id,
            'user_id' => $user->id,
            'opened_at' => now(),
            'opening_balance' => $openingBalanceCents / 100,
        ]);
    }
}
```

## Cash Drawer Operations

Log all cash movements within a shift:

```php
enum CashDrawerOperationType: string
{
    case Open = 'open';
    case Close = 'close';
    case CashIn = 'cash_in';
    case CashOut = 'cash_out';
    case Float = 'float';
}

// CashDrawerOperation model tracks every cash movement
$table->uuid('id')->primary();
$table->foreignUuid('shift_id')->constrained();
$table->string('type'); // CashDrawerOperationType
$table->decimal('amount', 10, 2);
$table->string('reason')->nullable();
$table->foreignUuid('user_id')->constrained();
```

## Receipt Storage

Store receipt data as JSON for offline reprint:

```php
// On the Order model
$table->json('receipt_data')->nullable();

// After order creation
$order->update([
    'receipt_data' => [
        'order_number' => $order->order_number,
        'store_name' => $order->store->name,
        'cashier_name' => $order->cashier->name,
        'items' => $order->items->map(fn ($i) => [
            'name' => $i->product->name,
            'qty' => $i->quantity,
            'price' => $i->unit_price,
            'total' => $i->total,
        ]),
        'subtotal' => $order->subtotal,
        'tax' => $order->tax_total,
        'total' => $order->total,
        'payments' => $order->payments->map(fn ($p) => [
            'method' => $p->method->value,
            'amount' => $p->amount,
        ]),
        'created_at' => $order->created_at->toIso8601String(),
    ],
]);
```

## Refund Processing

Refunds create a new order referencing the original, with negative stock movements:

```php
class ProcessRefundAction
{
    public function execute(Order $originalOrder, array $refundItems): Order
    {
        Gate::authorize('process-refund');

        return DB::transaction(function () use ($originalOrder, $refundItems) {
            $refundOrder = Order::create([
                'refund_reference_id' => $originalOrder->id,
                'status' => OrderStatus::Refunded,
                'store_id' => $originalOrder->store_id,
                'register_id' => $originalOrder->register_id,
                'cashier_id' => auth()->id(),
                // ... totals calculated from refund items
            ]);

            foreach ($refundItems as $item) {
                // Create negative line items
                // Create positive stock movements (return to stock)
            }

            return $refundOrder;
        });
    }
}
```

## Order Number Generation

Generate human-readable sequential order numbers per store:

```php
private function generateOrderNumber(string $storeId): string
{
    $today = now()->format('Ymd');
    $prefix = "ORD-{$today}";

    $lastOrder = Order::where('store_id', $storeId)
        ->where('order_number', 'like', "{$prefix}-%")
        ->orderByDesc('order_number')
        ->lockForUpdate()
        ->first();

    $sequence = $lastOrder
        ? ((int) Str::afterLast($lastOrder->order_number, '-')) + 1
        : 1;

    return sprintf('%s-%04d', $prefix, $sequence);
}
```
