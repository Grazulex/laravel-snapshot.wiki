# Storage Backends

Laravel Snapshot supports multiple storage backends to fit different use cases and performance requirements.

## Overview

Storage backends determine where and how snapshot data is persisted. The package includes three built-in drivers:

- **Database Storage** (default) - Stores snapshots in database table
- **File Storage** - Stores snapshots as JSON files on disk
- **Array Storage** - Stores snapshots in memory (testing only)

## Database Storage

### Overview

The database storage driver saves snapshots in a dedicated `snapshots` table. This is the default and recommended option for most applications.

### Configuration

```php
// config/snapshot.php
'default' => 'database',

'drivers' => [
    'database' => [
        'driver' => 'database',
        'table' => 'snapshots',
    ],
],
```

### Database Schema

The snapshots table has the following structure:

```sql
CREATE TABLE snapshots (
    id BIGINT UNSIGNED PRIMARY KEY,
    model_type VARCHAR(255) NOT NULL,
    model_id VARCHAR(255) NOT NULL,
    label VARCHAR(255) NOT NULL UNIQUE,
    event_type VARCHAR(255) NOT NULL,
    data JSON NOT NULL,
    metadata JSON NULL,
    created_at TIMESTAMP NULL,
    updated_at TIMESTAMP NULL,
    
    INDEX idx_model (model_type, model_id),
    INDEX idx_event_type (event_type),
    INDEX idx_label (label),
    INDEX idx_created_at (created_at)
);
```

### Advantages

- **Fast Queries**: Indexed columns enable efficient searching and filtering
- **Relationships**: Can join with other tables and use Eloquent relationships  
- **Atomic Operations**: Database transactions ensure consistency
- **Built-in Backup**: Included in regular database backups
- **Scalable**: Works well with large datasets and high-volume applications
- **Analytics**: Easy to run analytics queries directly on snapshot data

### Disadvantages

- **Database Size**: Increases database size, may impact backup/restore times
- **Database Load**: Additional load on database server
- **Storage Cost**: May increase database hosting costs

### Best For

- Production applications
- Applications requiring frequent snapshot queries
- Applications needing complex filtering and analytics
- Multi-tenant applications

## File Storage

### Overview

File storage saves each snapshot as a separate JSON file on the filesystem. Each file is named using the snapshot label.

### Configuration

```php
// config/snapshot.php
'default' => 'file',

'drivers' => [
    'file' => [
        'driver' => 'file',
        'path' => storage_path('snapshots'),
        'subdirectories' => true,  // Organize files in subdirectories
        'compression' => false,    // Enable gzip compression
    ],
],
```

### File Structure

With subdirectories enabled:

```
storage/snapshots/
├── App_Models_User/
│   ├── user-1-2024-07-19.json
│   ├── user-1-2024-07-20.json
│   └── user-2-2024-07-19.json
├── App_Models_Order/
│   ├── order-123-created.json
│   └── order-123-completed.json
└── manual/
    ├── backup-before-migration.json
    └── pre-deployment-state.json
```

### File Format

Each snapshot file contains:

```json
{
  "label": "user-before-update",
  "model_type": "App\\Models\\User",
  "model_id": "1",
  "event_type": "manual",
  "data": {
    "attributes": {
      "id": 1,
      "name": "John Doe",
      "email": "john@example.com"
    },
    "relationships": {}
  },
  "metadata": {
    "created_by": "system",
    "application_version": "1.0.0"
  },
  "created_at": "2024-07-19T10:00:00Z"
}
```

### Advantages

- **No Database Impact**: Doesn't affect database size or performance
- **Human Readable**: Files can be easily inspected and edited
- **Easy Backup**: Standard file backup solutions work
- **Portable**: Files can be easily moved between environments
- **Version Control**: Can be committed to git for tracking
- **Debugging**: Easy to inspect snapshot contents during development

### Disadvantages

- **Slower Queries**: No indexing, must scan files for filtering
- **File System Limits**: May hit filesystem limits with many snapshots
- **Concurrency**: Potential race conditions with concurrent writes
- **No Relations**: Can't easily join with other data

### Best For

- Development environments
- Small to medium applications
- Archival storage
- Applications with infrequent snapshot queries
- Situations where database space is limited

## Array Storage

### Overview

Array storage keeps snapshots in memory only. Data is lost when the application restarts.

### Configuration

```php
// config/snapshot.php
'default' => 'array',

'drivers' => [
    'array' => [
        'driver' => 'array',
    ],
],
```

### Programmatic Setup

```php
use Grazulex\LaravelSnapshot\Storage\ArrayStorage;
use Grazulex\LaravelSnapshot\Snapshot;

// Set up array storage
Snapshot::setStorage(new ArrayStorage());
```

### Advantages

- **Very Fast**: No I/O operations, everything in memory
- **No Persistence**: Perfect for testing where you don't want side effects
- **No Setup**: No database tables or file permissions needed
- **Clean State**: Each test starts with empty storage

### Disadvantages

- **Temporary**: Data lost on application restart
- **Memory Usage**: Large snapshots consume significant memory
- **No Persistence**: Cannot survive application restarts

### Best For

- Unit and feature testing
- Development where persistence isn't needed
- Temporary analysis or debugging

## Custom Storage Backends

You can create custom storage backends by implementing the `SnapshotStorage` interface:

### Interface

```php
use Grazulex\LaravelSnapshot\Contracts\SnapshotStorage;

interface SnapshotStorage
{
    public function save(string $label, array $data): bool;
    public function load(string $label): ?array;
    public function delete(string $label): bool;
    public function list(): array;
    public function exists(string $label): bool;
}
```

### Example: Redis Storage

```php
use Grazulex\LaravelSnapshot\Contracts\SnapshotStorage;
use Illuminate\Support\Facades\Redis;

class RedisSnapshotStorage implements SnapshotStorage
{
    protected $prefix;
    
    public function __construct(string $prefix = 'snapshots:')
    {
        $this->prefix = $prefix;
    }
    
    public function save(string $label, array $data): bool
    {
        return Redis::set($this->prefix . $label, json_encode($data));
    }
    
    public function load(string $label): ?array
    {
        $data = Redis::get($this->prefix . $label);
        return $data ? json_decode($data, true) : null;
    }
    
    public function delete(string $label): bool
    {
        return Redis::del($this->prefix . $label) > 0;
    }
    
    public function list(): array
    {
        $keys = Redis::keys($this->prefix . '*');
        $snapshots = [];
        
        foreach ($keys as $key) {
            $label = str_replace($this->prefix, '', $key);
            $data = $this->load($label);
            if ($data) {
                $snapshots[$label] = $data;
            }
        }
        
        return $snapshots;
    }
    
    public function exists(string $label): bool
    {
        return Redis::exists($this->prefix . $label) > 0;
    }
}
```

### Registration

Register your custom storage in a service provider:

```php
use App\Storage\RedisSnapshotStorage;
use Grazulex\LaravelSnapshot\Snapshot;

public function register()
{
    $this->app->singleton(RedisSnapshotStorage::class);
}

public function boot()
{
    Snapshot::setStorage(app(RedisSnapshotStorage::class));
}
```

## Storage Performance Comparison

| Feature | Database | File | Array | Custom Redis |
|---------|----------|------|-------|--------------|
| Read Speed | Fast | Medium | Very Fast | Fast |
| Write Speed | Fast | Medium | Very Fast | Fast |
| Query/Filter | Excellent | Poor | Good | Good |
| Persistence | Yes | Yes | No | Yes |
| Backup | Built-in | File System | No | Redis Backup |
| Scalability | Excellent | Good | Poor | Excellent |
| Memory Usage | Low | Low | High | Medium |

## Environment Recommendations

### Development

```php
'default' => 'array',  // Fast, no cleanup needed
```

### Testing

```php
// In TestCase
protected function setUp(): void
{
    parent::setUp();
    Snapshot::setStorage(new ArrayStorage());
}
```

### Staging

```php
'default' => 'database',  // Production-like
'retention' => ['days' => 7],  // Shorter retention
```

### Production

```php
'default' => 'database',
'retention' => [
    'enabled' => true,
    'days' => 90,
    'auto_cleanup' => true,
],
```

The retention settings are applied by the `snapshot:prune` command, which you need to schedule (for example `Schedule::command('snapshot:prune')->daily();`). It only prunes the database backend's `snapshots` table. Snapshots stored with the `file` or `array` drivers are not affected. See [Configuration](Configuration#retention-configuration).

## Migration Between Storage Backends

### Export from Database

```bash
php artisan snapshot:export --format=file --output=snapshots/
```

### Import to File Storage

```bash
php artisan snapshot:import --source=snapshots/ --driver=file
```

### Programmatic Migration

```php
use Grazulex\LaravelSnapshot\Snapshot;
use Grazulex\LaravelSnapshot\Storage\FileStorage;
use Grazulex\LaravelSnapshot\Storage\DatabaseStorage;

// Current storage (database)
$oldStorage = new DatabaseStorage();

// New storage (file)
$newStorage = new FileStorage(storage_path('snapshots'));

// Migrate all snapshots
$snapshots = $oldStorage->list();
foreach ($snapshots as $label => $data) {
    $newStorage->save($label, $data);
}

// Switch to new storage
Snapshot::setStorage($newStorage);
```

## Next Steps

- [Learn about automatic snapshots](Automatic-Snapshots)
- [Explore console commands](Console-Commands)
- [Configure retention policies](Configuration)
