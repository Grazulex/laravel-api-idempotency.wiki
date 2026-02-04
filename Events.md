# Events

Hook into idempotency lifecycle with events.

---

## Available Events

| Event | When Fired |
|-------|------------|
| `IdempotentRequestProcessed` | First request with key processed |
| `IdempotentRequestReplayed` | Cached response returned |
| `IdempotentConflictDetected` | Concurrent request detected |
| `IdempotentPayloadMismatch` | Same key, different payload |

---

## IdempotentRequestProcessed

Fired when a new request is processed and cached.

```php
use Grazulex\ApiIdempotency\Events\IdempotentRequestProcessed;

class LogIdempotentRequest
{
    public function handle(IdempotentRequestProcessed $event): void
    {
        Log::info('Idempotent request processed', [
            'key' => $event->key,
            'path' => $event->request->path(),
            'status_code' => $event->response->getStatusCode(),
            'user_id' => $event->request->user()?->id,
        ]);
    }
}
```

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `key` | `string` | The idempotency key |
| `request` | `Request` | The HTTP request |
| `response` | `Response` | The generated response |
| `scope` | `?string` | The resolved scope |

---

## IdempotentRequestReplayed

Fired when a cached response is returned.

```php
use Grazulex\ApiIdempotency\Events\IdempotentRequestReplayed;

class NotifyReplayedRequest
{
    public function handle(IdempotentRequestReplayed $event): void
    {
        Log::info('Idempotent replay', [
            'key' => $event->key,
            'original_time' => $event->originalTime,
            'replays' => $event->replayCount,
        ]);

        // Track metrics
        Metrics::increment('idempotency.replays');
    }
}
```

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `key` | `string` | The idempotency key |
| `request` | `Request` | The current request |
| `record` | `IdempotencyRecord` | The stored record |
| `originalTime` | `Carbon` | When first request was made |
| `replayCount` | `int` | Number of replays |

---

## IdempotentConflictDetected

Fired when a concurrent request is detected.

```php
use Grazulex\ApiIdempotency\Events\IdempotentConflictDetected;

class AlertOnConflict
{
    public function handle(IdempotentConflictDetected $event): void
    {
        Log::warning('Idempotency conflict', [
            'key' => $event->key,
            'strategy' => $event->strategy,
            'waited' => $event->waited,
        ]);

        if ($event->strategy === 'reject') {
            // Alert on high conflict rate
            Metrics::increment('idempotency.conflicts');
        }
    }
}
```

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `key` | `string` | The idempotency key |
| `request` | `Request` | The concurrent request |
| `strategy` | `string` | 'wait' or 'reject' |
| `waited` | `bool` | Whether request waited |
| `waitTime` | `?float` | Time waited in seconds |

---

## IdempotentPayloadMismatch

Fired when the same key is used with different payload. **Security alert!**

```php
use Grazulex\ApiIdempotency\Events\IdempotentPayloadMismatch;

class SecurityAlertListener
{
    public function handle(IdempotentPayloadMismatch $event): void
    {
        Log::warning('Potential replay attack', [
            'key' => $event->key,
            'ip' => $event->request->ip(),
            'user_agent' => $event->request->userAgent(),
            'original_fingerprint' => $event->originalFingerprint,
            'current_fingerprint' => $event->currentFingerprint,
        ]);

        // Alert security team
        SecurityAlert::send('Idempotency payload mismatch detected');
    }
}
```

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `key` | `string` | The idempotency key |
| `request` | `Request` | The mismatched request |
| `originalFingerprint` | `string` | Stored fingerprint |
| `currentFingerprint` | `string` | Current request fingerprint |

---

## Registering Listeners

### In EventServiceProvider

```php
// app/Providers/EventServiceProvider.php
use Grazulex\ApiIdempotency\Events\IdempotentRequestProcessed;
use Grazulex\ApiIdempotency\Events\IdempotentRequestReplayed;
use Grazulex\ApiIdempotency\Events\IdempotentConflictDetected;
use Grazulex\ApiIdempotency\Events\IdempotentPayloadMismatch;

protected $listen = [
    IdempotentRequestProcessed::class => [
        \App\Listeners\LogIdempotentRequest::class,
    ],
    IdempotentRequestReplayed::class => [
        \App\Listeners\NotifyReplayedRequest::class,
    ],
    IdempotentConflictDetected::class => [
        \App\Listeners\AlertOnConflict::class,
    ],
    IdempotentPayloadMismatch::class => [
        \App\Listeners\SecurityAlertListener::class,
    ],
];
```

### Inline Closure

```php
// app/Providers/AppServiceProvider.php
use Illuminate\Support\Facades\Event;
use Grazulex\ApiIdempotency\Events\IdempotentRequestReplayed;

public function boot(): void
{
    Event::listen(IdempotentRequestReplayed::class, function ($event) {
        // Quick inline handling
        logger()->info("Replay: {$event->key}");
    });
}
```

---

## Use Cases

### Analytics & Monitoring

Track idempotency usage:

```php
class IdempotencyMetricsListener
{
    public function handle($event): void
    {
        match (get_class($event)) {
            IdempotentRequestProcessed::class => Metrics::increment('idempotency.new'),
            IdempotentRequestReplayed::class => Metrics::increment('idempotency.replay'),
            IdempotentConflictDetected::class => Metrics::increment('idempotency.conflict'),
            IdempotentPayloadMismatch::class => Metrics::increment('idempotency.mismatch'),
        };
    }
}
```

### Audit Logging

```php
class IdempotencyAuditListener
{
    public function handle(IdempotentRequestProcessed $event): void
    {
        AuditLog::create([
            'action' => 'idempotent_request',
            'key' => $event->key,
            'user_id' => $event->request->user()?->id,
            'path' => $event->request->path(),
            'method' => $event->request->method(),
            'status' => $event->response->getStatusCode(),
        ]);
    }
}
```

---

## Next Steps

- [Exceptions](Exceptions) - Error handling
- [Testing](Testing) - Test your event listeners
- [Configuration](Configuration) - Enable/disable logging
