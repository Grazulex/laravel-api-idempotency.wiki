# Laravel API Idempotency

> Complete API idempotency lifecycle management for Laravel - Prevent duplicate operations, ensure safe retries

[![Latest Version on Packagist](https://img.shields.io/packagist/v/grazulex/laravel-api-idempotency.svg?style=flat-square)](https://packagist.org/packages/grazulex/laravel-api-idempotency)
[![Tests](https://github.com/grazulex/laravel-api-idempotency/actions/workflows/tests.yml/badge.svg)](https://github.com/grazulex/laravel-api-idempotency/actions/workflows/tests.yml)
[![Total Downloads](https://img.shields.io/packagist/dt/grazulex/laravel-api-idempotency.svg?style=flat-square)](https://packagist.org/packages/grazulex/laravel-api-idempotency)

---

## What is Laravel API Idempotency?

Laravel API Idempotency is a powerful package that provides **RFC-compliant idempotency support** for Laravel APIs. It prevents duplicate operations by caching responses keyed by a unique `Idempotency-Key` header, ensuring identical requests return identical responses without re-executing the operation.

### The Problem It Solves

In distributed systems and unreliable networks, clients may retry requests that actually succeeded. Without idempotency protection, this leads to:

- **Double charges** in payment systems
- **Duplicate orders** in e-commerce
- **Multiple webhook deliveries**
- **Inconsistent data states**

### Key Features

- **RFC Draft Compliant** - Follows [IETF Idempotency-Key Header Draft](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/)
- **Multiple Storage Drivers** - Cache, Redis, Database, or DynamoDB
- **Payload Fingerprinting** - SHA256 verification prevents key reuse with different data
- **Conflict Detection** - Handles concurrent requests with wait/reject strategies
- **Scoping** - Scope keys to user, tenant, IP, or custom resolver
- **Zero Configuration** - Works out of the box with sensible defaults
- **Artisan Commands** - Stats, cleanup, and management tools
- **Testing Helpers** - Fluent testing API with `IdempotencyFake`

---

## Quick Navigation

| Getting Started | Core Features | Advanced |
|----------------|---------------|----------|
| [Installation](Installation) | [Storage Drivers](Storage-Drivers) | [Scoping](Scoping) |
| [Getting Started](Getting-Started) | [Middleware](Middleware) | [Conflict Handling](Conflict-Handling) |
| [Configuration](Configuration) | [Payload Fingerprinting](Payload-Fingerprinting) | [Events](Events) |
| | [Artisan Commands](Artisan-Commands) | [Exceptions](Exceptions) |
| | | [Testing](Testing) |

---

## Learning Paths

### Beginner Path

1. [Installation](Installation) - Install the package
2. [Getting Started](Getting-Started) - First idempotent endpoint in 5 minutes
3. [Examples](Examples) - Common use cases

### Intermediate Path

1. [Configuration](Configuration) - Customize behavior
2. [Storage Drivers](Storage-Drivers) - Choose your storage backend
3. [Middleware](Middleware) - Route-level options
4. [Artisan Commands](Artisan-Commands) - CLI tools

### Advanced Path

1. [Payload Fingerprinting](Payload-Fingerprinting) - Security features
2. [Scoping](Scoping) - Multi-tenant isolation
3. [Conflict Handling](Conflict-Handling) - Concurrent request strategies
4. [Events](Events) - Hook into idempotency events
5. [Advanced Usage](Advanced-Usage) - Custom implementations

---

## Quick Example

```php
// routes/api.php
Route::post('/payments', [PaymentController::class, 'store'])
    ->middleware('idempotent');
```

Client request:

```bash
curl -X POST https://api.example.com/payments \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: pay_abc123_unique_key" \
  -d '{"amount": 9999, "currency": "EUR"}'
```

**First request:** Executes normally, response cached
**Same key again:** Returns cached response, no re-execution

---

## Requirements

- **PHP:** 8.3+
- **Laravel:** 11.x or 12.x

---

## External Resources

- [GitHub Repository](https://github.com/Grazulex/laravel-api-idempotency)
- [Packagist](https://packagist.org/packages/grazulex/laravel-api-idempotency)
- [Issues & Discussions](https://github.com/Grazulex/laravel-api-idempotency/issues)
- [Changelog](https://github.com/Grazulex/laravel-api-idempotency/releases)

---

## RFC Standards

This package implements the following RFC standard:

| RFC | Description |
|-----|-------------|
| [IETF Idempotency-Key Header Draft](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/) | The Idempotency-Key HTTP Header Field |

---

## License

The MIT License (MIT). Please see [License File](https://github.com/Grazulex/laravel-api-idempotency/blob/main/LICENSE.md) for more information.

## Author

Created by [Jean-Marc Strauven (@Grazulex)](https://github.com/Grazulex)
