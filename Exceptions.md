# Exceptions

Error handling and response formats.

---

## Exception Classes

| Exception | HTTP Status | Code |
|-----------|-------------|------|
| `MissingKeyException` | 400 | `IDEMPOTENCY_KEY_MISSING` |
| `InvalidKeyException` | 400 | `IDEMPOTENCY_KEY_INVALID` |
| `PayloadMismatchException` | 422 | `IDEMPOTENCY_PAYLOAD_MISMATCH` |
| `ConflictException` | 409 | `IDEMPOTENCY_CONFLICT` |

All exceptions extend `IdempotencyException`.

---

## Error Response Format

All errors follow this format:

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

## MissingKeyException

Thrown when key is required but not provided.

**When:** Route has `idempotent:required` middleware and no key header.

```json
{
    "success": false,
    "error": {
        "code": "IDEMPOTENCY_KEY_MISSING",
        "message": "Idempotency-Key header is required for this request."
    }
}
```

**HTTP Status:** 400 Bad Request

---

## InvalidKeyException

Thrown when key format is invalid.

**When:**
- Key too short (< min_length)
- Key too long (> max_length)
- Key contains invalid characters

```json
{
    "success": false,
    "error": {
        "code": "IDEMPOTENCY_KEY_INVALID",
        "message": "Invalid Idempotency-Key format. Key must be 10-255 alphanumeric characters."
    }
}
```

**HTTP Status:** 400 Bad Request

---

## PayloadMismatchException

Thrown when same key is used with different payload.

**When:** Fingerprint of current request doesn't match stored fingerprint.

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

**HTTP Status:** 422 Unprocessable Entity

---

## ConflictException

Thrown when another request with same key is in progress.

**When:** Lock exists on key and strategy is 'reject'.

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

**HTTP Status:** 409 Conflict
**Header:** `Retry-After: 5`

---

## Custom Error Messages

Override messages in config:

```php
// config/api-idempotency.php
'errors' => [
    'missing_key' => [
        'status' => 400,
        'message' => 'Please provide an Idempotency-Key header.',
        'code' => 'IDEMPOTENCY_KEY_MISSING',
    ],
    'invalid_key' => [
        'status' => 400,
        'message' => 'The Idempotency-Key must be 10-255 alphanumeric characters.',
        'code' => 'IDEMPOTENCY_KEY_INVALID',
    ],
    'payload_mismatch' => [
        'status' => 422,
        'message' => 'This key was already used with different data.',
        'code' => 'IDEMPOTENCY_PAYLOAD_MISMATCH',
    ],
    'conflict' => [
        'status' => 409,
        'message' => 'Request in progress. Please retry shortly.',
        'code' => 'IDEMPOTENCY_CONFLICT',
    ],
],
```

---

## Custom Exception Handling

Customize in your exception handler:

```php
// app/Exceptions/Handler.php
use Grazulex\ApiIdempotency\Exceptions\IdempotencyException;

public function render($request, Throwable $exception): Response
{
    if ($exception instanceof IdempotencyException) {
        return response()->json([
            'error' => true,
            'type' => 'idempotency_error',
            'code' => $exception->getErrorCode(),
            'message' => $exception->getMessage(),
        ], $exception->getStatusCode());
    }

    return parent::render($request, $exception);
}
```

---

## Catching Specific Exceptions

```php
use Grazulex\ApiIdempotency\Exceptions\MissingKeyException;
use Grazulex\ApiIdempotency\Exceptions\InvalidKeyException;
use Grazulex\ApiIdempotency\Exceptions\PayloadMismatchException;
use Grazulex\ApiIdempotency\Exceptions\ConflictException;

try {
    // ...
} catch (MissingKeyException $e) {
    // Key was required but missing
} catch (InvalidKeyException $e) {
    // Key format invalid
} catch (PayloadMismatchException $e) {
    // Same key, different payload
} catch (ConflictException $e) {
    // Another request in progress
}
```

---

## Testing Exceptions

```php
public function test_missing_key_returns_400(): void
{
    $this->postJson('/api/payments-required', ['amount' => 1000])
        ->assertStatus(400)
        ->assertJson([
            'success' => false,
            'error' => [
                'code' => 'IDEMPOTENCY_KEY_MISSING',
            ],
        ]);
}

public function test_invalid_key_returns_400(): void
{
    $this->postJson('/api/payments', ['amount' => 1000], [
        'Idempotency-Key' => 'short', // Too short
    ])
        ->assertStatus(400)
        ->assertJson([
            'success' => false,
            'error' => [
                'code' => 'IDEMPOTENCY_KEY_INVALID',
            ],
        ]);
}

public function test_payload_mismatch_returns_422(): void
{
    $key = 'test_key_' . uniqid();

    $this->postJson('/api/payments', ['amount' => 100], [
        'Idempotency-Key' => $key,
    ])->assertStatus(201);

    $this->postJson('/api/payments', ['amount' => 200], [
        'Idempotency-Key' => $key,
    ])
        ->assertStatus(422)
        ->assertJson([
            'success' => false,
            'error' => [
                'code' => 'IDEMPOTENCY_PAYLOAD_MISMATCH',
            ],
        ]);
}
```

---

## Next Steps

- [Events](Events) - Listen for error events
- [Testing](Testing) - Test error scenarios
- [Configuration](Configuration) - Customize error messages
