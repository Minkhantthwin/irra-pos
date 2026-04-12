# POS Terminal API Design

## API Structure

All POS terminal endpoints live under `/api/v1/pos/`. Use API versioning from the start.

```php
// routes/api.php
Route::prefix('v1/pos')->middleware(['auth:sanctum'])->group(function () {
    Route::apiResource('products', Api\V1\Pos\ProductController::class)->only(['index', 'show']);
    Route::apiResource('categories', Api\V1\Pos\CategoryController::class)->only(['index']);
    Route::apiResource('orders', Api\V1\Pos\OrderController::class);
    Route::post('orders/sync', [Api\V1\Pos\OrderSyncController::class, 'store']);
    Route::apiResource('shifts', Api\V1\Pos\ShiftController::class);
    Route::get('sync/products', [Api\V1\Pos\SyncController::class, 'products']);
    Route::get('sync/categories', [Api\V1\Pos\SyncController::class, 'categories']);
});
```

## Controller Organization

Place API controllers under `app/Http/Controllers/Api/V1/Pos/`:

```
app/Http/Controllers/
├── Api/
│   └── V1/
│       └── Pos/
│           ├── OrderController.php
│           ├── OrderSyncController.php
│           ├── ProductController.php
│           ├── ShiftController.php
│           └── SyncController.php
├── Admin/
│   ├── ProductController.php
│   ├── OrderController.php
│   └── ...
```

## Response Envelope

All API responses use a consistent structure:

```php
// Successful response
{
    "data": { ... },
    "meta": {
        "cursor": "eyJpZCI6MTAwfQ",
        "has_more": true
    }
}

// Collection response
{
    "data": [ ... ],
    "meta": {
        "cursor": "eyJpZCI6MTAwfQ",
        "has_more": true,
        "count": 25
    }
}

// Error response
{
    "message": "Validation failed.",
    "errors": {
        "barcode": ["The barcode field is required."]
    }
}
```

Use Eloquent API Resources for response shaping:

```php
class ProductResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,
            'sku' => $this->sku,
            'barcode' => $this->barcode,
            'name' => $this->name,
            'price_cents' => (int) round($this->price * 100),
            'cost_cents' => (int) round($this->cost * 100),
            'tax_rate' => new TaxRateResource($this->whenLoaded('taxRate')),
            'category' => new CategoryResource($this->whenLoaded('category')),
            'variants' => VariantResource::collection($this->whenLoaded('variants')),
            'in_stock' => $this->when(isset($this->stock_quantity), $this->stock_quantity),
            'updated_at' => $this->updated_at->toIso8601String(),
        ];
    }
}
```

## Idempotent Order Creation

Terminals must send a client-generated `idempotency_key` with every order creation request. This prevents duplicate orders on network retry.

```php
class StoreOrderRequest extends FormRequest
{
    public function rules(): array
    {
        return [
            'idempotency_key' => ['required', 'uuid'],
            'items' => ['required', 'array', 'min:1'],
            'items.*.product_id' => ['required', 'uuid', 'exists:products,id'],
            'items.*.variant_id' => ['nullable', 'uuid', 'exists:variants,id'],
            'items.*.quantity' => ['required', 'integer', 'min:1'],
            'items.*.unit_price_cents' => ['required', 'integer', 'min:0'],
            'payments' => ['required', 'array', 'min:1'],
            'payments.*.method' => ['required', Rule::enum(PaymentMethod::class)],
            'payments.*.amount_cents' => ['required', 'integer', 'min:1'],
            'customer_id' => ['nullable', 'uuid', 'exists:customers,id'],
        ];
    }
}
```

Controller checks idempotency:

```php
public function store(StoreOrderRequest $request): OrderResource
{
    $existing = Order::where('idempotency_key', $request->idempotency_key)->first();

    if ($existing) {
        return new OrderResource($existing->load('items', 'payments'));
    }

    $order = DB::transaction(function () use ($request) {
        // Create order, items, payments, stock movements atomically
        return app(CreateOrderAction::class)->execute($request->validated());
    });

    return new OrderResource($order->load('items', 'payments'));
}
```

## Cursor-Based Pagination

Use cursor pagination for sync endpoints — it's more efficient than offset pagination for large datasets and handles concurrent inserts correctly.

```php
public function products(Request $request): AnonymousResourceCollection
{
    $products = Product::query()
        ->with(['category', 'taxRate', 'variants'])
        ->when($request->since, fn ($q) => $q->where('updated_at', '>', $request->since))
        ->orderBy('updated_at')
        ->cursorPaginate(100);

    return ProductResource::collection($products);
}
```

## Rate Limiting

Apply rate limits per terminal token:

```php
// AppServiceProvider boot()
RateLimiter::for('pos-api', function (Request $request) {
    return Limit::perMinute(120)->by($request->user()?->currentAccessToken()?->id);
});

// Route
Route::middleware(['auth:sanctum', 'throttle:pos-api'])->group(function () {
    // POS routes
});
```

## Terminal Authentication

Terminals authenticate via Sanctum tokens issued during terminal registration:

```php
// Terminal registration (admin action)
public function registerTerminal(RegisterTerminalRequest $request): JsonResponse
{
    $register = Register::create($request->validated());

    $token = $request->user()->createToken(
        name: "terminal-{$register->id}",
        abilities: $this->abilitiesForRole($request->user()->role),
        expiresAt: now()->addYear(),
    );

    return response()->json([
        'data' => [
            'register' => new RegisterResource($register),
            'token' => $token->plainTextToken,
        ],
    ], 201);
}
```

## Error Handling

Return structured errors with appropriate HTTP status codes:

| Scenario | Status Code |
|----------|-------------|
| Validation failure | 422 |
| Unauthorized | 401 |
| Forbidden (wrong role) | 403 |
| Resource not found | 404 |
| Idempotent duplicate (return original) | 200 |
| Insufficient stock | 409 |
| Server error | 500 |
