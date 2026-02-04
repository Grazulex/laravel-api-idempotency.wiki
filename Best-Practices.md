# Best Practices

Recommendations for using idempotency effectively.

---

## Key Generation

### Good Keys

```php
// UUID-based (unique, unpredictable)
'pay_01HQ3K4M5N6P7R8S9T0UVWXYZ'

// Context-aware (unique, traceable)
'order_user123_cart456_20250115'

// Hash-based (deterministic, retryable)
IdempotencyKey::fromData(['user' => 123, 'cart' => 456])
```

### Bad Keys

```php
// Too short
'key123'

// Predictable/sequential
'payment_1', 'payment_2'

// Missing context
'user_1_payment'

// Timestamp only (collisions possible)
'1705312200'
```

---

## Appropriate TTL

| Use Case | Recommended TTL | Why |
|----------|-----------------|-----|
| Payments | 24-72 hours | Bank processing, disputes |
| Order Creation | 24 hours | Fulfillment time |
| Webhooks | 1-4 hours | Retry window |
| Form Submissions | 1 hour | User session |
| Rate-Limited Ops | 15 minutes | Short window |

### Configure per Route

```php
// Critical financial operations
Route::post('/payments', PaymentController::class)
    ->middleware('idempotent:required,ttl=172800'); // 48h

// Webhooks
Route::post('/webhooks', WebhookController::class)
    ->middleware('idempotent:ttl=3600'); // 1h

// Forms
Route::post('/contact', ContactController::class)
    ->middleware('idempotent:ttl=3600'); // 1h
```

---

## When to Use Idempotency

### Use for:

- **Payment processing** - Prevent double charges
- **Order creation** - Prevent duplicate orders
- **Resource creation** - Prevent duplicates
- **Webhook handling** - Handle retries gracefully
- **Form submissions** - Prevent accidental duplicates
- **External API calls** - Chain idempotency

### Don't use for:

- **GET requests** - Already idempotent by nature
- **Listing/search endpoints** - Data changes between requests
- **Read operations** - No side effects
- **Time-sensitive data** - Stale responses problematic

---

## Security Considerations

### Always Enable Fingerprinting

```php
'fingerprint' => [
    'enabled' => true, // Don't disable
    'algorithm' => 'sha256',
],
```

Fingerprinting prevents:
- Key reuse with different amounts
- Request tampering
- Replay attacks

### Use Scoping

```php
'scope' => [
    'enabled' => true,
    'resolver' => 'user',
],
```

Scoping prevents:
- Cross-user key collisions
- Key enumeration attacks
- Unauthorized cache access

### Require Keys for Critical Operations

```php
Route::post('/payments', PaymentController::class)
    ->middleware('idempotent:required');
```

---

## Client Implementation

### Automatic Retry with Same Key

```javascript
async function createPaymentWithRetry(data, maxRetries = 3) {
    const key = generateIdempotencyKey();

    for (let i = 0; i < maxRetries; i++) {
        try {
            const response = await fetch('/api/payments', {
                method: 'POST',
                headers: {
                    'Content-Type': 'application/json',
                    'Idempotency-Key': key,
                },
                body: JSON.stringify(data),
            });

            if (response.ok || response.status === 422) {
                // Success or validation error - don't retry
                return response;
            }

            if (response.status === 409) {
                // Conflict - wait and retry
                const retryAfter = response.headers.get('Retry-After') || 1;
                await sleep(retryAfter * 1000);
                continue;
            }

            // Server error - retry with backoff
            await sleep(Math.pow(2, i) * 1000);
        } catch (networkError) {
            // Network error - retry with same key
            await sleep(Math.pow(2, i) * 1000);
        }
    }

    throw new Error('Max retries exceeded');
}
```

### Generate Key Before User Action

```javascript
// Generate key when page loads
let idempotencyKey = generateKey();

// Use same key for submit
async function submitPayment() {
    await createPayment(formData, idempotencyKey);
    // Generate new key for next potential submission
    idempotencyKey = generateKey();
}
```

---

## Monitoring

### Track Key Metrics

```php
// Listen for events
IdempotentRequestProcessed::class => function ($event) {
    Metrics::increment('idempotency.processed');
};

IdempotentRequestReplayed::class => function ($event) {
    Metrics::increment('idempotency.replayed');
};

IdempotentPayloadMismatch::class => function ($event) {
    Metrics::increment('idempotency.mismatch');
    Alert::security('Potential replay attack');
};
```

### Monitor Hit Rate

High hit rate (> 5%) might indicate:
- Client retry issues
- Network problems
- Slow endpoints

Low hit rate is normal for most APIs.

### Check Stats Regularly

```bash
php artisan idempotency:stats
```

---

## Storage Selection

| Scenario | Recommended Driver |
|----------|-------------------|
| Simple setup | `cache` |
| Production, high traffic | `redis` |
| Need audit trail | `database` |
| AWS serverless | `dynamodb` |

### Database Cleanup

If using database driver, schedule cleanup:

```php
$schedule->command('idempotency:cleanup')->daily();
```

---

## Error Handling

### Don't Cache Errors

```php
public function store(Request $request)
{
    try {
        return $this->process($request);
    } catch (ValidationException $e) {
        Idempotency::skip(); // Don't cache
        throw $e;
    } catch (PaymentDeclinedException $e) {
        Idempotency::skip(); // Don't cache
        throw $e;
    }
}
```

### Handle Specific Errors

```php
try {
    $response = $client->createPayment($data, $key);
} catch (PayloadMismatchException $e) {
    // Key was already used with different data
    // Generate new key and retry
    $response = $client->createPayment($data, generateNewKey());
} catch (ConflictException $e) {
    // Wait and retry
    sleep($e->retryAfter);
    $response = $client->createPayment($data, $key);
}
```

---

## Testing Strategy

### Test All Scenarios

1. First request succeeds
2. Replay returns cached response
3. Different payload fails (422)
4. Missing required key fails (400)
5. Invalid key format fails (400)
6. Different keys create different results
7. Scoping isolates users

### Use Realistic Keys

```php
// Good
$key = 'test_payment_' . uniqid();

// Bad (might collide between test runs)
$key = 'test_key_1';
```

---

## Next Steps

- [Examples](Examples) - Implementation examples
- [Configuration](Configuration) - Full configuration reference
- [Testing](Testing) - Testing strategies
