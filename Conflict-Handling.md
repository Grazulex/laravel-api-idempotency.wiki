# Conflict Handling

Handle concurrent requests with the same idempotency key.

---

## The Problem

When two requests with the same key arrive simultaneously:

```
T0: Request A arrives, key=abc123
T1: Request A starts processing
T2: Request B arrives, key=abc123 (A not finished yet!)
```

Without conflict handling, both requests might execute, causing duplicates.

---

## How It Works

1. Request A acquires a lock on the key
2. Request B arrives, sees the lock
3. Based on strategy, B either waits or rejects
4. Request A completes, stores response, releases lock
5. If B waited, it now returns the cached response

---

## Configuration

```php
// config/api-idempotency.php
'conflict' => [
    'strategy' => 'wait',      // or 'reject'
    'wait_timeout' => 10,      // seconds
    'retry_interval' => 100,   // milliseconds
],
```

---

## Strategies

### Wait Strategy (Default)

Request B waits for A to complete, then returns cached response.

```php
'conflict' => [
    'strategy' => 'wait',
    'wait_timeout' => 10,      // Max wait time in seconds
    'retry_interval' => 100,   // Check interval in milliseconds
],
```

**Behavior:**
```
T0: Request A arrives → starts processing
T2: Request B arrives → waits
T5: Request A completes → caches response
T5: Request B → returns cached response
```

**Pros:**
- Client gets response eventually
- No special client handling needed
- Works well for slow operations

**Cons:**
- Client waits longer
- Server resources held longer

---

### Reject Strategy

Request B immediately receives a 409 Conflict error.

```php
'conflict' => [
    'strategy' => 'reject',
],
```

**Behavior:**
```
T0: Request A arrives → starts processing
T2: Request B arrives → 409 Conflict (immediately)
T5: Request A completes → caches response
```

**Response:**
```json
{
    "success": false,
    "error": {
        "code": "IDEMPOTENCY_CONFLICT",
        "message": "A request with this Idempotency-Key is currently being processed.",
        "retry_after": 5
    }
}
```

HTTP Status: **409 Conflict**
Header: `Retry-After: 5`

**Pros:**
- Fast response for B
- Clear signal to retry
- Lower server load

**Cons:**
- Client must implement retry logic

---

## Tuning Wait Strategy

### Short Operations (< 1 second)

```php
'conflict' => [
    'strategy' => 'wait',
    'wait_timeout' => 3,
    'retry_interval' => 50,
],
```

### Long Operations (payments, external APIs)

```php
'conflict' => [
    'strategy' => 'wait',
    'wait_timeout' => 30,
    'retry_interval' => 200,
],
```

### Very Long Operations

Consider reject strategy with client retry:

```php
'conflict' => [
    'strategy' => 'reject',
],
```

---

## Events

Listen for conflict detection:

```php
use Grazulex\ApiIdempotency\Events\IdempotentConflictDetected;

protected $listen = [
    IdempotentConflictDetected::class => [
        LogConflictListener::class,
    ],
];
```

```php
class LogConflictListener
{
    public function handle(IdempotentConflictDetected $event): void
    {
        Log::info('Idempotency conflict detected', [
            'key' => $event->key,
            'strategy' => $event->strategy,
            'client_ip' => $event->request->ip(),
        ]);
    }
}
```

---

## Client Implementation

### For Wait Strategy

No special handling needed:

```javascript
const response = await fetch('/api/payments', {
    method: 'POST',
    headers: {
        'Idempotency-Key': key,
        'Content-Type': 'application/json',
    },
    body: JSON.stringify(data),
});
// Response arrives when ready
```

### For Reject Strategy

Implement retry with exponential backoff:

```javascript
async function createPayment(data, key, maxRetries = 3) {
    for (let i = 0; i < maxRetries; i++) {
        const response = await fetch('/api/payments', {
            method: 'POST',
            headers: {
                'Idempotency-Key': key,
                'Content-Type': 'application/json',
            },
            body: JSON.stringify(data),
        });

        if (response.status !== 409) {
            return response;
        }

        // Wait based on Retry-After header or exponential backoff
        const retryAfter = response.headers.get('Retry-After') || Math.pow(2, i);
        await sleep(retryAfter * 1000);
    }
    throw new Error('Max retries exceeded');
}
```

---

## Lock Timeout

Locks automatically expire to prevent deadlocks:

```php
// Lock expires after wait_timeout + buffer
$lockDuration = $config['wait_timeout'] + 5; // seconds
```

If a request crashes without releasing the lock, subsequent requests can proceed after the lock expires.

---

## Next Steps

- [Events](Events) - Hook into conflict events
- [Exceptions](Exceptions) - Error handling
- [Configuration](Configuration) - Global settings
