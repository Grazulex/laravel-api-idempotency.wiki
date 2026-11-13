# Storage Drivers

Choose where to store idempotency records.

---

## Available Drivers

| Driver | Use Case | Pros | Cons |
|--------|----------|------|------|
| **cache** | Default, simple setups | Zero config, fast | Limited querying |
| **redis** | Production, high traffic | Fast, scalable, TTL | Requires Redis |
| **database** | Auditability, debugging | Queryable, persistent | Slower |
| **dynamodb** | AWS, serverless | Scalable, managed | AWS dependency |

---

## Cache Driver (Default)

Uses Laravel's cache system. Best for simple setups.

```php
// config/api-idempotency.php
'driver' => 'cache',

'drivers' => [
    'cache' => [
        'store' => env('API_IDEMPOTENCY_CACHE_STORE', 'default'),
        'prefix' => 'idempotency:',
    ],
],
```

### Configuration

- **store**: Which cache store to use (`file`, `redis`, `memcached`, etc.)
- **prefix**: Key prefix to avoid collisions

### Example: Use Redis Cache Store

```env
API_IDEMPOTENCY_CACHE_STORE=redis
```

---

## Redis Driver

Direct Redis connection with native TTL support.

```php
// config/api-idempotency.php
'driver' => 'redis',

'drivers' => [
    'redis' => [
        'connection' => env('API_IDEMPOTENCY_REDIS_CONNECTION', 'default'),
        'prefix' => 'idempotency:',
    ],
],
```

### Configuration

- **connection**: Redis connection from `config/database.php`
- **prefix**: Key prefix

### Setup Redis Connection

```php
// config/database.php
'redis' => [
    'idempotency' => [
        'url' => env('REDIS_URL'),
        'host' => env('REDIS_HOST', '127.0.0.1'),
        'password' => env('REDIS_PASSWORD'),
        'port' => env('REDIS_PORT', '6379'),
        'database' => env('REDIS_IDEMPOTENCY_DB', '2'),
    ],
],
```

```env
API_IDEMPOTENCY_REDIS_CONNECTION=idempotency
```

---

## Database Driver

Stores in a database table. Best for auditability.

```php
// config/api-idempotency.php
'driver' => 'database',

'drivers' => [
    'database' => [
        'connection' => env('DB_CONNECTION', 'mysql'),
        'table' => 'idempotency_keys',
    ],
],
```

### Run Migrations

```bash
php artisan vendor:publish --tag="api-idempotency-migrations"
php artisan migrate
```

### Table Schema

```php
Schema::create('idempotency_keys', function (Blueprint $table) {
    $table->id();
    $table->string('key', 255);
    $table->string('scope')->nullable();
    $table->string('fingerprint', 64)->nullable();
    $table->string('method', 10);
    $table->string('path', 500);
    $table->unsignedSmallInteger('status_code');
    $table->json('response_headers')->nullable();
    $table->longText('response_body')->nullable();
    $table->unsignedInteger('response_size')->default(0);
    $table->enum('state', ['processing', 'completed', 'failed'])->default('processing');
    $table->timestamp('locked_until')->nullable();
    $table->timestamp('created_at');
    $table->timestamp('expires_at');

    $table->unique(['key', 'scope']);
    $table->index(['state', 'locked_until']);
    $table->index('expires_at');
});
```

### Cleanup Expired Records

```bash
php artisan idempotency:cleanup
```

Or schedule it:

```php
// app/Console/Kernel.php
$schedule->command('idempotency:cleanup')->daily();
```

---

## DynamoDB Driver

For AWS serverless architectures.

```php
// config/api-idempotency.php
'driver' => 'dynamodb',

'drivers' => [
    'dynamodb' => [
        'table' => env('API_IDEMPOTENCY_DYNAMODB_TABLE', 'idempotency_keys'),
        'region' => env('AWS_DEFAULT_REGION', 'eu-west-1'),
    ],
],
```

### Create DynamoDB Table

```bash
aws dynamodb create-table \
    --table-name idempotency_keys \
    --attribute-definitions \
        AttributeName=key,AttributeType=S \
        AttributeName=scope,AttributeType=S \
    --key-schema \
        AttributeName=key,KeyType=HASH \
        AttributeName=scope,KeyType=RANGE \
    --billing-mode PAY_PER_REQUEST \
    --region eu-west-1
```

### Enable TTL

```bash
aws dynamodb update-time-to-live \
    --table-name idempotency_keys \
    --time-to-live-specification "Enabled=true,AttributeName=expires_at"
```

### IAM Permissions

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "dynamodb:GetItem",
                "dynamodb:PutItem",
                "dynamodb:UpdateItem",
                "dynamodb:DeleteItem",
                "dynamodb:Query",
                "dynamodb:Scan"
            ],
            "Resource": "arn:aws:dynamodb:*:*:table/idempotency_keys"
        }
    ]
}
```

---

## Encrypted Response Bodies

Every driver can store response bodies encrypted with `APP_KEY`: set `API_IDEMPOTENCY_ENCRYPT=true` (`storage.encrypt`). Encryption happens before the record reaches the driver, so it works the same for cache, Redis, database, DynamoDB and custom drivers. See [Configuration](Configuration#encrypting-stored-responses).

---

## Choosing a Driver

### Use **cache** when:
- Simple setup, single server
- Don't need persistence across deployments
- Using Redis as cache anyway

### Use **redis** when:
- High traffic, production environment
- Need fast lookups with TTL
- Multiple servers sharing state

### Use **database** when:
- Need audit trail
- Want to query/debug idempotency records
- Already have database infrastructure

### Use **dynamodb** when:
- Running on AWS Lambda/serverless
- Need automatic scaling
- Want managed infrastructure

---

## Next Steps

- [Configuration](Configuration) - Full configuration reference
- [Conflict Handling](Conflict-Handling) - Handle concurrent requests
