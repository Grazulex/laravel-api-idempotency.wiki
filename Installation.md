# Installation

Install the package via Composer.

---

## Requirements

- PHP 8.3+
- Laravel 11.x or 12.x

---

## Install via Composer

```bash
composer require grazulex/laravel-api-idempotency
```

---

## Publish Configuration

Publish the configuration file to customize settings:

```bash
php artisan vendor:publish --tag="api-idempotency-config"
```

This creates `config/api-idempotency.php` with all available options.

---

## Database Driver (Optional)

If you plan to use the database driver for storage, publish and run the migrations:

```bash
php artisan vendor:publish --tag="api-idempotency-migrations"
php artisan migrate
```

This creates the `idempotency_keys` table.

---

## Verify Installation

Check that the middleware is registered:

```bash
php artisan route:list --name=idempotent
```

Or test with a simple route:

```php
// routes/api.php
Route::post('/test-idempotency', function () {
    return response()->json(['message' => 'OK', 'time' => now()], 201);
})->middleware('idempotent');
```

```bash
curl -X POST http://your-app.test/api/test-idempotency \
  -H "Idempotency-Key: test_key_123456"
```

---

## Next Steps

- [Getting Started](Getting-Started) - Your first idempotent endpoint
- [Configuration](Configuration) - Customize the package
- [Storage Drivers](Storage-Drivers) - Choose your storage backend
