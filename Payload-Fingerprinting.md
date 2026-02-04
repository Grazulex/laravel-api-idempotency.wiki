# Payload Fingerprinting

Security feature to prevent key reuse with different data.

---

## What is Fingerprinting?

Payload fingerprinting creates a hash of the request to verify that replay requests have the same payload as the original. This prevents:

- **Key reuse attacks** - Using same key with different amounts
- **Accidental collisions** - Same key used for different operations
- **Security vulnerabilities** - Malicious request tampering

---

## How It Works

1. First request with key `pay_abc123`:
   - Fingerprint: `sha256(POST + /payments + {"amount":100})`
   - Stored with response

2. Replay request with same key:
   - Calculate fingerprint
   - Compare with stored fingerprint
   - If different → 422 Payload Mismatch error

---

## Configuration

```php
// config/api-idempotency.php
'fingerprint' => [
    'enabled' => true,
    'algorithm' => 'sha256',
    'include_path' => true,
    'include_method' => true,
    'include_body' => true,
    'exclude_fields' => ['timestamp', 'nonce'],
],
```

### Options

| Option | Default | Description |
|--------|---------|-------------|
| `enabled` | `true` | Enable fingerprinting |
| `algorithm` | `sha256` | Hash algorithm |
| `include_path` | `true` | Include URL path |
| `include_method` | `true` | Include HTTP method |
| `include_body` | `true` | Include request body |
| `exclude_fields` | `[]` | Fields to ignore |

---

## Exclude Fields

Some fields change between retries (timestamps, nonces). Exclude them:

```php
'exclude_fields' => [
    'timestamp',
    'nonce',
    'request_id',
    '_token',
],
```

### Example

Original request:
```json
{
    "amount": 100,
    "timestamp": "2025-01-15T10:00:00Z"
}
```

Retry request:
```json
{
    "amount": 100,
    "timestamp": "2025-01-15T10:00:05Z"
}
```

With `timestamp` excluded, both requests have the same fingerprint.

---

## Disable Fingerprinting

For specific use cases, you can disable fingerprinting:

```php
// Globally
'fingerprint' => [
    'enabled' => false,
],
```

**Warning:** Disabling fingerprinting reduces security. Only do this if you have a specific reason.

---

## Mismatch Error Response

When fingerprints don't match:

```json
{
    "success": false,
    "error": {
        "code": "IDEMPOTENCY_PAYLOAD_MISMATCH",
        "message": "Idempotency-Key has already been used with different request parameters.",
        "details": {
            "original_fingerprint": "sha256:a1b2c3d4e5f6...",
            "current_fingerprint": "sha256:x9y8z7w6v5u4..."
        }
    }
}
```

HTTP Status: **422 Unprocessable Entity**

---

## Security Implications

### With Fingerprinting (Recommended)

```
Client A: POST /payments {amount: 100} key=abc → 201 Created
Client B: POST /payments {amount: 9999} key=abc → 422 Payload Mismatch
```

Attacker cannot reuse a legitimate key to charge a different amount.

### Without Fingerprinting

```
Client A: POST /payments {amount: 100} key=abc → 201 Created
Client B: POST /payments {amount: 9999} key=abc → 201 (cached response for 100)
```

Attacker gets the original response, but their malicious payload is ignored.

---

## Events

Listen for payload mismatches:

```php
use Grazulex\ApiIdempotency\Events\IdempotentPayloadMismatch;

// app/Providers/EventServiceProvider.php
protected $listen = [
    IdempotentPayloadMismatch::class => [
        SecurityAlertListener::class,
    ],
];
```

```php
class SecurityAlertListener
{
    public function handle(IdempotentPayloadMismatch $event): void
    {
        Log::warning('Potential replay attack detected', [
            'key' => $event->key,
            'ip' => $event->request->ip(),
            'original_fingerprint' => $event->originalFingerprint,
            'current_fingerprint' => $event->currentFingerprint,
        ]);
    }
}
```

---

## Next Steps

- [Scoping](Scoping) - Isolate keys by user/tenant
- [Conflict Handling](Conflict-Handling) - Handle concurrent requests
- [Events](Events) - All available events
