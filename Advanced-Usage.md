# Advanced Usage

Advanced patterns and customizations.

---

## Programmatic Usage

Use the facade directly instead of middleware.

### Check and Store Manually

```php
use Grazulex\ApiIdempotency\Facades\Idempotency;

class PaymentController extends Controller
{
    public function store(PaymentRequest $request)
    {
        $key = $request->header('Idempotency-Key');
        
        // Check if already processed
        if ($cached = Idempotency::get($key)) {
            return $cached->toResponse();
        }
        
        // Process payment
        $payment = $this->processPayment($request);
        
        // Manually store
        $response = response()->json($payment, 201);
        Idempotency::store($key, $response);
        
        return $response;
    }
}
```

### Skip Caching Conditionally

```php
use Grazulex\ApiIdempotency\Facades\Idempotency;

public function store(Request $request)
{
    try {
        $result = $this->process($request);
        return response()->json($result, 201);
    } catch (ValidationException $e) {
        // Don't cache validation errors
        Idempotency::skip();
        throw $e;
    } catch (PaymentDeclinedException $e) {
        // Don't cache declined payments
        Idempotency::skip();
        return response()->json(['error' => 'Payment declined'], 402);
    }
}
```

---

## Facade Methods

### get(string $key): ?IdempotencyRecord

Retrieve a stored record.

```php
$record = Idempotency::get('pay_abc123');
if ($record) {
    return $record->toResponse();
}
```

### store(string $key, Response $response): void

Store a response.

```php
Idempotency::store('pay_abc123', $response);
```

### lock(string $key): bool

Acquire a lock on a key.

```php
if (Idempotency::lock('pay_abc123')) {
    try {
        // Process...
    } finally {
        Idempotency::unlock('pay_abc123');
    }
}
```

### unlock(string $key): void

Release a lock.

```php
Idempotency::unlock('pay_abc123');
```

### forget(string $key): void

Remove a stored key.

```php
Idempotency::forget('pay_abc123');
```

### skip(): void

Skip caching for current request.

```php
Idempotency::skip();
```

### stats(): array

Get statistics.

```php
$stats = Idempotency::stats();
// ['total_keys' => 100, 'hits_24h' => 25, ...]
```

---

## PHP Attributes

### Controller-Level

```php
use Grazulex\ApiIdempotency\Attributes\Idempotent;
use Grazulex\ApiIdempotency\Attributes\IdempotentExcept;

#[Idempotent]
class PaymentController extends Controller
{
    public function store(Request $request) 
    {
        // Idempotent
    }

    public function update(Request $request, Payment $payment)
    {
        // Idempotent
    }

    #[IdempotentExcept]
    public function index() 
    {
        // Not idempotent
    }
}
```

### Method-Level

```php
class OrderController extends Controller
{
    #[Idempotent]
    public function store(Request $request) 
    {
        // Only this method is idempotent
    }

    public function index() 
    {
        // Not idempotent
    }
}
```

### With Options

```php
#[Idempotent(required: true, ttl: 172800)]
public function store(Request $request) 
{
    // Required key, 48h TTL
}
```

---

## Custom Key Generation

### UUID-Based

```php
use Grazulex\ApiIdempotency\Support\IdempotencyKey;

$key = IdempotencyKey::generate(); 
// "idem_01HQ3K4M5N6P7R8S9T0UVWXYZ"
```

### With Prefix

```php
$key = IdempotencyKey::generate('pay'); 
// "pay_01HQ3K4M5N6P7R8S9T0UVWXYZ"
```

### Deterministic from Data

```php
$key = IdempotencyKey::fromData([
    'user_id' => 123,
    'action' => 'create_payment',
    'amount' => 9999,
]);
// "idem_sha256_a1b2c3d4e5f6..."
```

This ensures the same data always produces the same key, useful for:
- Automatic retry by client
- Preventing duplicate form submissions

---

## Custom Scope Resolvers

### Class-Based

```php
// config/api-idempotency.php
'scope' => [
    'enabled' => true,
    'resolver' => App\Idempotency\CustomScopeResolver::class,
],
```

```php
// app/Idempotency/CustomScopeResolver.php
namespace App\Idempotency;

use Grazulex\ApiIdempotency\Contracts\ScopeResolverInterface;
use Illuminate\Http\Request;

class CustomScopeResolver implements ScopeResolverInterface
{
    public function resolve(Request $request): ?string
    {
        // Multi-tenant: scope to organization
        if ($org = $request->user()?->organization) {
            return "org_{$org->id}";
        }

        // API client: scope to client ID
        if ($clientId = $request->header('X-Client-ID')) {
            return "client_{$clientId}";
        }

        // Guest: scope to IP
        return "ip_{$request->ip()}";
    }
}
```

---

## Custom Storage Driver

Implement `StorageDriverInterface`:

```php
namespace App\Idempotency\Drivers;

use Grazulex\ApiIdempotency\Contracts\StorageDriverInterface;
use Grazulex\ApiIdempotency\Support\IdempotencyRecord;

class CustomDriver implements StorageDriverInterface
{
    public function get(string $key, ?string $scope = null): ?IdempotencyRecord
    {
        // Retrieve from your storage
    }

    public function store(string $key, IdempotencyRecord $record, ?string $scope = null): void
    {
        // Store in your storage
    }

    public function lock(string $key, ?string $scope = null): bool
    {
        // Acquire lock
    }

    public function unlock(string $key, ?string $scope = null): void
    {
        // Release lock
    }

    public function forget(string $key, ?string $scope = null): void
    {
        // Delete from storage
    }

    public function cleanup(): int
    {
        // Remove expired records
    }

    public function stats(): array
    {
        // Return statistics
    }

    public function list(int $limit = 100): array
    {
        // List recent records
    }
}
```

Register in service provider:

```php
// app/Providers/AppServiceProvider.php
use App\Idempotency\Drivers\CustomDriver;

public function register(): void
{
    $this->app->extend('idempotency.driver', function ($driver, $app) {
        if (config('api-idempotency.driver') === 'custom') {
            return new CustomDriver();
        }
        return $driver;
    });
}
```

---

## With Queue Jobs

Pass idempotency key to jobs:

```php
class ProcessPaymentJob implements ShouldQueue
{
    public function __construct(
        public string $idempotencyKey,
        public array $paymentData,
    ) {}

    public function handle(): void
    {
        // Use same idempotency key for external API calls
        $response = Stripe::charges()->create(
            $this->paymentData,
            ['idempotency_key' => $this->idempotencyKey]
        );
    }

    public function uniqueId(): string
    {
        return $this->idempotencyKey;
    }
}
```

---

## With External APIs

Chain idempotency keys through external calls:

```php
class PaymentController extends Controller
{
    public function store(Request $request)
    {
        $key = $request->header('Idempotency-Key');

        // Use same key for Stripe
        $charge = Stripe::charges()->create(
            ['amount' => $request->amount],
            ['idempotency_key' => $key]
        );

        return response()->json($charge, 201);
    }
}
```

---

## Idempotent HTTP Client

The package registers a `withIdempotencyKey()` macro on Laravel's HTTP client. It adds the idempotency key header to an outgoing request and can retry the request with the **same key**, so a request that timed out can be replayed without creating a duplicate on the remote API.

```php
use Illuminate\Support\Facades\Http;

// Auto-generated key (idem_01J...)
Http::withIdempotencyKey()->post($url, $data);

// Explicit key
Http::withIdempotencyKey('pay_order_456')->post($url, $data);

// Auto-generated key with a custom prefix (pay_01J...)
Http::withIdempotencyKey(prefix: 'pay')->post($url, $data);

// Chained after other pending request methods
Http::withToken($token)
    ->withIdempotencyKey($key)
    ->post($url, $data);
```

### Signature

```php
withIdempotencyKey(
    ?string $key = null,          // null: generated with IdempotencyKey::generate($prefix)
    int $retries = 0,             // extra attempts after the first one (0 = no retry)
    int $sleepMilliseconds = 100, // delay between attempts
    ?string $prefix = null,       // prefix for generated keys (default "idem")
): PendingRequest
```

The header name comes from the `api-idempotency.header` configuration option (`Idempotency-Key` by default).

### Retries

```php
// Up to 3 attempts in total, 200 ms apart, all with the same key
$response = Http::withIdempotencyKey('pay_order_456', retries: 2, sleepMilliseconds: 200)
    ->post($url, $data);
```

The key is resolved once, so every attempt sends the same value. An attempt is retried only when it failed with:

- a connection error (timeout, DNS failure, refused connection)
- `409 Conflict` (the original request is still being processed)
- `425 Too Early` or `429 Too Many Requests`
- any `5xx` server error

Other client errors (such as `400` or `422 Payload Mismatch`) are returned immediately. When all attempts fail, the last response is returned (no `RequestException` is thrown), so you can inspect it with `$response->failed()` or call `$response->throw()`. A connection error on the last attempt still throws `ConnectionException`.

To use the retry rules with your own `retry()` call, pass `IdempotentRequest::shouldRetry(...)` as the `when` callback:

```php
use Grazulex\ApiIdempotency\Http\Client\IdempotentRequest;

Http::withIdempotencyKey($key)
    ->retry([100, 500, 2000], when: IdempotentRequest::shouldRetry(...))
    ->post($url, $data);
```

---

## Next Steps

- [Examples](Examples) - Real-world examples
- [Best Practices](Best-Practices) - Recommendations
- [Testing](Testing) - Test advanced patterns
