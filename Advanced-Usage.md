# Advanced Usage

This guide covers advanced patterns, performance optimization, and sophisticated use cases for Laravel Snapshot.

## Performance Optimization

### Database Optimization

#### Indexing Strategy

```sql
-- Essential indexes for snapshot table
CREATE INDEX idx_snapshots_model_timeline ON snapshots(model_type, model_id, created_at DESC);
CREATE INDEX idx_snapshots_event_type ON snapshots(event_type);
CREATE INDEX idx_snapshots_label_unique ON snapshots(label);
CREATE INDEX idx_snapshots_created_at ON snapshots(created_at);

-- For analytics queries
CREATE INDEX idx_snapshots_model_event ON snapshots(model_type, event_type);
CREATE INDEX idx_snapshots_daily_stats ON snapshots(DATE(created_at), event_type);
```

#### Query Optimization

```php
// Efficient timeline queries
$timeline = ModelSnapshot::where('model_type', User::class)
    ->where('model_id', $userId)
    ->select(['id', 'label', 'event_type', 'created_at']) // Only needed columns
    ->orderBy('created_at', 'desc')
    ->limit(50)
    ->get();

// Efficient statistics queries
$stats = ModelSnapshot::selectRaw('
        model_type,
        event_type, 
        COUNT(*) as count,
        DATE(created_at) as date
    ')
    ->where('created_at', '>=', now()->subDays(30))
    ->groupBy(['model_type', 'event_type', 'date'])
    ->get();
```

### Memory Optimization

#### Smart Field Exclusion

```php
// config/snapshot.php
'serialization' => [
    'include_relationships' => false,  // Skip relationships for performance
    'include_hidden' => false,        // Skip hidden fields
    'max_relationship_depth' => 1,    // Limit relationship depth
    'exclude_large_fields' => true,   // Skip fields over certain size
],

'automatic' => [
    'exclude_fields' => [
        // Exclude frequently changing, non-business fields
        'updated_at', 'last_seen_at', 'login_count',
        
        // Exclude large text fields
        'notes', 'description', 'content',
        
        // Exclude binary data
        'avatar', 'document', 'image_data',
    ],
],
```

#### Batch Processing

```php
// Process snapshots in batches for large datasets
User::chunk(100, function ($users) {
    foreach ($users as $user) {
        if ($this->shouldSnapshot($user)) {
            Snapshot::save($user, "batch-{$user->id}");
        }
    }
});
```

## Custom Storage Drivers

### Redis Storage Implementation

```php
use Grazulex\LaravelSnapshot\Contracts\SnapshotStorage;

class RedisSnapshotStorage implements SnapshotStorage
{
    protected $redis;
    protected $prefix;
    protected $ttl;
    
    public function __construct($prefix = 'snapshots:', $ttl = null)
    {
        $this->redis = app('redis')->connection();
        $this->prefix = $prefix;
        $this->ttl = $ttl; // Time to live in seconds
    }
    
    public function save(string $label, array $data): bool
    {
        $key = $this->prefix . $label;
        $value = json_encode($data);
        
        if ($this->ttl) {
            return $this->redis->setex($key, $this->ttl, $value);
        }
        
        return $this->redis->set($key, $value);
    }
    
    public function load(string $label): ?array
    {
        $data = $this->redis->get($this->prefix . $label);
        return $data ? json_decode($data, true) : null;
    }
    
    public function delete(string $label): bool
    {
        return $this->redis->del($this->prefix . $label) > 0;
    }
    
    public function list(): array
    {
        $keys = $this->redis->keys($this->prefix . '*');
        $snapshots = [];
        
        foreach ($keys as $key) {
            $label = str_replace($this->prefix, '', $key);
            if ($data = $this->load($label)) {
                $snapshots[$label] = $data;
            }
        }
        
        return $snapshots;
    }
    
    public function exists(string $label): bool
    {
        return $this->redis->exists($this->prefix . $label) > 0;
    }
}
```

### S3 Storage Implementation

```php
use Grazulex\LaravelSnapshot\Contracts\SnapshotStorage;
use Illuminate\Support\Facades\Storage;

class S3SnapshotStorage implements SnapshotStorage
{
    protected $disk;
    protected $prefix;
    
    public function __construct(string $disk = 's3', string $prefix = 'snapshots/')
    {
        $this->disk = Storage::disk($disk);
        $this->prefix = $prefix;
    }
    
    public function save(string $label, array $data): bool
    {
        $path = $this->prefix . $label . '.json';
        return $this->disk->put($path, json_encode($data, JSON_PRETTY_PRINT));
    }
    
    public function load(string $label): ?array
    {
        $path = $this->prefix . $label . '.json';
        
        if (!$this->disk->exists($path)) {
            return null;
        }
        
        $content = $this->disk->get($path);
        return json_decode($content, true);
    }
    
    public function delete(string $label): bool
    {
        $path = $this->prefix . $label . '.json';
        return $this->disk->delete($path);
    }
    
    public function list(): array
    {
        $files = $this->disk->files($this->prefix);
        $snapshots = [];
        
        foreach ($files as $file) {
            if (pathinfo($file, PATHINFO_EXTENSION) === 'json') {
                $label = basename($file, '.json');
                if ($data = $this->load($label)) {
                    $snapshots[$label] = $data;
                }
            }
        }
        
        return $snapshots;
    }
    
    public function exists(string $label): bool
    {
        $path = $this->prefix . $label . '.json';
        return $this->disk->exists($path);
    }
}
```

## Advanced Serialization

### Custom Model Serialization

```php
use Grazulex\LaravelSnapshot\Traits\HasSnapshots;

class Order extends Model
{
    use HasSnapshots;
    
    /**
     * Customize how this model is serialized for snapshots
     */
    public function toSnapshotArray(): array
    {
        return [
            'id' => $this->id,
            'customer' => [
                'id' => $this->customer_id,
                'name' => $this->customer->name,
                'email' => $this->customer->email,
            ],
            'items' => $this->items->map(function ($item) {
                return [
                    'product_id' => $item->product_id,
                    'name' => $item->product->name,
                    'price' => $item->price,
                    'quantity' => $item->quantity,
                ];
            }),
            'totals' => [
                'subtotal' => $this->subtotal,
                'tax' => $this->tax,
                'total' => $this->total,
            ],
            'status' => $this->status,
            'metadata' => [
                'payment_method' => $this->payment_method,
                'shipping_address' => $this->shipping_address,
            ],
        ];
    }
}
```

### Global Serialization Hooks

Hooks registered with `Snapshot::beforeSerialization()` and `Snapshot::afterSerialization()` run every time a value is serialized by `Snapshot::serializeModel()`: manual, automatic and scheduled snapshots, and the current state used by `compareWithSnapshot()`.

```php
// In a service provider
use Grazulex\LaravelSnapshot\Snapshot;

public function boot()
{
    // Global pre-serialization hook
    Snapshot::beforeSerialization(function ($model) {
        if (method_exists($model, 'prepareForSnapshot')) {
            return $model->prepareForSnapshot();
        }
        return $model;
    });
    
    // Global post-serialization hook
    Snapshot::afterSerialization(function ($model, $data) {
        // Add metadata
        $data['metadata']['snapshot_version'] = '2.0';
        $data['metadata']['environment'] = app()->environment();
        $data['metadata']['user_id'] = auth()->id();
        
        return $data;
    });
}
```

Rules:

- `beforeSerialization($model)` may return a replacement value. Returning `null` keeps the current value. Return a clone (`clone $model`) rather than changing the model itself: changes made to the instance are kept on your real model. The snapshot record (`model_type`, `model_id`) always refers to the original model.
- `afterSerialization($model, array $data)` receives the value that was serialized and the data array, and must return the data array to store. A non-array return value is ignored.
- Hooks run in registration order. Each `beforeSerialization` hook receives the value returned by the previous one.
- `Snapshot::flushSerializationHooks()` removes every registered hook (useful in tests, since hooks are stored statically).
- Encryption and masking of sensitive fields happen during serialization, before the `afterSerialization` hooks run. Values you add in an `afterSerialization` hook are stored as is.

## Event-Driven Architecture

### Custom Event Listeners

```php
use Grazulex\LaravelSnapshot\Events\SnapshotCreated;
use Grazulex\LaravelSnapshot\Events\SnapshotDeleted;

class SnapshotEventListener
{
    public function handleSnapshotCreated(SnapshotCreated $event)
    {
        // Log snapshot creation
        Log::info('Snapshot created', [
            'label' => $event->label,
            'model_type' => $event->modelType,
            'model_id' => $event->modelId,
        ]);
        
        // Send notification for critical models
        if ($event->modelType === 'App\\Models\\Transaction') {
            $this->notifyAdmins($event);
        }
    }
    
    public function handleSnapshotDeleted(SnapshotDeleted $event)
    {
        // Audit snapshot deletion
        AuditLog::create([
            'action' => 'snapshot_deleted',
            'target' => $event->label,
            'user_id' => auth()->id(),
        ]);
    }
    
    private function notifyAdmins(SnapshotCreated $event)
    {
        Notification::send(
            User::where('role', 'admin')->get(),
            new TransactionSnapshotCreated($event)
        );
    }
}
```

Register the listener methods, for example in the `boot()` method of a service provider:

```php
use Illuminate\Support\Facades\Event;

Event::listen(SnapshotCreated::class, [SnapshotEventListener::class, 'handleSnapshotCreated']);
Event::listen(SnapshotDeleted::class, [SnapshotEventListener::class, 'handleSnapshotDeleted']);
```

Available events (namespace `Grazulex\LaravelSnapshot\Events`):

| Event | Dispatched when | Properties |
|-------|-----------------|------------|
| `SnapshotCreated` | after `Snapshot::save()`, `Snapshot::auto()`, `Snapshot::scheduled()` (and therefore `$model->snapshot()`, automatic snapshots and the scheduling command) | `label`, `modelType`, `modelId` (`null` for non-model values), `eventType`, `data` |
| `SnapshotDeleted` | after `Snapshot::delete()` removed a snapshot (not when the label did not exist) | `label` |
| `SnapshotRestored` | after `restoreFromSnapshot()` or `restoreAsNew()` saved the model (not for dry runs) | `model` (the copy for `restoreAsNew()`), `snapshotId`, `report` |

Bulk deletions made by `Snapshot::clear()`, `snapshot:clear` and `snapshot:prune` do not dispatch `SnapshotDeleted`.

### Async Snapshot Processing

```php
use Illuminate\Bus\Queueable;
use Illuminate\Queue\SerializesModels;
use Illuminate\Contracts\Queue\ShouldQueue;

class CreateSnapshotJob implements ShouldQueue
{
    use Queueable, SerializesModels;
    
    protected $model;
    protected $label;
    
    public function __construct($model, string $label = null)
    {
        $this->model = $model;
        $this->label = $label;
    }
    
    public function handle()
    {
        try {
            Snapshot::save($this->model, $this->label);
        } catch (Exception $e) {
            Log::error('Snapshot creation failed', [
                'model' => get_class($this->model),
                'id' => $this->model->getKey(),
                'error' => $e->getMessage(),
            ]);
            
            throw $e;
        }
    }
}

// Usage
dispatch(new CreateSnapshotJob($order, 'order-processing-complete'));
```

## Multi-Tenant Applications

### Tenant-Aware Storage

```php
class TenantSnapshotStorage implements SnapshotStorage
{
    protected $baseStorage;
    protected $tenantResolver;
    
    public function __construct(SnapshotStorage $baseStorage, $tenantResolver)
    {
        $this->baseStorage = $baseStorage;
        $this->tenantResolver = $tenantResolver;
    }
    
    protected function getTenantPrefix(): string
    {
        $tenant = $this->tenantResolver->current();
        return $tenant ? "tenant_{$tenant->id}_" : '';
    }
    
    public function save(string $label, array $data): bool
    {
        $prefixedLabel = $this->getTenantPrefix() . $label;
        return $this->baseStorage->save($prefixedLabel, $data);
    }
    
    public function load(string $label): ?array
    {
        $prefixedLabel = $this->getTenantPrefix() . $label;
        return $this->baseStorage->load($prefixedLabel);
    }
    
    public function list(): array
    {
        $prefix = $this->getTenantPrefix();
        $allSnapshots = $this->baseStorage->list();
        
        return array_filter($allSnapshots, function ($snapshot, $label) use ($prefix) {
            return str_starts_with($label, $prefix);
        }, ARRAY_FILTER_USE_BOTH);
    }
}
```

### Tenant-Specific Configuration

```php
// config/snapshot.php
'multi_tenant' => [
    'enabled' => true,
    'tenant_column' => 'tenant_id',
    'isolation_level' => 'strict', // strict, loose, shared
],

'per_tenant_config' => [
    'tenant_1' => [
        'retention' => ['days' => 365], // Longer retention for premium
        'automatic' => ['enabled' => true],
    ],
    'tenant_2' => [
        'retention' => ['days' => 30],  // Standard retention
        'automatic' => ['enabled' => false],
    ],
],
```

## Data Migration Patterns

### Version Migration

```php
class SnapshotVersionMigrator
{
    public function migrateToV2()
    {
        $snapshots = Snapshot::list();
        
        foreach ($snapshots as $label => $data) {
            if ($this->needsMigration($data)) {
                $migratedData = $this->migrateData($data);
                Snapshot::save($label . '_v2', $migratedData);
                Snapshot::delete($label);
            }
        }
    }
    
    protected function needsMigration(array $data): bool
    {
        return !isset($data['version']) || $data['version'] < 2;
    }
    
    protected function migrateData(array $data): array
    {
        // Migrate data structure
        $migrated = [
            'version' => 2,
            'model' => [
                'type' => $data['model_type'],
                'id' => $data['model_id'],
                'attributes' => $data['data']['attributes'] ?? [],
                'relationships' => $data['data']['relationships'] ?? [],
            ],
            'meta' => [
                'event_type' => $data['event_type'],
                'created_at' => $data['created_at'],
                'snapshot_version' => '2.0',
            ],
        ];
        
        return $migrated;
    }
}
```

### Export/Import Tools

```php
class SnapshotPortabilityTool
{
    public function export(string $format = 'json'): string
    {
        $snapshots = Snapshot::list();
        
        switch ($format) {
            case 'json':
                return json_encode($snapshots, JSON_PRETTY_PRINT);
                
            case 'csv':
                return $this->exportToCsv($snapshots);
                
            case 'sql':
                return $this->exportToSql($snapshots);
                
            default:
                throw new InvalidArgumentException("Unsupported format: {$format}");
        }
    }
    
    public function import(string $data, string $format = 'json'): int
    {
        switch ($format) {
            case 'json':
                $snapshots = json_decode($data, true);
                break;
                
            case 'csv':
                $snapshots = $this->importFromCsv($data);
                break;
                
            default:
                throw new InvalidArgumentException("Unsupported format: {$format}");
        }
        
        $imported = 0;
        foreach ($snapshots as $label => $snapshot) {
            if (Snapshot::save($label, $snapshot)) {
                $imported++;
            }
        }
        
        return $imported;
    }
}
```

## Integration Patterns

### API Integration

```php
class SnapshotApiController extends Controller
{
    public function index(Request $request)
    {
        $snapshots = ModelSnapshot::query()
            ->when($request->model, fn($q) => $q->where('model_type', $request->model))
            ->when($request->event, fn($q) => $q->where('event_type', $request->event))
            ->orderBy('created_at', 'desc')
            ->paginate(50);
            
        return response()->json($snapshots);
    }
    
    public function store(Request $request)
    {
        $validated = $request->validate([
            'model_type' => 'required|string',
            'model_id' => 'required',
            'label' => 'sometimes|string',
        ]);
        
        $modelClass = $validated['model_type'];
        $model = $modelClass::findOrFail($validated['model_id']);
        
        $snapshot = Snapshot::save($model, $validated['label'] ?? null);
        
        return response()->json(['snapshot' => $snapshot], 201);
    }
    
    public function diff(Request $request, string $labelA, string $labelB)
    {
        $diff = Snapshot::diff($labelA, $labelB);
        return response()->json(['diff' => $diff]);
    }
}
```

### Webhook Integration

```php
class SnapshotWebhookService
{
    public function sendWebhook(string $event, array $data)
    {
        $webhookUrl = config('snapshot.webhook_url');
        
        if (!$webhookUrl) {
            return;
        }
        
        $payload = [
            'event' => $event,
            'data' => $data,
            'timestamp' => now()->toISOString(),
            'signature' => $this->generateSignature($data),
        ];
        
        Http::post($webhookUrl, $payload);
    }
    
    protected function generateSignature(array $data): string
    {
        $secret = config('snapshot.webhook_secret');
        return hash_hmac('sha256', json_encode($data), $secret);
    }
}
```

## Security & Compliance

### Sensitive Fields: Encryption and Masking

Besides removing fields with `automatic.exclude_fields`, you can keep a field in snapshots but protect it:

- **Encrypted fields** are stored encrypted with the application key (`APP_KEY`, through Laravel's encrypter) and decrypted when the model is restored.
- **Masked fields** are replaced by a fixed mask value (`********` by default). The real value is never stored, so a restore leaves the current value unchanged.

Declare them on the model (the model must use `HasSnapshots`):

```php
use Grazulex\LaravelSnapshot\Traits\HasSnapshots;

class Customer extends Model
{
    use HasSnapshots;

    protected $snapshotEncrypted = ['phone', 'birth_date'];

    protected $snapshotMasked = ['national_id'];
}
```

You can also override `getSnapshotEncryptedFields()` and `getSnapshotMaskedFields()` for dynamic rules, or declare the fields in `config/snapshot.php`, which also works for models that do not use the trait:

```php
'sensitive' => [
    'mask' => '********',
    'models' => [
        App\Models\Customer::class => [
            'encrypt' => ['phone', 'birth_date'],
            'mask' => ['national_id'],
        ],
    ],
],
```

Fields from the configuration and from the model are merged. A field declared both as encrypted and masked is masked. Excluded fields are removed first.

The protection applies to both `attributes` and `original` in the stored data, and the snapshot records which fields were processed:

```php
[
    'class' => 'App\Models\Customer',
    'attributes' => [
        'id' => 12,
        'phone' => 'eyJpdiI6...',        // ciphertext
        'national_id' => '********',     // mask
        // ...
    ],
    'original' => [/* same treatment */],
    'encrypted' => ['phone'],
    'masked' => ['national_id'],
    // ...
]
```

How the package reads protected snapshots:

| Operation | Encrypted fields | Masked fields |
|-----------|------------------|---------------|
| `restoreFromSnapshot()` / `restoreAsNew()` / `snapshot:restore` | Decrypted and restored | Skipped (reported as `masked`), current value kept |
| `Snapshot::diff()` / `compareWithSnapshot()` | Compared (and returned) decrypted | Compared as the mask |
| `changed_fields` metadata | Compared decrypted | Never reported as changed |
| `Snapshot::load()`, timelines, reports | Returned as stored (ciphertext) | Returned as the mask |
| `snapshot:restore` preview table | Shown as `[encrypted]` | Not shown |

Use `Snapshot::decryptSnapshot($data)` to read a stored snapshot with its encrypted fields decrypted, and `Snapshot::restorableAttributes($data)` to get the attributes a restore would write.

> Encrypted values depend on `APP_KEY`. After a key rotation, old values cannot be decrypted: `restoreFromSnapshot()` throws `Illuminate\Contracts\Encryption\DecryptException` (the `snapshot:restore` command reports an error), while diffs keep the stored ciphertext. Keep previous keys in `APP_PREVIOUS_KEYS` to stay able to decrypt them.

### Hidden Attributes

By default snapshots use `toArray()`, so attributes listed in the model's `$hidden` are not stored in `attributes`. Set `serialization.include_hidden` to `true` to include them; combine it with `$snapshotEncrypted` to keep such fields protected. Fields in `automatic.exclude_fields` are still removed.

### Request Metadata (GDPR)

Every snapshot stored in the database records the user ID, IP address and user agent in its `metadata`. Disable the IP address and user agent capture when you must not store this personal data:

```php
'metadata' => [
    'capture_ip_address' => false,
    'capture_user_agent' => false,
],
```

The `ip_address` and `user_agent` keys are then stored as `null`.

### Access Control

```php
class SecureSnapshotService
{
    public function canViewSnapshot(User $user, string $label): bool
    {
        $snapshot = Snapshot::load($label);
        
        if (!$snapshot) {
            return false;
        }
        
        // Check if user can view this model type
        $modelType = $snapshot['model_type'];
        if (!$user->can('view-snapshots', $modelType)) {
            return false;
        }
        
        // Check if user can view this specific model instance
        $modelClass = $snapshot['model_type'];
        $model = $modelClass::find($snapshot['model_id']);
        
        return $user->can('view', $model);
    }
    
    public function canCreateSnapshot(User $user, $model): bool
    {
        return $user->can('create-snapshots') && 
               $user->can('view', $model);
    }
}
```

## Next Steps

- [Explore automatic snapshots](Automatic-Snapshots)
- [Learn about reports and analytics](Reports-Analytics)
- [See troubleshooting guide](Troubleshooting)
