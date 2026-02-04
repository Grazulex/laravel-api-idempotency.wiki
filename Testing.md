# Testing

Test idempotency in your application.

---

## IdempotencyFake

Swap the real implementation with a fake for unit tests.

```php
use Grazulex\ApiIdempotency\Facades\Idempotency;

public function test_service_handles_idempotency(): void
{
    Idempotency::fake();

    // Your test code...

    Idempotency::assertStored('expected_key');
    Idempotency::assertReplayed('expected_key');
    Idempotency::assertStoredCount(5);
}
```

---

## Available Assertions

### assertStored

Assert a key was stored.

```php
Idempotency::assertStored('pay_abc123');

// With callback
Idempotency::assertStored('pay_abc123', function ($record) {
    return $record->statusCode === 201;
});
```

### assertNotStored

Assert a key was not stored.

```php
Idempotency::assertNotStored('pay_invalid');
```

### assertReplayed

Assert a key was replayed (cache hit).

```php
Idempotency::assertReplayed('pay_abc123');
```

### assertNotReplayed

Assert a key was not replayed.

```php
Idempotency::assertNotReplayed('pay_new_key');
```

### assertStoredCount

Assert the number of keys stored.

```php
Idempotency::assertStoredCount(5);
```

### assertNothingStored

Assert no keys were stored.

```php
Idempotency::assertNothingStored();
```

---

## Integration Tests

Test full request flow without faking.

### Basic Idempotency Test

```php
public function test_request_is_idempotent(): void
{
    $key = 'test_key_' . uniqid();
    $payload = ['amount' => 9999, 'currency' => 'EUR'];

    // First request
    $response1 = $this->postJson('/api/payments', $payload, [
        'Idempotency-Key' => $key,
    ]);

    $response1->assertStatus(201)
        ->assertHeader('Idempotency-Key', $key)
        ->assertHeader('X-Idempotent-Replayed', 'false');

    // Second request with same key
    $response2 = $this->postJson('/api/payments', $payload, [
        'Idempotency-Key' => $key,
    ]);

    $response2->assertStatus(201)
        ->assertHeader('X-Idempotent-Replayed', 'true')
        ->assertJson($response1->json());

    // Verify only one record was created
    $this->assertDatabaseCount('payments', 1);
}
```

### Payload Mismatch Test

```php
public function test_different_payload_with_same_key_fails(): void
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

### Missing Required Key Test

```php
public function test_missing_required_key_returns_400(): void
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
```

### Invalid Key Format Test

```php
public function test_invalid_key_format_returns_400(): void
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
```

### Different Keys Test

```php
public function test_different_keys_create_different_responses(): void
{
    $key1 = 'test_key_1_' . uniqid();
    $key2 = 'test_key_2_' . uniqid();

    $response1 = $this->postJson('/api/payments', ['amount' => 100], [
        'Idempotency-Key' => $key1,
    ]);

    $response2 = $this->postJson('/api/payments', ['amount' => 200], [
        'Idempotency-Key' => $key2,
    ]);

    $this->assertNotEquals(
        $response1->json('data.id'),
        $response2->json('data.id')
    );
}
```

---

## Testing Events

```php
use Illuminate\Support\Facades\Event;
use Grazulex\ApiIdempotency\Events\IdempotentRequestProcessed;
use Grazulex\ApiIdempotency\Events\IdempotentRequestReplayed;

public function test_events_are_fired(): void
{
    Event::fake([
        IdempotentRequestProcessed::class,
        IdempotentRequestReplayed::class,
    ]);

    $key = 'test_key_' . uniqid();

    // First request
    $this->postJson('/api/payments', ['amount' => 100], [
        'Idempotency-Key' => $key,
    ]);

    Event::assertDispatched(IdempotentRequestProcessed::class);

    // Replay
    $this->postJson('/api/payments', ['amount' => 100], [
        'Idempotency-Key' => $key,
    ]);

    Event::assertDispatched(IdempotentRequestReplayed::class);
}
```

---

## Testing with Database Driver

```php
use Illuminate\Foundation\Testing\RefreshDatabase;

class IdempotencyTest extends TestCase
{
    use RefreshDatabase;

    public function test_key_is_stored_in_database(): void
    {
        $key = 'test_key_' . uniqid();

        $this->postJson('/api/payments', ['amount' => 100], [
            'Idempotency-Key' => $key,
        ]);

        $this->assertDatabaseHas('idempotency_keys', [
            'key' => $key,
            'state' => 'completed',
        ]);
    }
}
```

---

## Test Helpers in Your Tests

```php
// tests/TestCase.php
abstract class TestCase extends BaseTestCase
{
    protected function postWithIdempotency(
        string $uri,
        array $data = [],
        ?string $key = null
    ) {
        $key ??= 'test_' . uniqid();

        return $this->postJson($uri, $data, [
            'Idempotency-Key' => $key,
        ]);
    }

    protected function assertIdempotent(string $uri, array $data): void
    {
        $key = 'test_' . uniqid();

        $response1 = $this->postJson($uri, $data, [
            'Idempotency-Key' => $key,
        ]);

        $response2 = $this->postJson($uri, $data, [
            'Idempotency-Key' => $key,
        ]);

        $this->assertEquals(
            $response1->json(),
            $response2->json(),
            'Responses should be identical for idempotent requests'
        );
    }
}
```

---

## Next Steps

- [Examples](Examples) - More test examples
- [Events](Events) - Testing events
- [Exceptions](Exceptions) - Testing error cases
