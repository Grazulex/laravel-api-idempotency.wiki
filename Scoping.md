# Scoping

Isolate idempotency keys by user, tenant, or custom scope.

---

## Why Scoping?

Without scoping, idempotency keys are global:

```
User A: key=abc123 → Creates payment #1
User B: key=abc123 → Gets User A's cached response (wrong!)
```

With scoping, keys are isolated:

```
User A: scope=user_1 + key=abc123 → Creates payment #1
User B: scope=user_2 + key=abc123 → Creates payment #2 (correct!)
```

---

## Configuration

```php
// config/api-idempotency.php
'scope' => [
    'enabled' => true,
    'resolver' => 'user',
],
```

---

## Built-in Resolvers

### User Scope (Default)

Scope to authenticated user ID:

```php
'scope' => [
    'enabled' => true,
    'resolver' => 'user',
],
```

Effective key: `user_{id}:{key}`

---

### Tenant Scope

Scope to user's team/tenant:

```php
'scope' => [
    'enabled' => true,
    'resolver' => 'tenant',
],
```

Requires `team_id` or `tenant_id` on User model.

Effective key: `tenant_{id}:{key}`

---

### IP Scope

Scope to client IP address:

```php
'scope' => [
    'enabled' => true,
    'resolver' => 'ip',
],
```

Effective key: `ip_{address}:{key}`

Useful for:
- Public endpoints without authentication
- Rate limiting scenarios
- Anonymous submissions

---

## Custom Resolvers

### Callable in Config

```php
'scope' => [
    'enabled' => true,
    'resolver' => fn($request) => $request->user()?->organization_id,
],
```

### Class-based Resolver

```php
// config/api-idempotency.php
'scope' => [
    'enabled' => true,
    'resolver' => App\Idempotency\OrganizationScopeResolver::class,
],
```

```php
// app/Idempotency/OrganizationScopeResolver.php
namespace App\Idempotency;

use Grazulex\ApiIdempotency\Contracts\ScopeResolverInterface;
use Illuminate\Http\Request;

class OrganizationScopeResolver implements ScopeResolverInterface
{
    public function resolve(Request $request): ?string
    {
        return $request->user()?->organization_id;
    }
}
```

---

## Route-Level Scope Override

Override scope per route:

```php
// Use team scope for this route
Route::post('/team/{team}/invoices', InvoiceController::class)
    ->middleware('idempotent:scope=team');

// Use IP scope for public endpoint
Route::post('/feedback', FeedbackController::class)
    ->middleware('idempotent:scope=ip');

// Use user scope (default)
Route::post('/payments', PaymentController::class)
    ->middleware('idempotent:scope=user');
```

---

## Disable Scoping

For truly global keys (rare):

```php
'scope' => [
    'enabled' => false,
],
```

**Warning:** This allows key collisions between users.

---

## Multi-Tenant Example

```php
// Custom resolver for multi-tenant app
'scope' => [
    'enabled' => true,
    'resolver' => function ($request) {
        // Try tenant from route parameter
        if ($tenantId = $request->route('tenant')) {
            return "tenant_{$tenantId}";
        }
        
        // Fall back to user's tenant
        if ($tenant = $request->user()?->currentTenant) {
            return "tenant_{$tenant->id}";
        }
        
        // Guest users scoped by IP
        return "ip_{$request->ip()}";
    },
],
```

---

## Database Storage

When using the database driver, scope is stored as a column:

```sql
SELECT * FROM idempotency_keys 
WHERE key = 'pay_abc123' 
AND scope = 'user_42';
```

Query by scope:

```php
DB::table('idempotency_keys')
    ->where('scope', 'user_42')
    ->get();
```

---

## Next Steps

- [Conflict Handling](Conflict-Handling) - Handle concurrent requests
- [Configuration](Configuration) - Global settings
- [Storage Drivers](Storage-Drivers) - Storage options
