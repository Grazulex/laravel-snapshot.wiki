# API Reference

This document provides a comprehensive reference for all Laravel Snapshot classes and methods.

## Core Classes

### Snapshot

The main static class for creating, loading, and comparing snapshots.

#### Methods

##### `save($model, string $label = null): array`

Create a manual snapshot with a given label.

**Parameters:**
- `$model` - The model, array, object, or primitive to snapshot
- `$label` - Unique label for the snapshot (optional, auto-generated if null)

**Returns:** Array containing the saved snapshot data

**Example:**
```php
$snapshot = Snapshot::save($user, 'user-before-update');
$autoLabeled = Snapshot::save($user); // Auto-generates label
```

##### `auto($model, string $eventType): array`

Create an automatic snapshot triggered by model events.

**Parameters:**
- `$model` - The model instance
- `$eventType` - Event type ('created', 'updated', 'deleted')

**Returns:** Array containing the saved snapshot data

**Example:**
```php
$snapshot = Snapshot::auto($user, 'updated');
```

##### `load(string $label): ?array`

Load a snapshot by its label.

**Parameters:**
- `$label` - The snapshot label

**Returns:** Snapshot data array or null if not found

**Example:**
```php
$snapshot = Snapshot::load('user-before-update');
if ($snapshot) {
    echo $snapshot['model_type']; // "App\Models\User"
    echo $snapshot['data']['attributes']['name']; // User's name
}
```

##### `diff(string $labelA, string $labelB): array`

Compare two snapshots and return differences.

**Parameters:**
- `$labelA` - First snapshot label
- `$labelB` - Second snapshot label

**Returns:** Array with 'added', 'modified', 'removed' keys

**Example:**
```php
$diff = Snapshot::diff('user-before', 'user-after');
/*
[
    'modified' => [
        'name' => ['from' => 'Old Name', 'to' => 'New Name']
    ],
    'added' => [
        'phone' => '+1234567890'
    ],
    'removed' => [
        'old_field' => 'old_value'
    ]
]
*/
```

**Throws:** `InvalidArgumentException` if snapshot not found

##### `list(): array`

List all available snapshots.

**Returns:** Array of snapshot data indexed by label

**Example:**
```php
$snapshots = Snapshot::list();
foreach ($snapshots as $label => $data) {
    echo "{$label}: {$data['created_at']}\n";
}
```

##### `delete(string $label): bool`

Delete a snapshot by label.

**Parameters:**
- `$label` - The snapshot label to delete

**Returns:** True if deleted successfully, false otherwise

Dispatches the [`SnapshotDeleted`](#snapshotdeleted) event when a snapshot was deleted.

**Example:**
```php
$deleted = Snapshot::delete('old-snapshot');
```

##### `clear(string $modelType = null): int`

Delete multiple snapshots with optional filtering. Does not dispatch `SnapshotDeleted`.

**Parameters:**
- `$modelType` - Optional model class to filter by

**Returns:** Number of snapshots deleted

**Example:**
```php
$deletedCount = Snapshot::clear(); // Delete all
$userDeleted = Snapshot::clear('App\Models\User'); // Delete User snapshots only
```

##### `exists(string $label): bool`

Check if a snapshot exists.

**Parameters:**
- `$label` - The snapshot label

**Returns:** True if snapshot exists, false otherwise

**Example:**
```php
if (Snapshot::exists('important-snapshot')) {
    $data = Snapshot::load('important-snapshot');
}
```

##### `setStorage(SnapshotStorage $storage): void`

Change the storage backend.

**Parameters:**
- `$storage` - Storage implementation

**Example:**
```php
use Grazulex\LaravelSnapshot\Storage\ArrayStorage;
Snapshot::setStorage(new ArrayStorage());
```

##### `getStorage(): SnapshotStorage`

Get the current storage backend.

**Returns:** Current storage implementation

##### `stats($model = null): StatsBuilder`

Get statistics builder for snapshots.

**Parameters:**
- `$model` - Optional model instance to filter statistics

**Returns:** Statistics builder instance

**Example:**
```php
$globalStats = Snapshot::stats()->get();
$userStats = Snapshot::stats($user)->changeFrequency()->get();
```

##### `decryptSnapshot(array $data): array`

Return a copy of serialized snapshot data with its encrypted fields decrypted (in both `attributes` and `original`). Masked fields keep their mask value. A value that cannot be decrypted, for example after an application key rotation, is left as stored. See [Sensitive Fields](Advanced-Usage#sensitive-fields-encryption-and-masking).

**Example:**
```php
$snapshot = Snapshot::load('user-backup');
$readable = Snapshot::decryptSnapshot($snapshot);
```

##### `restorableAttributes(array $data): array`

Return the attributes of serialized snapshot data that can be written back to a model: encrypted fields are decrypted and masked fields are left out. Throws `Illuminate\Contracts\Encryption\DecryptException` when an encrypted field cannot be decrypted.

**Example:**
```php
$user->fill(Snapshot::restorableAttributes($snapshot->data));
```

##### `beforeSerialization(callable $callback): void`

Register a hook called with the value before it is serialized into a snapshot. The hook may return a replacement value (for example a prepared clone of the model); returning `null` keeps the current value. See [Global Serialization Hooks](Advanced-Usage#global-serialization-hooks).

##### `afterSerialization(callable $callback): void`

Register a hook called with the value and the serialized data array. The hook must return the data array to store; a non-array return value is ignored.

**Example:**
```php
Snapshot::afterSerialization(function ($model, array $data): array {
    $data['metadata']['environment'] = app()->environment();

    return $data;
});
```

##### `flushSerializationHooks(): void`

Remove every hook registered with `beforeSerialization()` and `afterSerialization()`.

## HasSnapshots Trait

Add this trait to Eloquent models to enable snapshot functionality.

#### Methods

##### `snapshot(string $label = null): array`

Create a snapshot of this model instance.

**Parameters:**
- `$label` - Optional custom label

**Returns:** Snapshot data array

**Example:**
```php
class User extends Model
{
    use HasSnapshots;
}

$user = User::find(1);
$snapshot = $user->snapshot('user-backup');
```

##### `snapshots(): HasMany`

Get all snapshots for this model.

**Returns:** Eloquent HasMany relationship

**Example:**
```php
$user = User::find(1);
$allSnapshots = $user->snapshots;
$recentSnapshots = $user->snapshots()->limit(10)->get();
```

##### `getSnapshotTimeline(int $limit = null): Collection`

Get chronological timeline of snapshots.

**Parameters:**
- `$limit` - Optional limit on number of entries

**Returns:** Collection of timeline entries

**Example:**
```php
$timeline = $user->getSnapshotTimeline(20);
foreach ($timeline as $entry) {
    echo "Change at {$entry['created_at']}: {$entry['event_type']}\n";
}
```

##### `getHistoryReport(string $format = 'html', array $options = []): string`

Generate history report in specified format.

**Parameters:**
- `$format` - Report format ('html', 'json', 'csv')
- `$options` - Additional options for report generation

**Returns:** Report content as string

**Example:**
```php
$htmlReport = $user->getHistoryReport('html');
$jsonReport = $user->getHistoryReport('json', ['limit' => 50]);
```

##### `compareWithSnapshot(int $snapshotId): array`

Compare current model state with a specific snapshot.

**Parameters:**
- `$snapshotId` - ID of snapshot to compare with

**Returns:** Diff array with changes

**Example:**
```php
$latestSnapshot = $user->snapshots()->first();
$diff = $user->compareWithSnapshot($latestSnapshot->id);
```

##### `restoreFromSnapshot(int|string $snapshotId, array $options = []): bool`

Restore model to the state from a specific snapshot. Encrypted fields are decrypted before being written back; masked fields are skipped and keep their current value. Only fillable attributes are written; the others are listed in the restore report.

**Parameters:**
- `$snapshotId` - ID or label of the snapshot to restore from
- `$options` - Optional restore options:
  - `only` (array) - Restore only these attributes
  - `except` (array) - Restore every attribute except these
  - `dry_run` (bool) - Build the restore report without changing or saving the model

**Returns:** True if restoration successful (with `dry_run`, true when the snapshot has attributes to restore)

**Throws:** `InvalidArgumentException` when the snapshot is not found or an option is unknown or invalid

**Example:**
```php
$success = $user->restoreFromSnapshot($snapshotId);

// Partial restore
$user->restoreFromSnapshot('before-change', ['only' => ['name', 'email']]);
$user->restoreFromSnapshot('before-change', ['except' => ['status']]);

// Dry run: nothing is changed, the report tells what would be restored
$user->restoreFromSnapshot('before-change', ['dry_run' => true]);
$report = $user->getLastSnapshotRestoreReport();
```

##### `restoreAsNew(int|string $snapshotId, array $options = []): static`

Create a new model from a snapshot of this model. The current model is not changed. The primary key and the `created_at` / `updated_at` columns of the snapshot are not copied, so the new model gets its own key and timestamps.

**Parameters:**
- `$snapshotId` - ID or label of the snapshot to copy
- `$options` - Same options as `restoreFromSnapshot()`; with `dry_run` the new model is returned without being saved

**Returns:** The new model instance

**Throws:** `InvalidArgumentException` when the snapshot is not found, has no attributes, or an option is unknown or invalid

**Example:**
```php
$copy = $order->restoreAsNew('before-discount');
$draft = $order->restoreAsNew('before-discount', ['except' => ['reference'], 'dry_run' => true]);
```

##### `getLastSnapshotRestoreReport(): ?array`

Get the report of the last `restoreFromSnapshot()` or `restoreAsNew()` call on this model (also available on the copy returned by `restoreAsNew()`). Returns `null` before any restore.

**Returns:**
```php
[
    'snapshot_id' => 12,
    'mode' => 'update',          // 'update' or 'copy'
    'dry_run' => false,
    'restored' => ['name', 'email'],
    'ignored' => [
        'status' => 'filtered',      // left out by only / except
        'national_id' => 'masked',   // masked field, value not stored
        'id' => 'not_fillable',      // not mass assignable on the model
    ],
]
```

Ignore reasons are `filtered`, `masked`, `primary_key` and `timestamp` (copies only) and `not_fillable`.

#### Configuration Methods

##### `shouldCreateSnapshot(string $event): bool`

Determine if a snapshot should be created for the given event.

**Parameters:**
- `$event` - Event type ('created', 'updated', 'deleted')

**Returns:** True if snapshot should be created

**Example:**
```php
public function shouldCreateSnapshot(string $event): bool
{
    // Only snapshot meaningful changes
    if ($event === 'updated') {
        return $this->isDirty(['name', 'email', 'status']);
    }
    return true;
}
```

##### `toSnapshotArray(): array`

Customize how the model is serialized for snapshots.

**Returns:** Array representation for snapshot

**Example:**
```php
public function toSnapshotArray(): array
{
    return [
        'id' => $this->id,
        'name' => $this->name,
        'email' => $this->email,
        // Custom computed fields
        'full_name' => $this->getFullNameAttribute(),
    ];
}
```

##### `getSnapshotExcludeFields(): array`

Get fields to exclude from snapshots.

**Returns:** Array of field names to exclude

**Example:**
```php
public function getSnapshotExcludeFields(): array
{
    return ['password', 'remember_token', 'internal_notes'];
}
```

##### `getSnapshotEncryptedFields(): array`

Fields stored encrypted in this model's snapshots. By default it returns the model's `$snapshotEncrypted` property (or an empty array). Override it for dynamic rules.

##### `getSnapshotMaskedFields(): array`

Fields replaced by the mask value in this model's snapshots. By default it returns the model's `$snapshotMasked` property (or an empty array). Override it for dynamic rules.

**Example:**
```php
class User extends Model
{
    use HasSnapshots;

    protected $snapshotEncrypted = ['phone', 'birth_date'];

    protected $snapshotMasked = ['national_id'];
}
```

## Storage Contracts

### SnapshotStorage Interface

All storage backends implement this interface.

#### Methods

##### `save(string $label, array $data): bool`

Save snapshot data with given label.

##### `load(string $label): ?array`

Load snapshot data by label.

##### `delete(string $label): bool`

Delete snapshot by label.

##### `list(): array`

List all snapshots.

##### `exists(string $label): bool`

Check if snapshot exists.

## Built-in Storage Classes

### DatabaseStorage

Default storage using database table.

```php
use Grazulex\LaravelSnapshot\Storage\DatabaseStorage;

$storage = new DatabaseStorage('custom_snapshots_table');
Snapshot::setStorage($storage);
```

### FileStorage

File-based storage using JSON files.

```php
use Grazulex\LaravelSnapshot\Storage\FileStorage;

$storage = new FileStorage('/path/to/snapshots');
Snapshot::setStorage($storage);
```

### ArrayStorage

In-memory storage for testing.

```php
use Grazulex\LaravelSnapshot\Storage\ArrayStorage;

$storage = new ArrayStorage();
Snapshot::setStorage($storage);
```

## Statistics Builder

### StatsBuilder

Build and execute statistics queries.

#### Methods

##### `counters(): self`

Include basic counters in statistics.

##### `changeFrequency(): self`

Include change frequency analysis.

##### `mostChangedFields(): self`

Include most changed fields analysis. Adds a `most_changed_fields` key that maps field names to the number of snapshots in which they changed. The top 10 fields are returned, highest count first.

Changes are taken from each snapshot's `metadata['changed_fields']`. This list is filled in automatically when a snapshot of an Eloquent model is created, by comparing its attributes with the previous snapshot of the same model instance. The first snapshot of a model has an empty list.

##### `global(): self`

Get global statistics across all models.

##### `performance(): self`

Include performance metrics.

##### `storage(): self`

Include storage usage metrics.

##### `get(): array`

Execute the statistics query and return results.

**Example:**
```php
$stats = Snapshot::stats($user)
    ->counters()
    ->changeFrequency()
    ->mostChangedFields()
    ->get();
```

## Events

Laravel Snapshot dispatches the following events, all in the `Grazulex\LaravelSnapshot\Events` namespace. Their properties are public and read-only.

### SnapshotCreated

Fired after a snapshot is saved by `Snapshot::save()`, `Snapshot::auto()` or `Snapshot::scheduled()` (this includes `$model->snapshot()`, automatic snapshots and `snapshot:schedule`).

**Properties:**
- `$label` - Snapshot label
- `$modelType` - Model class name (for a non-model value: its class, `array`, or its PHP type)
- `$modelId` - Model ID (`null` for non-model values)
- `$eventType` - Event type that triggered snapshot (`manual`, `scheduled`, `created`, `updated`, `deleted`, ...)
- `$data` - Serialized snapshot data, as stored

### SnapshotDeleted

Fired when `Snapshot::delete()` deleted a snapshot. Not fired when the label did not exist, nor for bulk deletions (`Snapshot::clear()`, `snapshot:clear`, `snapshot:prune`).

**Properties:**
- `$label` - Deleted snapshot label

### SnapshotRestored

Fired when a model is restored from snapshot and saved by `restoreFromSnapshot()` or `restoreAsNew()`. Not fired for dry runs.

**Properties:**
- `$model` - Restored model instance (the new copy for `restoreAsNew()`)
- `$snapshotId` - Source snapshot ID
- `$report` - Restore report, same shape as `getLastSnapshotRestoreReport()`

**Example:**
```php
use Grazulex\LaravelSnapshot\Events\SnapshotCreated;
use Illuminate\Support\Facades\Event;

Event::listen(SnapshotCreated::class, function (SnapshotCreated $event) {
    logger()->info('Snapshot created', ['label' => $event->label, 'model' => $event->modelType]);
});
```

## Exceptions

### SnapshotNotFoundException

Thrown when trying to load a non-existent snapshot.

### StorageException

Thrown when storage operations fail.

### SerializationException

Thrown when model serialization fails.

## Helper Functions

### snapshot()

Global helper function for creating snapshots.

```php
// Equivalent to Snapshot::save()
$snapshot = snapshot($user, 'backup');
```

### snapshot_diff()

Global helper for comparing snapshots.

```php
// Equivalent to Snapshot::diff()
$diff = snapshot_diff('before', 'after');
```

## Configuration Reference

### Complete Configuration

```php
return [
    'default' => 'database',
    
    'drivers' => [
        'database' => [
            'driver' => 'database',
            'table' => 'snapshots',
        ],
        'file' => [
            'driver' => 'file',
            'path' => storage_path('snapshots'),
        ],
        'array' => [
            'driver' => 'array',
        ],
    ],
    
    'serialization' => [
        'include_hidden' => false,
        'include_timestamps' => true,
        'include_relationships' => true,
        'max_relationship_depth' => 3,
    ],

    'sensitive' => [
        'mask' => '********',
        'models' => [],
    ],

    'metadata' => [
        'capture_ip_address' => true,
        'capture_user_agent' => true,
    ],
    
    'automatic' => [
        'enabled' => false,
        'events' => ['created', 'updated', 'deleted'],
        'exclude_fields' => ['updated_at', 'created_at'],
        'models' => [],
    ],
    
    'retention' => [
        'enabled' => false,
        'days' => 30,
        'auto_cleanup' => false,
    ],
    
    'reports' => [
        'enabled' => true,
        'formats' => ['html', 'json', 'csv'],
        'template' => 'default',
        'max_timeline_entries' => 100,
    ],
];
```

## Version Information

- **Package Version**: Check `composer.json` for current version
- **Laravel Compatibility**: ^12.19
- **PHP Compatibility**: ^8.3

## Next Steps

- [See practical examples](Examples)
- [Learn about troubleshooting](Troubleshooting)
- [Explore advanced usage](Advanced-Usage)
