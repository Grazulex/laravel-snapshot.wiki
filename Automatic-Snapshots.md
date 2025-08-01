# Automatic Snapshots

Automatic snapshots are created automatically when model events occur (created, updated, deleted). This provides seamless audit trails without manual intervention.

## Overview

When enabled, automatic snapshots capture model state changes triggered by Eloquent model events. This is perfect for:

- **Audit trails** - Track all changes to critical models
- **Compliance** - Meet regulatory requirements automatically  
- **Debugging** - See exactly what changed and when
- **Analytics** - Analyze change patterns over time

## Configuration

### Enable Automatic Snapshots

```php
// config/snapshot.php
'automatic' => [
    'enabled' => true,                              // Master switch
    'events' => ['created', 'updated', 'deleted'],  // Default events to capture
    'exclude_fields' => [                           // Fields to exclude from snapshots
        'updated_at', 
        'created_at', 
        'password', 
        'remember_token'
    ],
    'models' => [
        // Model-specific configuration
        'App\Models\User' => ['created', 'updated'],      
        'App\Models\Order' => ['created', 'updated', 'deleted'],
        'App\Models\Payment' => ['created', 'updated'],
        'App\Models\Product' => ['updated'], // Only track updates (price changes, etc.)
    ],
],
```

### Model Setup

Add the `HasSnapshots` trait to models you want to track:

```php
use Grazulex\LaravelSnapshot\Traits\HasSnapshots;
use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    use HasSnapshots;
    
    protected $fillable = ['name', 'email', 'role'];
}

class Order extends Model  
{
    use HasSnapshots;
    
    protected $fillable = ['customer_name', 'total', 'status'];
}
```

The trait automatically sets up event listeners based on your configuration.

## Event Types

### created

Triggered when a new model instance is created.

```php
// This will create an automatic snapshot
$user = User::create([
    'name' => 'John Doe',
    'email' => 'john@example.com'
]);

// Snapshot created with label like:
// "auto-User-1-created-2024-07-19-10-30-15"
```

### updated

Triggered when an existing model is updated.

```php
$user = User::find(1);
$user->update(['name' => 'John Smith']);
// Snapshot created automatically
```

### deleted

Triggered when a model is deleted (soft or hard delete).

```php
$user = User::find(1);
$user->delete();
// Snapshot created before deletion
```

## Model-Specific Configuration

### Per-Model Events

Configure different events for different models:

```php
'models' => [
    // Track everything for critical audit models
    'App\Models\Transaction' => ['created', 'updated', 'deleted'],
    
    // Only track creation and updates for users
    'App\Models\User' => ['created', 'updated'],
    
    // Only track price/inventory changes for products
    'App\Models\Product' => ['updated'],
    
    // Track payment processing stages
    'App\Models\Payment' => ['created', 'updated'],
],
```

### Custom Model Configuration

Override global settings in individual models:

```php
class Order extends Model
{
    use HasSnapshots;
    
    // Override global automatic events for this model
    protected $snapshotEvents = ['created', 'updated'];
    
    // Override global field exclusions
    protected $snapshotExcludeFields = [
        'updated_at', 'internal_notes', 'tracking_data'
    ];
    
    // Custom snapshot label generation
    protected function generateSnapshotLabel(string $event): string
    {
        return "order-{$this->id}-{$event}-" . now()->format('Y-m-d-H-i-s');
    }
}
```

## Field Exclusion Strategies

### Global Exclusions

```php
'automatic' => [
    'exclude_fields' => [
        // Timestamps (usually not business-critical)
        'updated_at', 'created_at',
        
        // Authentication fields  
        'password', 'remember_token', 'api_token',
        
        // Tracking fields (change frequently)
        'last_login_at', 'login_count', 'view_count',
        
        // Large text fields (may impact performance)
        'notes', 'description', 'content',
        
        // Computed fields
        'full_name', 'display_name',
    ],
],
```

### Model-Specific Exclusions

```php
class User extends Model
{
    use HasSnapshots;
    
    protected $snapshotExcludeFields = [
        'password',
        'remember_token', 
        'email_verified_at',
        'last_seen_at',
    ];
}
```

### Dynamic Field Exclusion

```php
class Order extends Model
{
    use HasSnapshots;
    
    public function getSnapshotExcludeFields(): array
    {
        $exclude = ['updated_at', 'created_at'];
        
        // Exclude sensitive fields for non-admin users
        if (!auth()->user()?->isAdmin()) {
            $exclude[] = 'internal_notes';
            $exclude[] = 'cost_price';
        }
        
        return $exclude;
    }
}
```

## Conditional Snapshots

### Smart Snapshot Creation

Only create snapshots when meaningful changes occur:

```php
class Product extends Model
{
    use HasSnapshots;
    
    protected $snapshotEvents = ['updated'];
    
    public function shouldCreateSnapshot(string $event): bool
    {
        if ($event === 'updated') {
            // Only snapshot if price or stock changed
            return $this->isDirty(['price', 'stock_quantity', 'status']);
        }
        
        return true;
    }
}
```

### Business Logic Conditions

```php
class User extends Model
{
    use HasSnapshots;
    
    public function shouldCreateSnapshot(string $event): bool
    {
        // Don't snapshot test users
        if (str_contains($this->email, '@test.com')) {
            return false;
        }
        
        // Don't snapshot during data imports
        if (app()->runningInConsole() && request()->has('importing')) {
            return false;
        }
        
        // Only snapshot significant profile changes
        if ($event === 'updated') {
            return $this->isDirty(['name', 'email', 'role', 'status']);
        }
        
        return true;
    }
}
```

## Event Hooks

### Pre-Snapshot Processing

```php
class Order extends Model
{
    use HasSnapshots;
    
    public function beforeSnapshotCreation(string $event): void
    {
        // Load relationships that should be included
        $this->load(['customer', 'items.product']);
        
        // Ensure calculated fields are up to date
        $this->calculateTotals();
    }
}
```

### Post-Snapshot Processing

```php
class User extends Model
{
    use HasSnapshots;
    
    public function afterSnapshotCreation(string $label, string $event): void
    {
        // Log important changes
        if ($event === 'updated' && $this->isDirty('role')) {
            Log::info("User role changed", [
                'user_id' => $this->id,
                'old_role' => $this->getOriginal('role'),
                'new_role' => $this->role,
                'snapshot_label' => $label,
            ]);
        }
        
        // Send notifications for critical changes
        if ($this->isDirty(['email', 'role'])) {
            event(new UserProfileChanged($this, $label));
        }
    }
}
```

## Performance Considerations

### Batch Operations

Disable automatic snapshots during bulk operations:

```php
// Temporarily disable automatic snapshots
config(['snapshot.automatic.enabled' => false]);

// Perform bulk operations
User::where('status', 'inactive')->update(['status' => 'archived']);

// Re-enable automatic snapshots
config(['snapshot.automatic.enabled' => true]);
```

### Queue Processing

Process snapshots asynchronously for better performance:

```php
// config/snapshot.php
'automatic' => [
    'queue' => true,           // Process snapshots in queue
    'queue_connection' => 'redis',
    'queue_name' => 'snapshots',
],
```

### Memory Management

```php
class Order extends Model
{
    use HasSnapshots;
    
    protected $snapshotEvents = ['updated'];
    
    public function toSnapshotArray(): array
    {
        // Return only essential data for large models
        return [
            'id' => $this->id,
            'status' => $this->status,
            'total' => $this->total,
            'customer_id' => $this->customer_id,
            // Exclude large relationship data
            'item_count' => $this->items()->count(),
            'last_updated' => $this->updated_at,
        ];
    }
}
```

## Testing Automatic Snapshots

### Unit Tests

```php
use Tests\TestCase;
use App\Models\User;
use Grazulex\LaravelSnapshot\Snapshot;

class AutomaticSnapshotTest extends TestCase
{
    public function test_user_creation_creates_automatic_snapshot()
    {
        $user = User::create([
            'name' => 'John Doe',
            'email' => 'john@example.com'
        ]);
        
        // Check that automatic snapshot was created
        $snapshots = $user->snapshots()->where('event_type', 'created')->get();
        $this->assertCount(1, $snapshots);
        
        $snapshot = $snapshots->first();
        $this->assertEquals('created', $snapshot->event_type);
        $this->assertStringContains('auto-User', $snapshot->label);
    }
    
    public function test_excluded_fields_are_not_in_snapshot()
    {
        $user = User::create([
            'name' => 'John Doe',
            'email' => 'john@example.com',
            'password' => bcrypt('secret')
        ]);
        
        $snapshot = $user->snapshots()->first();
        $data = json_decode($snapshot->data, true);
        
        // Password should be excluded
        $this->assertArrayNotHasKey('password', $data['attributes']);
    }
}
```

### Feature Tests

```php
public function test_order_processing_creates_audit_trail()
{
    $order = Order::create([
        'customer_name' => 'Jane Doe',
        'total' => 100.00,
        'status' => 'pending'
    ]);
    
    // Update order status
    $order->update(['status' => 'processing']);
    $order->update(['status' => 'shipped']);
    $order->update(['status' => 'delivered']);
    
    // Should have 4 snapshots (1 created + 3 updated)
    $this->assertEquals(4, $order->snapshots()->count());
    
    // Verify status progression
    $snapshots = $order->snapshots()->orderBy('created_at')->get();
    $statuses = $snapshots->map(function ($snapshot) {
        $data = json_decode($snapshot->data, true);
        return $data['attributes']['status'];
    });
    
    $this->assertEquals(['pending', 'processing', 'shipped', 'delivered'], $statuses->toArray());
}
```

## Troubleshooting

### Common Issues

#### Snapshots Not Being Created

1. **Check if automatic snapshots are enabled**:
   ```php
   dd(config('snapshot.automatic.enabled'));
   ```

2. **Verify model is configured**:
   ```php
   dd(config('snapshot.automatic.models'));
   ```

3. **Check if trait is added**:
   ```php
   dd(in_array(HasSnapshots::class, class_uses(User::class)));
   ```

#### Performance Issues

1. **Too many snapshots being created**:
   - Add conditions to `shouldCreateSnapshot()`
   - Exclude frequently changing fields
   - Use queue processing

2. **Snapshots too large**:
   - Implement custom `toSnapshotArray()`
   - Exclude relationships
   - Exclude large text fields

#### Storage Issues

1. **Database space concerns**:
   - Enable retention policies
   - Use file storage
   - Implement compression

2. **Permission errors**:
   - Check file storage permissions
   - Verify database write access

### Debug Mode

Enable debug logging for automatic snapshots:

```php
// config/snapshot.php
'debug' => true,

// This will log all automatic snapshot operations
```

## Next Steps

- [Learn about reports and analytics](Reports-Analytics)
- [Explore storage backends](Storage-Backends)
- [See advanced usage patterns](Advanced-Usage)
