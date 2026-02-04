# Examples

Real-world implementation examples.

---

## Payment Processing

### Payment Controller

```php
namespace App\Http\Controllers\Api;

use App\Http\Requests\CreatePaymentRequest;
use App\Services\PaymentService;
use Illuminate\Http\JsonResponse;

class PaymentController extends Controller
{
    public function __construct(
        private PaymentService $paymentService
    ) {}

    public function store(CreatePaymentRequest $request): JsonResponse
    {
        $payment = $this->paymentService->create(
            amount: $request->validated('amount'),
            currency: $request->validated('currency'),
            customerId: $request->user()->id,
        );

        return response()->json([
            'success' => true,
            'data' => [
                'id' => $payment->id,
                'amount' => $payment->amount,
                'currency' => $payment->currency,
                'status' => $payment->status,
                'created_at' => $payment->created_at->toIso8601String(),
            ],
        ], 201);
    }
}
```

### Routes

```php
// routes/api.php
Route::middleware(['auth:sanctum'])->group(function () {
    Route::post('/payments', [PaymentController::class, 'store'])
        ->middleware('idempotent:required,ttl=172800');
});
```

### Client SDK

```php
class PaymentClient
{
    public function createPayment(array $data, ?string $idempotencyKey = null): Payment
    {
        $key = $idempotencyKey ?? IdempotencyKey::generate('pay');

        $response = Http::withToken($this->token)
            ->withHeaders(['Idempotency-Key' => $key])
            ->post("{$this->baseUrl}/api/payments", $data);

        if ($response->failed()) {
            throw new PaymentException($response->json('error.message'));
        }

        return Payment::fromArray($response->json('data'));
    }
}
```

---

## Order Processing

### Order Controller

```php
namespace App\Http\Controllers\Api;

use App\Http\Requests\CreateOrderRequest;
use App\Jobs\ProcessOrderJob;
use Grazulex\ApiIdempotency\Facades\Idempotency;
use Illuminate\Http\JsonResponse;

class OrderController extends Controller
{
    public function store(CreateOrderRequest $request): JsonResponse
    {
        $key = $request->header('Idempotency-Key');

        // Create order
        $order = Order::create([
            'user_id' => $request->user()->id,
            'items' => $request->validated('items'),
            'total' => $request->validated('total'),
            'status' => 'pending',
        ]);

        // Dispatch job with idempotency key
        ProcessOrderJob::dispatch($order, $key);

        return response()->json([
            'success' => true,
            'data' => [
                'id' => $order->id,
                'status' => $order->status,
            ],
        ], 201);
    }
}
```

### Order Job

```php
class ProcessOrderJob implements ShouldQueue
{
    use Dispatchable, InteractsWithQueue, Queueable, SerializesModels;

    public function __construct(
        public Order $order,
        public string $idempotencyKey,
    ) {}

    public function handle(): void
    {
        // Use idempotency key for payment provider
        $payment = PaymentProvider::charge(
            amount: $this->order->total,
            idempotencyKey: $this->idempotencyKey . '_payment',
        );

        $this->order->update([
            'status' => 'paid',
            'payment_id' => $payment->id,
        ]);
    }

    public function uniqueId(): string
    {
        return $this->idempotencyKey;
    }
}
```

---

## Webhook Handling

### Webhook Controller

```php
namespace App\Http\Controllers\Api;

use App\Services\WebhookProcessor;
use Grazulex\ApiIdempotency\Support\IdempotencyKey;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\Request;

class WebhookController extends Controller
{
    public function stripe(Request $request): JsonResponse
    {
        // Use Stripe's event ID as idempotency key
        $eventId = $request->input('id');
        
        // Validate signature
        $this->validateStripeSignature($request);

        // Process webhook
        WebhookProcessor::dispatch(
            type: $request->input('type'),
            data: $request->input('data'),
        );

        return response()->json(['received' => true]);
    }
}
```

### Routes

```php
Route::post('/webhooks/stripe', [WebhookController::class, 'stripe'])
    ->middleware('idempotent:ttl=3600'); // 1 hour TTL for webhooks
```

---

## Form Submission (Anti-Duplicate)

### Contact Form

```php
class ContactController extends Controller
{
    public function store(Request $request)
    {
        $validated = $request->validate([
            'name' => 'required|string|max:255',
            'email' => 'required|email',
            'message' => 'required|string',
        ]);

        $contact = Contact::create($validated);

        // Send notification
        $contact->notify(new ContactReceived());

        return response()->json([
            'success' => true,
            'message' => 'Thank you for your message!',
        ], 201);
    }
}
```

### Frontend (JavaScript)

```javascript
class ContactForm {
    constructor() {
        this.idempotencyKey = null;
    }

    generateKey() {
        // Generate key when form loads
        this.idempotencyKey = `contact_${Date.now()}_${Math.random().toString(36).slice(2)}`;
    }

    async submit(formData) {
        if (!this.idempotencyKey) {
            this.generateKey();
        }

        const response = await fetch('/api/contact', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
                'Idempotency-Key': this.idempotencyKey,
            },
            body: JSON.stringify(formData),
        });

        if (response.ok) {
            // Reset key for next submission
            this.idempotencyKey = null;
        }

        return response.json();
    }
}
```

---

## Stripe-Style Client SDK

```php
class ApiClient
{
    private string $baseUrl;
    private string $apiKey;

    public function __construct(string $baseUrl, string $apiKey)
    {
        $this->baseUrl = $baseUrl;
        $this->apiKey = $apiKey;
    }

    public function createPayment(
        int $amount,
        string $currency = 'EUR',
        ?string $idempotencyKey = null
    ): Payment {
        return $this->request('POST', '/payments', [
            'amount' => $amount,
            'currency' => $currency,
        ], $idempotencyKey);
    }

    public function createOrder(
        array $items,
        ?string $idempotencyKey = null
    ): Order {
        return $this->request('POST', '/orders', [
            'items' => $items,
        ], $idempotencyKey);
    }

    private function request(
        string $method,
        string $path,
        array $data,
        ?string $idempotencyKey = null
    ): mixed {
        $headers = [
            'Authorization' => "Bearer {$this->apiKey}",
            'Content-Type' => 'application/json',
        ];

        if ($idempotencyKey) {
            $headers['Idempotency-Key'] = $idempotencyKey;
        }

        $response = Http::withHeaders($headers)
            ->$method("{$this->baseUrl}/api{$path}", $data);

        if ($response->failed()) {
            throw ApiException::fromResponse($response);
        }

        return $response->json('data');
    }
}

// Usage
$client = new ApiClient('https://api.example.com', $apiKey);

// With auto-generated key
$payment = $client->createPayment(9999, 'EUR');

// With explicit key (for retries)
$payment = $client->createPayment(9999, 'EUR', 'pay_user123_order456');
```

---

## Testing Examples

### Feature Test

```php
class PaymentIdempotencyTest extends TestCase
{
    use RefreshDatabase;

    public function test_duplicate_payment_is_prevented(): void
    {
        $user = User::factory()->create();
        $key = 'pay_test_' . uniqid();

        // First payment
        $response1 = $this->actingAs($user)
            ->postJson('/api/payments', ['amount' => 9999], [
                'Idempotency-Key' => $key,
            ]);

        $response1->assertStatus(201);
        $paymentId = $response1->json('data.id');

        // Duplicate with same key
        $response2 = $this->actingAs($user)
            ->postJson('/api/payments', ['amount' => 9999], [
                'Idempotency-Key' => $key,
            ]);

        $response2->assertStatus(201)
            ->assertHeader('X-Idempotent-Replayed', 'true')
            ->assertJson(['data' => ['id' => $paymentId]]);

        // Only one payment created
        $this->assertDatabaseCount('payments', 1);
    }
}
```

---

## Next Steps

- [Best Practices](Best-Practices) - Recommendations
- [Testing](Testing) - Testing patterns
- [Advanced Usage](Advanced-Usage) - Custom implementations
