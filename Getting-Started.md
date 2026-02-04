# Getting Started

Get your first idempotent endpoint up and running in 5 minutes.

---

## Basic Setup

### 1. Apply the Middleware

Add the `idempotent` middleware to any route that needs protection:

```php
// routes/api.php
use App\Http\Controllers\PaymentController;
use Illuminate\Support\Facades\Route;

Route::post('/payments', [PaymentController::class, 'store'])
    ->middleware('idempotent');
```

### 2. Make a Request with Idempotency Key

```bash
curl -X POST http://your-app.test/api/payments \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: pay_abc123_unique_key" \
  -d '{"amount": 9999, "currency": "EUR"}'
```

### 3. Observe the Response Headers

First request:

```http
HTTP/1.1 201 Created
Content-Type: application/json
Idempotency-Key: pay_abc123_unique_key
X-Idempotent-Replayed: false

{"id": "pay_xyz", "amount": 9999, "status": "completed"}
```

Same request again (replay):

```http
HTTP/1.1 201 Created
Content-Type: application/json
Idempotency-Key: pay_abc123_unique_key
X-Idempotent-Replayed: true
X-Original-Request-Time: 2025-01-15T10:30:00+00:00

{"id": "pay_xyz", "amount": 9999, "status": "completed"}
```

The second request returns the cached response without executing your controller again.

---

## How It Works

```
┌──────────┐     ┌────────────────────┐     ┌────────────┐
│  Client  │────▶│ IdempotentMiddleware│────▶│ Controller │
└──────────┘     └────────────────────┘     └────────────┘
     │                    │                       │
     │                    ▼                       │
     │           ┌────────────────┐               │
     │           │ Check Storage  │               │
     │           └────────────────┘               │
     │                    │                       │
     │         ┌──────────┴──────────┐            │
     │         ▼                     ▼            │
     │    ┌─────────┐          ┌──────────┐      │
     │    │  Found  │          │ Not Found│      │
     │    └─────────┘          └──────────┘      │
     │         │                     │            │
     │         ▼                     ▼            │
     │   ┌───────────┐       ┌─────────────┐     │
     │   │  Return   │       │   Execute   │◀────┘
     │   │  Cached   │       │   Request   │
     │   └───────────┘       └─────────────┘
     │         │                     │
     │         │                     ▼
     │         │             ┌─────────────┐
     │         │             │   Store     │
     │         │             │  Response   │
     │         │             └─────────────┘
     │         │                     │
     │         ▼                     ▼
     └───────────────────────────────────────
                    Response
```

---

## Multiple Routes

Apply to multiple routes:

```php
Route::post('/payments', [PaymentController::class, 'store'])
    ->middleware('idempotent');

Route::post('/orders', [OrderController::class, 'store'])
    ->middleware('idempotent');

Route::post('/webhooks', [WebhookController::class, 'receive'])
    ->middleware('idempotent');
```

---

## Route Groups

Apply to a group of routes:

```php
Route::middleware(['auth:sanctum', 'idempotent'])->group(function () {
    Route::post('/payments', [PaymentController::class, 'store']);
    Route::post('/orders', [OrderController::class, 'store']);
    Route::post('/refunds', [RefundController::class, 'store']);
});
```

---

## Using PHP Attributes

Apply at the controller level:

```php
use Grazulex\ApiIdempotency\Attributes\Idempotent;
use Grazulex\ApiIdempotency\Attributes\IdempotentExcept;

#[Idempotent]
class PaymentController extends Controller
{
    public function store(Request $request) 
    {
        // This method is idempotent
    }

    #[IdempotentExcept]
    public function index() 
    {
        // This method is excluded
    }
}
```

---

## Key Generation

Generate idempotency keys in your client:

```php
use Grazulex\ApiIdempotency\Support\IdempotencyKey;

// Random unique key
$key = IdempotencyKey::generate();
// => "idem_01HQ3K4M5N6P7R8S9T0UVWXYZ"

// With custom prefix
$key = IdempotencyKey::generate('pay');
// => "pay_01HQ3K4M5N6P7R8S9T0UVWXYZ"

// Deterministic key from data (for retry scenarios)
$key = IdempotencyKey::fromData([
    'user_id' => 123,
    'action' => 'create_payment',
    'amount' => 9999,
]);
// => "idem_sha256_a1b2c3d4e5f6..."
```

---

## Check Status

View idempotency statistics:

```bash
php artisan idempotency:stats
```

Output:

```
┌─────────────────┬─────────┐
│ Metric          │ Value   │
├─────────────────┼─────────┤
│ Total Keys      │ 15,432  │
│ Hits (24h)      │ 342     │
│ Hit Rate        │ 2.2%    │
│ Avg Response    │ 1.2 KB  │
│ Storage Used    │ 18.5 MB │
└─────────────────┴─────────┘
```

---

## Next Steps

- [Configuration](Configuration) - Customize the package
- [Middleware](Middleware) - Route-level options (TTL, required, scope)
- [Storage Drivers](Storage-Drivers) - Choose Cache, Redis, Database, or DynamoDB
- [Examples](Examples) - More detailed examples
