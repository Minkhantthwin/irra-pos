# Offline Resilience & Sync

## Architecture Overview

POS terminals must continue operating when network connectivity is lost. The sync strategy uses:

1. **Delta sync** — terminals pull only changes since their last sync
2. **Batch upload** — terminals push locally-created orders in batches when reconnected
3. **Idempotency** — duplicate-safe operations via client-generated keys
4. **Server-authoritative inventory** — terminal stock counts are advisory, server is source of truth

## Delta Sync (Terminal Pulls Data)

Terminals request data changed since their last sync timestamp.

### Sync Endpoint

```php
class SyncController extends Controller
{
    public function products(Request $request): AnonymousResourceCollection
    {
        $request->validate([
            'since' => ['nullable', 'date'],
            'store_id' => ['required', 'uuid', 'exists:stores,id'],
        ]);

        $query = Product::query()
            ->with(['category', 'taxRate', 'variants'])
            ->where('store_id', $request->store_id);

        if ($request->since) {
            $query->where('updated_at', '>', $request->since);
        }

        // Include soft-deleted items so terminal knows to remove them
        $query->withTrashed()->where(function ($q) use ($request) {
            $q->where('updated_at', '>', $request->since ?? '1970-01-01')
              ->orWhere('deleted_at', '>', $request->since ?? '1970-01-01');
        });

        return ProductResource::collection(
            $query->orderBy('updated_at')->cursorPaginate(200)
        );
    }
}
```

### Sync Response Includes Deleted Items

```php
class ProductResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,
            'name' => $this->name,
            // ...other fields
            'is_deleted' => $this->trashed(),
            'updated_at' => $this->updated_at->toIso8601String(),
            'deleted_at' => $this->deleted_at?->toIso8601String(),
        ];
    }
}
```

## Batch Upload (Terminal Pushes Orders)

When a terminal reconnects, it uploads all locally-created orders in a batch.

### Batch Sync Endpoint

```php
class OrderSyncController extends Controller
{
    public function store(SyncOrdersRequest $request): JsonResponse
    {
        $results = [];

        foreach ($request->validated('orders') as $orderData) {
            try {
                $existing = Order::where('idempotency_key', $orderData['idempotency_key'])->first();

                if ($existing) {
                    $results[] = [
                        'idempotency_key' => $orderData['idempotency_key'],
                        'status' => 'duplicate',
                        'order_id' => $existing->id,
                    ];
                    continue;
                }

                $order = DB::transaction(function () use ($orderData) {
                    return app(CreateOrderAction::class)->execute($orderData);
                });

                $results[] = [
                    'idempotency_key' => $orderData['idempotency_key'],
                    'status' => 'created',
                    'order_id' => $order->id,
                ];
            } catch (\Throwable $e) {
                $results[] = [
                    'idempotency_key' => $orderData['idempotency_key'],
                    'status' => 'failed',
                    'error' => $e->getMessage(),
                ];
            }
        }

        return response()->json(['data' => $results]);
    }
}
```

### Batch Request Validation

```php
class SyncOrdersRequest extends FormRequest
{
    public function rules(): array
    {
        return [
            'orders' => ['required', 'array', 'max:50'],
            'orders.*.idempotency_key' => ['required', 'uuid'],
            'orders.*.items' => ['required', 'array', 'min:1'],
            'orders.*.items.*.product_id' => ['required', 'uuid'],
            'orders.*.items.*.quantity' => ['required', 'integer', 'min:1'],
            'orders.*.items.*.unit_price_cents' => ['required', 'integer', 'min:0'],
            'orders.*.payments' => ['required', 'array', 'min:1'],
            'orders.*.payments.*.method' => ['required', Rule::enum(PaymentMethod::class)],
            'orders.*.payments.*.amount_cents' => ['required', 'integer', 'min:1'],
            'orders.*.created_at' => ['required', 'date'],
        ];
    }
}
```

## Conflict Resolution

### Last-Write-Wins for Non-Critical Data

For customer info, product descriptions, and other non-critical data, use `updated_at` comparison:

```php
// Only update if the incoming data is newer
if ($incoming['updated_at'] > $existing->updated_at) {
    $existing->update($incoming);
}
```

### Server-Authoritative Inventory

Terminal stock quantities are **advisory only**. The server maintains the canonical stock via the `StockMovement` ledger.

- Terminals display their last-synced stock count
- When a sale syncs, the server creates the `StockMovement` and recalculates
- Terminals never directly set stock quantities

### Order Conflicts

Orders created offline are immutable — they cannot conflict. The idempotency key ensures no duplicates.

## Sync Status Tracking

Track sync state per terminal:

```php
// On the Register model
$table->timestamp('last_synced_at')->nullable();
$table->json('sync_status')->nullable(); // { products: '2025-01-01T...', categories: '2025-01-01T...' }
```

## Network Health Monitoring

Terminals should report their connectivity status:

```php
Route::post('v1/pos/heartbeat', function (Request $request) {
    $request->user()->currentAccessToken()->forceFill([
        'last_used_at' => now(),
    ])->save();

    return response()->json(['server_time' => now()->toIso8601String()]);
});
```

## Sync Best Practices

1. **Always paginate sync responses** — terminals may have limited memory
2. **Include deleted records** in sync so terminals can remove them locally
3. **Use ISO 8601 timestamps** with timezone for all sync dates
4. **Log all sync operations** for debugging connectivity issues
5. **Limit batch size** to 50 orders per sync request to prevent timeouts
6. **Return partial success** — don't fail the entire batch if one order fails
