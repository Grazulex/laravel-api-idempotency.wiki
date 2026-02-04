# Middleware

Configure idempotency at the route level.

---

## Basic Usage

Apply the `idempotent` middleware to routes:

```php
Route::post('/payments', [PaymentController::class, 'store'])
    ->middleware('idempotent');
```

---

## Middleware Options

Pass options as parameters:

```php
// Single option
->middleware('idempotent:required')

// Multiple options
->middleware('idempotent:required,ttl=3600')

// With value
->middleware('idempotent:ttl=172800,scope=team')
```

---

## Available Options

### `required`

Require the `Idempotency-Key` header. Returns 400 if missing.

```php
Route::post('/critical-operation', CriticalController::class)
    ->middleware('idempotent:required');
```

Without key:

```json
{
    "success": false,
    "error": {
        "code": "IDEMPOTENCY_KEY_MISSING",
        "message": "Idempotency-Key header is required for this request."
    }
}
```

---

### `ttl=seconds`

Override the default TTL for this route.

```php
// Short TTL for webhooks (1 hour)
Route::post('/webhooks', [WebhookController::class, 'receive'])
    ->middleware('idempotent:ttl=3600');

// Long TTL for payments (48 hours)
Route::post('/payments', [PaymentController::class, 'store'])
    ->middleware('idempotent:ttl=172800');
```

| Use Case | Recommended TTL |
|----------|-----------------|
| Payments | 24-72 hours (86400-259200) |
| Order Creation | 24 hours (86400) |
| Webhooks | 1-4 hours (3600-14400) |
| Form Submissions | 1 hour (3600) |
| Rate-Limited Ops | 15 minutes (900) |

---

### `scope=resolver`

Override the default scope resolver.

```php
// Scope to team instead of user
Route::post('/team/{team}/invoices', InvoiceController::class)
    ->middleware('idempotent:scope=team');

// Scope to IP address
Route::post('/public/feedback', FeedbackController::class)
    ->middleware('idempotent:scope=ip');
```

Available resolvers:
- `user` - Scope to authenticated user ID
- `tenant` - Scope to user's tenant/team ID
- `ip` - Scope to client IP address

---

## Combined Options

Combine multiple options:

```php
Route::post('/payments', [PaymentController::class, 'store'])
    ->middleware('idempotent:required,ttl=172800,scope=user');
```

---

## Route Groups

Apply to multiple routes:

```php
Route::middleware(['auth:sanctum', 'idempotent:required'])->group(function () {
    Route::post('/payments', [PaymentController::class, 'store']);
    Route::post('/orders', [OrderController::class, 'store']);
    Route::post('/refunds', [RefundController::class, 'store']);
});
```

Different options per route:

```php
Route::middleware(['auth:sanctum'])->group(function () {
    // Require key, long TTL
    Route::post('/payments', [PaymentController::class, 'store'])
        ->middleware('idempotent:required,ttl=172800');

    // Optional key, short TTL
    Route::post('/orders', [OrderController::class, 'store'])
        ->middleware('idempotent:ttl=86400');

    // No idempotency
    Route::get('/payments', [PaymentController::class, 'index']);
});
```

---

## API Resource Routes

For API resources, apply selectively:

```php
Route::apiResource('payments', PaymentController::class)
    ->only(['store', 'update'])
    ->middleware('idempotent:required');
```

Or in the controller:

```php
class PaymentController extends Controller
{
    public function __construct()
    {
        $this->middleware('idempotent:required')->only(['store', 'update']);
    }
}
```

---

## Conditional Middleware

Skip idempotency conditionally:

```php
use Grazulex\ApiIdempotency\Facades\Idempotency;

public function store(Request $request)
{
    try {
        $result = $this->process($request);
        return response()->json($result, 201);
    } catch (ValidationException $e) {
        // Don't cache validation errors - client should fix and retry
        Idempotency::skip();
        throw $e;
    }
}
```

---

## Next Steps

- [Scoping](Scoping) - Multi-tenant key isolation
- [Conflict Handling](Conflict-Handling) - Handle concurrent requests
- [Configuration](Configuration) - Global settings
