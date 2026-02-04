# Artisan Commands

CLI tools for managing idempotency.

---

## Available Commands

| Command | Description |
|---------|-------------|
| `idempotency:stats` | View statistics |
| `idempotency:cleanup` | Remove expired records |
| `idempotency:forget` | Remove specific key |
| `idempotency:list` | List recent keys |

---

## idempotency:stats

View idempotency statistics.

```bash
php artisan idempotency:stats
```

**Output:**

```
┌─────────────────┬─────────┐
│ Metric          │ Value   │
├─────────────────┼─────────┤
│ Total Keys      │ 15,432  │
│ Hits (24h)      │ 342     │
│ Hit Rate        │ 2.2%    │
│ Avg Response    │ 1.2 KB  │
│ Storage Used    │ 18.5 MB │
└─────────────────┴─────────┘
```

### Options

```bash
# JSON output
php artisan idempotency:stats --json

# Specific time period
php artisan idempotency:stats --period=7d
```

---

## idempotency:cleanup

Remove expired idempotency records.

```bash
php artisan idempotency:cleanup
```

**Output:**

```
Cleaned up 1,523 expired idempotency records.
```

### Options

```bash
# Dry run (preview without deleting)
php artisan idempotency:cleanup --dry-run

# Force without confirmation
php artisan idempotency:cleanup --force
```

### Scheduling

Run cleanup automatically:

```php
// app/Console/Kernel.php
protected function schedule(Schedule $schedule): void
{
    $schedule->command('idempotency:cleanup')
        ->daily()
        ->at('03:00');
}
```

**Note:** For Cache and Redis drivers, TTL handles expiration automatically. This command is mainly useful for the Database driver.

---

## idempotency:forget

Remove a specific idempotency key.

```bash
php artisan idempotency:forget pay_abc123
```

**Output:**

```
Idempotency key 'pay_abc123' has been removed.
```

### Use Cases

- Customer support: Allow retry of failed payment
- Debugging: Clear stuck key
- Testing: Reset state

### Options

```bash
# With scope
php artisan idempotency:forget pay_abc123 --scope=user_42
```

---

## idempotency:list

List recent idempotency records.

```bash
php artisan idempotency:list
```

**Output:**

```
┌─────────────────────┬─────────┬────────┬─────────────────────┬────────┐
│ Key                 │ Scope   │ Status │ Created             │ State  │
├─────────────────────┼─────────┼────────┼─────────────────────┼────────┤
│ pay_abc123456789    │ user_42 │ 201    │ 2025-01-15 10:30:00 │ done   │
│ pay_def987654321    │ user_42 │ 201    │ 2025-01-15 10:28:00 │ done   │
│ ord_xyz111222333    │ user_15 │ 201    │ 2025-01-15 10:25:00 │ done   │
└─────────────────────┴─────────┴────────┴─────────────────────┴────────┘

Showing 3 of 15,432 records
```

### Options

```bash
# Limit results
php artisan idempotency:list --limit=50

# Filter by scope
php artisan idempotency:list --scope=user_42

# Filter by status code
php artisan idempotency:list --status=201

# Filter by state
php artisan idempotency:list --state=processing
```

### JSON Output

```bash
php artisan idempotency:list --json
```

```json
[
    {
        "key": "pay_abc123456789",
        "scope": "user_42",
        "status_code": 201,
        "created_at": "2025-01-15T10:30:00+00:00",
        "state": "completed"
    }
]
```

---

## Driver Support

| Command | Cache | Redis | Database | DynamoDB |
|---------|-------|-------|----------|----------|
| `stats` | Limited | Full | Full | Full |
| `cleanup` | N/A* | N/A* | Full | N/A* |
| `forget` | Full | Full | Full | Full |
| `list` | Limited | Limited | Full | Full |

*TTL handles expiration automatically for these drivers.

---

## CI/CD Integration

### Health Check

```bash
# Check if service is working
php artisan idempotency:stats --json | jq '.total_keys'
```

### Monitoring Script

```bash
#!/bin/bash
STATS=$(php artisan idempotency:stats --json)
HIT_RATE=$(echo $STATS | jq '.hit_rate')

if (( $(echo "$HIT_RATE > 10" | bc -l) )); then
    echo "Warning: High idempotency hit rate: $HIT_RATE%"
    # Send alert
fi
```

---

## Next Steps

- [Configuration](Configuration) - Driver settings
- [Storage Drivers](Storage-Drivers) - Choose your backend
- [Testing](Testing) - Test your setup
