# Troubleshooting

This guide helps you diagnose and resolve common issues with Laravel Snapshot.

## Installation Issues

### Composer Installation Fails

**Problem**: `composer require grazulex/laravel-snapshot` fails

**Solutions**:

1. **Update Composer**:
```bash
composer self-update
composer clear-cache
```

2. **Check PHP Version**:
```bash
php -v  # Must be ^8.3
```

3. **Check Laravel Version**:
```bash
composer show laravel/framework  # Must be ^12.19
```

4. **Memory Issues**:
```bash
php -d memory_limit=2G composer require grazulex/laravel-snapshot
```

### Migration Issues

**Problem**: `php artisan migrate` fails with snapshot migration

**Error Messages**:
- `SQLSTATE[42S01]: Base table or view already exists: 1050 Table 'snapshots' already exists`
- `SQLSTATE[42000]: Syntax error or access violation`

**Solutions**:

1. **Check Database Connection**:
```bash
php artisan tinker
>>> DB::connection()->getPdo()  # Should not throw error
```

2. **Drop Existing Table** (if needed):
```sql
DROP TABLE IF EXISTS snapshots;
```

3. **Run Migration Again**:
```bash
php artisan migrate:fresh
# Or just the snapshot migration
php artisan migrate --path=vendor/grazulex/laravel-snapshot/database/migrations
```

4. **Check Database Permissions**:
```sql
-- Your database user needs CREATE TABLE permissions
GRANT CREATE, ALTER, DROP ON database_name.* TO 'user'@'localhost';
FLUSH PRIVILEGES;
```

### Service Provider Issues

**Problem**: Package not auto-discovered

**Solution**: Manually register the service provider in `config/app.php`:
```php
'providers' => [
    // Other providers...
    Grazulex\LaravelSnapshot\LaravelSnapshotServiceProvider::class,
],
```

## Configuration Issues

### Config File Not Found

**Problem**: Configuration methods don't work, getting default values

**Solutions**:

1. **Publish Config**:
```bash
php artisan vendor:publish --tag=snapshot-config
```

2. **Clear Config Cache**:
```bash
php artisan config:clear
php artisan config:cache
```

3. **Verify Config File Exists**:
```bash
ls -la config/snapshot.php
```

### Invalid Storage Driver

**Problem**: `InvalidArgumentException: Driver [xyz] not supported`

**Solution**: Check valid drivers in config:
```php
// config/snapshot.php
'default' => 'database', // or 'file', 'array'

'drivers' => [
    'database' => [...],
    'file' => [...],
    'array' => [...],
],
```

## Snapshot Creation Issues

### Snapshots Not Being Created

**Problem**: Snapshots aren't created when expected

**Diagnostic Steps**:

1. **Check if Snapshots are Enabled**:
```php
dd(config('snapshot.automatic.enabled'));
```

2. **Verify Model Configuration**:
```php
// Check if model is in automatic config
dd(config('snapshot.automatic.models'));
```

3. **Confirm Trait is Added**:
```php
dd(in_array('Grazulex\LaravelSnapshot\Traits\HasSnapshots', class_uses(User::class)));
```

4. **Test Manual Snapshot Creation**:
```php
use Grazulex\LaravelSnapshot\Snapshot;

$user = User::find(1);
try {
    $snapshot = Snapshot::save($user, 'test-snapshot');
    dd('Success: ', $snapshot);
} catch (Exception $e) {
    dd('Error: ', $e->getMessage());
}
```

### Automatic Snapshots Not Working

**Problem**: Manual snapshots work, but automatic ones don't

**Solutions**:

1. **Check Event Configuration**:
```php
// config/snapshot.php
'automatic' => [
    'enabled' => true,  // Must be true
    'models' => [
        'App\Models\User' => ['created', 'updated'], // Events must be specified
    ],
],
```

2. **Verify Model Events**:
```php
// Add this to your model to debug
class User extends Model
{
    use HasSnapshots;
    
    protected static function boot()
    {
        parent::boot();
        
        static::updated(function ($model) {
            Log::info('User updated event fired', ['id' => $model->id]);
        });
    }
}
```

3. **Check shouldCreateSnapshot Method**:
```php
// If you override this method, ensure it returns true
public function shouldCreateSnapshot(string $event): bool
{
    Log::info("shouldCreateSnapshot called", ['event' => $event]);
    return true; // Return true to enable snapshots
}
```

### Large Model Serialization Issues

**Problem**: `ErrorException: Allowed memory size exhausted` or very slow snapshots

**Solutions**:

1. **Exclude Large Fields**:
```php
// config/snapshot.php
'automatic' => [
    'exclude_fields' => [
        'large_text_field',
        'binary_data',
        'computed_field',
    ],
],
```

2. **Disable Relationships**:
```php
// config/snapshot.php
'serialization' => [
    'include_relationships' => false,
    'max_relationship_depth' => 1,
],
```

3. **Custom Serialization**:
```php
class LargeModel extends Model
{
    use HasSnapshots;
    
    public function toSnapshotArray(): array
    {
        // Return only essential fields
        return [
            'id' => $this->id,
            'status' => $this->status,
            'updated_at' => $this->updated_at,
        ];
    }
}
```

## Storage Issues

### Database Storage Problems

**Problem**: Database errors when saving snapshots

**Error Messages**:
- `SQLSTATE[22001]: String data too long`
- `SQLSTATE[HY000]: General error: 1205 Lock wait timeout exceeded`

**Solutions**:

1. **Increase Column Size**:
```sql
-- For very large snapshots
ALTER TABLE snapshots MODIFY COLUMN data LONGTEXT;
```

2. **Check Database Locks**:
```sql
-- MySQL: Check for locks
SHOW PROCESSLIST;
SHOW ENGINE INNODB STATUS;
```

3. **Use File Storage Instead**:
```php
// config/snapshot.php
'default' => 'file',
```

### File Storage Problems

**Problem**: File permission errors or files not being created

**Error Messages**:
- `failed to open stream: Permission denied`
- `mkdir(): Permission denied`

**Solutions**:

1. **Check Directory Permissions**:
```bash
# Create directory with proper permissions
mkdir -p storage/snapshots
chmod 755 storage/snapshots
chown www-data:www-data storage/snapshots  # On production
```

2. **Check Disk Space**:
```bash
df -h  # Check available disk space
```

3. **Verify Path Configuration**:
```php
// config/snapshot.php
'drivers' => [
    'file' => [
        'path' => storage_path('snapshots'), // Must be writable
    ],
],
```

## Performance Issues

### Slow Snapshot Creation

**Problem**: Snapshots take too long to create

**Diagnostic Tools**:

1. **Profile Snapshot Creation**:
```php
$start = microtime(true);
$snapshot = Snapshot::save($user, 'performance-test');
$time = microtime(true) - $start;
Log::info("Snapshot creation took: {$time} seconds");
```

2. **Database Query Logging**:
```php
// In AppServiceProvider boot method
if (app()->environment('local')) {
    DB::listen(function ($query) {
        Log::info('Query: ' . $query->sql . ' [' . $query->time . 'ms]');
    });
}
```

**Solutions**:

1. **Use Queue Processing**:
```php
// Create snapshots in background
dispatch(new CreateSnapshotJob($user, 'background-snapshot'));
```

2. **Optimize Serialization**:
```php
// Exclude unnecessary data
'serialization' => [
    'include_relationships' => false,
    'include_hidden' => false,
],
```

3. **Use File Storage for Large Models**:
```php
'default' => 'file', // Faster for large models
```

### Memory Issues

**Problem**: Memory exhausted during snapshot operations

**Solutions**:

1. **Process in Chunks**:
```php
// Instead of loading all relationships
$user->load('posts'); // This might use too much memory

// Load only what you need
$user->posts_count = $user->posts()->count();
```

2. **Increase Memory Limit**:
```php
// In php.ini or .env
ini_set('memory_limit', '512M');
```

3. **Use Streaming for Large Datasets**:
```php
User::chunk(100, function ($users) {
    foreach ($users as $user) {
        Snapshot::save($user, "batch-{$user->id}");
    }
});
```

## Console Command Issues

### Commands Not Found

**Problem**: `Command "snapshot:save" is not defined`

**Solutions**:

1. **Clear Artisan Cache**:
```bash
php artisan clear-compiled
php artisan config:clear
```

2. **Check Service Provider Registration**:
```php
// Verify in config/app.php or auto-discovery
dd(app()->getLoadedProviders());
```

### Command Errors

**Problem**: Commands run but produce errors

**Common Fixes**:

1. **Invalid Model Class**:
```bash
# Wrong
php artisan snapshot:save "User" --id=1

# Correct  
php artisan snapshot:save "App\Models\User" --id=1
```

2. **Model Not Found**:
```bash
# Check if model exists
php artisan tinker
>>> App\Models\User::find(1)
```

3. **Permission Issues**:
```bash
# Run with proper user
sudo -u www-data php artisan snapshot:save "App\Models\User" --id=1
```

## Testing Issues

### Tests Failing

**Problem**: Snapshot-related tests fail unexpectedly

**Solutions**:

1. **Use Array Storage in Tests**:
```php
use Grazulex\LaravelSnapshot\Storage\ArrayStorage;
use Grazulex\LaravelSnapshot\Snapshot;

class SnapshotTest extends TestCase
{
    protected function setUp(): void
    {
        parent::setUp();
        Snapshot::setStorage(new ArrayStorage());
    }
}
```

2. **Disable Automatic Snapshots in Tests**:
```php
// In TestCase or specific test
protected function setUp(): void
{
    parent::setUp();
    config(['snapshot.automatic.enabled' => false]);
}
```

3. **Clean Up Between Tests**:
```php
protected function tearDown(): void
{
    Snapshot::clear(); // Clear all snapshots
    parent::tearDown();
}
```

## Debug Tools

### Enable Debug Mode

Add debugging to your configuration:

```php
// config/snapshot.php
'debug' => env('SNAPSHOT_DEBUG', false),
```

```bash
# In .env
SNAPSHOT_DEBUG=true
```

### Log Snapshot Operations

```php
// Add to AppServiceProvider
use Grazulex\LaravelSnapshot\Events\SnapshotCreated;
use Grazulex\LaravelSnapshot\Events\SnapshotDeleted;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Log;

public function boot()
{
    Event::listen(SnapshotCreated::class, function (SnapshotCreated $event) {
        Log::info('Snapshot created', [
            'label' => $event->label,
            'model' => $event->modelType,
            'id' => $event->modelId,
            'event' => $event->eventType,
        ]);
    });

    Event::listen(SnapshotDeleted::class, function (SnapshotDeleted $event) {
        Log::info('Snapshot deleted', ['label' => $event->label]);
    });
}
```

`SnapshotDeleted` is only dispatched by `Snapshot::delete()`. Bulk deletions (`Snapshot::clear()`, `snapshot:clear`, `snapshot:prune`) do not dispatch it. If a listener is never called, check that the snapshot was created through `Snapshot::save()`, `Snapshot::auto()`, `Snapshot::scheduled()` or `$model->snapshot()`: writing `ModelSnapshot` records directly bypasses the events.

### Check Package Version

```bash
composer show grazulex/laravel-snapshot
```

### Diagnostic Command

Create a custom diagnostic command:

```php
php artisan make:command SnapshotDiagnostic

class SnapshotDiagnostic extends Command
{
    protected $signature = 'snapshot:diagnose';
    protected $description = 'Diagnose snapshot configuration';
    
    public function handle()
    {
        $this->info('Laravel Snapshot Diagnostic');
        $this->line('');
        
        // Check configuration
        $this->info('Configuration:');
        $this->line('Default driver: ' . config('snapshot.default'));
        $this->line('Automatic enabled: ' . (config('snapshot.automatic.enabled') ? 'Yes' : 'No'));
        $this->line('Models configured: ' . count(config('snapshot.automatic.models', [])));
        
        // Test storage
        $this->info('Testing storage...');
        try {
            Snapshot::save(['test' => 'data'], 'diagnostic-test');
            $loaded = Snapshot::load('diagnostic-test');
            Snapshot::delete('diagnostic-test');
            
            if ($loaded && $loaded['test'] === 'data') {
                $this->info('✓ Storage working correctly');
            } else {
                $this->error('✗ Storage test failed');
            }
        } catch (Exception $e) {
            $this->error('✗ Storage error: ' . $e->getMessage());
        }
    }
}
```

## Getting Help

### Check Documentation

1. [Basic Usage Guide](Basic-Usage)
2. [Configuration Reference](Configuration)
3. [API Reference](API-Reference)

### Community Support

- Check GitHub issues for similar problems
- Create detailed issue reports with:
  - Laravel version
  - PHP version
  - Package version
  - Error messages
  - Minimal reproducible example

### Debug Information to Collect

When reporting issues, include:

```bash
# Environment info
php --version
composer show laravel/framework
composer show grazulex/laravel-snapshot

# Laravel info
php artisan --version
php artisan env

# Configuration
php artisan tinker
>>> config('snapshot')
```

## Next Steps

If you've resolved your issue:

- [Explore examples](Examples)
- [Learn advanced usage](Advanced-Usage)
- [Set up automatic snapshots](Automatic-Snapshots)
