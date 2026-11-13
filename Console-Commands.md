# Console Commands

Laravel Snapshot provides several Artisan commands for managing snapshots from the command line.

## Overview

All commands are prefixed with `snapshot:` and provide comprehensive help via `--help`.

```bash
# List all available snapshot commands
php artisan list snapshot
```

## Commands

### `snapshot:save`

Create a manual snapshot of a model instance.

#### Signature
```bash
php artisan snapshot:save {model} {--label=} {--id=}
```

#### Parameters
- `model` - The fully qualified model class name (e.g., `"App\Models\User"`)

#### Options
- `--label` - Custom label for the snapshot (optional, auto-generated if not provided)
- `--id` - Model ID to snapshot (required)

#### Examples

```bash
# Create a snapshot of User with ID 1
php artisan snapshot:save "App\Models\User" --id=1 --label=user-before-update

# Create a snapshot with auto-generated label
php artisan snapshot:save "App\Models\User" --id=1

# Create a snapshot of an order
php artisan snapshot:save "App\Models\Order" --id=123 --label=order-before-shipping
```

#### Output
```
Snapshot 'user-before-update' created successfully for App\Models\User#1
```

### `snapshot:diff`

Compare two snapshots and display their differences.

#### Signature
```bash
php artisan snapshot:diff {labelA} {labelB}
```

#### Parameters
- `labelA` - First snapshot label
- `labelB` - Second snapshot label

#### Examples

```bash
# Compare two user snapshots
php artisan snapshot:diff user-before-update user-after-update

# Compare order processing snapshots  
php artisan snapshot:diff order-received order-completed
```

#### Output
```
Comparing snapshots: user-before-update vs user-after-update

Modified fields:
  name: "John Doe" → "John Smith"
  email: "john@example.com" → "john.smith@example.com"
  updated_at: "2024-07-19 10:00:00" → "2024-07-19 10:05:00"

Added fields: (none)
Removed fields: (none)
```

### `snapshot:list`

List all available snapshots with filtering options.

#### Signature
```bash
php artisan snapshot:list {--model=} {--event=} {--limit=50} {--format=table}
```

#### Options
- `--model` - Filter by model class (optional)
- `--event` - Filter by event type (manual, created, updated, deleted, scheduled)
- `--limit` - Maximum number of snapshots to show (default: 50)
- `--format` - Output format: table, json, csv (default: table)

#### Examples

```bash
# List all snapshots
php artisan snapshot:list

# List only User model snapshots
php artisan snapshot:list --model="App\Models\User"

# List only manual snapshots
php artisan snapshot:list --event=manual

# List recent 10 snapshots as JSON
php artisan snapshot:list --limit=10 --format=json

# Combine filters
php artisan snapshot:list --model="App\Models\Order" --event=updated --limit=20
```

#### Output (Table Format)
```
+---------------------------+------------------+------------+-------------+---------------------+
| Label                     | Model           | Model ID   | Event Type  | Created At          |
+---------------------------+------------------+------------+-------------+---------------------+
| user-before-update        | App\Models\User | 1          | manual      | 2024-07-19 10:00:00 |
| user-after-update         | App\Models\User | 1          | manual      | 2024-07-19 10:05:00 |
| order-123-received        | App\Models\Order| 123        | manual      | 2024-07-19 09:30:00 |
| auto-User-1-updated-...   | App\Models\User | 1          | updated     | 2024-07-19 10:05:00 |
+---------------------------+------------------+------------+-------------+---------------------+

Total: 4 snapshots
```

### `snapshot:report`

Generate comprehensive reports for model snapshots.

#### Signature  
```bash
php artisan snapshot:report {--model=} {--id=} {--format=html} {--output=}
```

#### Options
- `--model` - Model class name (required)
- `--id` - Model ID (required)  
- `--format` - Report format: html, json, csv (default: html)
- `--output` - Output file path (optional, prints to console if not specified)

#### Examples

```bash
# Generate HTML report for a user
php artisan snapshot:report --model="App\Models\User" --id=1

# Generate JSON report and save to file
php artisan snapshot:report --model="App\Models\User" --id=1 --format=json --output=user_report.json

# Generate CSV report for an order
php artisan snapshot:report --model="App\Models\Order" --id=123 --format=csv --output=order_history.csv
```

### `snapshot:clear`

Delete snapshots with various filtering options.

#### Signature
```bash
php artisan snapshot:clear {--model=} {--event=} {--older-than=} {--confirm} {--dry-run}
```

#### Options
- `--model` - Delete snapshots for specific model class only
- `--event` - Delete snapshots of specific event type only
- `--older-than` - Delete snapshots older than specified days (e.g., 30)
- `--confirm` - Skip confirmation prompt
- `--dry-run` - Show what would be deleted without actually deleting

#### Examples

```bash
# Clear all snapshots (with confirmation)
php artisan snapshot:clear

# Clear all User snapshots
php artisan snapshot:clear --model="App\Models\User"

# Clear manual snapshots only
php artisan snapshot:clear --event=manual

# Clear snapshots older than 30 days
php artisan snapshot:clear --older-than=30

# Clear with no confirmation prompt
php artisan snapshot:clear --model="App\Models\User" --confirm

# Dry run to see what would be deleted
php artisan snapshot:clear --older-than=7 --dry-run
```

### `snapshot:prune`

Apply the configured retention policy: delete database snapshots older than `snapshot.retention.days`. It never asks for confirmation, so you can schedule it.

#### Signature
```bash
php artisan snapshot:prune {--days=} {--model=} {--dry-run}
```

#### Options
- `--days` - Override the configured retention period (positive number of days)
- `--model` - Only prune snapshots of this model class
- `--dry-run` - Show how many snapshots would be deleted without deleting them

#### Behavior
- If `snapshot.retention.enabled` is `false` and `--days` is not given, nothing is deleted.
- An invalid retention period (zero, negative or non-numeric) makes the command fail with exit code `1`.

#### Examples

```bash
# Apply the configured retention
php artisan snapshot:prune

# Preview what would be deleted
php artisan snapshot:prune --dry-run

# Keep only the last 7 days of User snapshots
php artisan snapshot:prune --days=7 --model="App\Models\User"
```

#### Scheduling

```php
// routes/console.php
use Illuminate\Support\Facades\Schedule;

Schedule::command('snapshot:prune')->daily();
```

## Advanced Usage

### Chaining Commands

You can chain multiple snapshot commands for complex workflows:

```bash
# Create snapshot, make changes, create another snapshot, then compare
php artisan snapshot:save "App\Models\User" --id=1 --label=before
# ... make changes to user via tinker or another process ...  
php artisan snapshot:save "App\Models\User" --id=1 --label=after
php artisan snapshot:diff before after
```

### Scripting

Commands return appropriate exit codes for use in scripts:

```bash
#!/bin/bash

# Create snapshot before deployment
if php artisan snapshot:save "App\Models\Config" --id=1 --label=before-deploy; then
    echo "Snapshot created successfully"
    
    # Deploy changes...
    
    # Create post-deployment snapshot
    php artisan snapshot:save "App\Models\Config" --id=1 --label=after-deploy
    
    # Compare changes
    php artisan snapshot:diff before-deploy after-deploy
else
    echo "Failed to create snapshot, aborting deployment"
    exit 1
fi
```

### Automated Reports

Generate regular reports via cron:

```bash
# Add to crontab for daily user activity reports
0 2 * * * cd /path/to/app && php artisan snapshot:report --model="App\Models\User" --id=1 --format=html --output=storage/reports/user-$(date +\%Y\%m\%d).html
```

## Configuration

Some command behavior can be configured in `config/snapshot.php`:

```php
'commands' => [
    'default_limit' => 50,           // Default limit for list command
    'max_diff_size' => 10000,        // Max characters to show in diff
    'report_template' => 'default',  // Default report template
    'confirm_destructive' => true,   // Always confirm destructive operations
],
```

## Error Handling

All commands handle errors gracefully:

- **Model not found**: Clear error message with suggestions
- **Snapshot not found**: Lists available snapshots for reference  
- **Permission errors**: File/database permission guidance
- **Storage errors**: Helpful troubleshooting information

## Command Help

Get detailed help for any command:

```bash
php artisan snapshot:save --help
php artisan snapshot:diff --help
php artisan snapshot:list --help
php artisan snapshot:report --help
php artisan snapshot:clear --help
```

## Next Steps

- [Storage Backends Guide](Storage-Backends) 
- [Automatic Snapshots Configuration](Automatic-Snapshots)
- [API Reference](API-Reference)
