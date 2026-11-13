# Reports & Analytics  

Laravel Snapshot provides comprehensive reporting and analytics features to help you understand how your data changes over time.

## Overview

The reporting system offers:
- **Timeline Reports** - Chronological view of model changes
- **Statistics & Analytics** - Change patterns and frequency analysis  
- **History Reports** - Comprehensive model history in multiple formats
- **Diff Analysis** - Detailed comparisons between any snapshots
- **Change Metrics** - Quantitative analysis of model modifications

## Report Generation

### HTML Reports

Generate rich HTML reports with timeline, statistics, and visual diffs:

```php
$user = User::find(1);

// Generate HTML report
$htmlReport = $user->getHistoryReport('html');

// Save to file
file_put_contents('user_history.html', $htmlReport);

// Or return in controller
return response($htmlReport)
    ->header('Content-Type', 'text/html');
```

**HTML Report Features:**
- Interactive timeline with collapsible entries
- Color-coded diff highlighting  
- Statistics dashboard
- Export links for other formats
- Responsive design for mobile viewing

### JSON Reports

Generate structured JSON reports for API consumption:

```php
$jsonReport = $user->getHistoryReport('json');
$reportData = json_decode($jsonReport, true);

/*
{
    "model": {
        "type": "App\\Models\\User",
        "id": 1,
        "current_state": {...}
    },
    "statistics": {
        "total_snapshots": 15,
        "snapshots_by_event": {...},
        "most_changed_fields": [...],
        "change_frequency": {...}
    },
    "timeline": [
        {
            "id": 123,
            "label": "user-updated-profile",
            "event_type": "updated", 
            "created_at": "2024-07-19T10:30:00Z",
            "changes": {
                "modified": {
                    "name": {"from": "John", "to": "John Doe"}
                }
            }
        }
    ],
    "generated_at": "2024-07-19T15:00:00Z"
}
*/
```

### CSV Reports

Generate CSV reports for spreadsheet analysis:

```php
$csvReport = $user->getHistoryReport('csv');

// Save to file
file_put_contents('user_history.csv', $csvReport);

// Or download in controller
return response($csvReport)
    ->header('Content-Type', 'text/csv')
    ->header('Content-Disposition', 'attachment; filename=user_history.csv');
```

**CSV Format:**
```csv
timestamp,event_type,field_name,old_value,new_value,snapshot_label
2024-07-19 10:30:00,updated,name,"John","John Doe",user-updated-profile
2024-07-19 10:30:00,updated,email,"john@old.com","john@new.com",user-updated-profile
```

## Timeline Analysis

### Basic Timeline

Get chronological timeline of all changes:

```php
$user = User::find(1);

// Get full timeline
$timeline = $user->getSnapshotTimeline();

// Timeline with limit
$recentTimeline = $user->getSnapshotTimeline(20);

// Each timeline entry contains:
foreach ($timeline as $entry) {
    echo "Time: {$entry['created_at']}\n";
    echo "Event: {$entry['event_type']}\n";
    echo "Label: {$entry['label']}\n";
    echo "Changes: " . json_encode($entry['changes']) . "\n\n";
}
```

### Filtered Timeline

Filter timeline by specific criteria:

```php
// Get only manual snapshots
$manualSnapshots = $user->snapshots()
    ->where('event_type', 'manual')
    ->orderBy('created_at', 'desc')
    ->get();

// Get snapshots from last month
$recentChanges = $user->snapshots()
    ->where('created_at', '>=', now()->subMonth())
    ->orderBy('created_at', 'desc')
    ->get();

// Get snapshots between specific dates
$periodSnapshots = $user->snapshots()
    ->whereBetween('created_at', [$startDate, $endDate])
    ->orderBy('created_at', 'desc')
    ->get();
```

### Timeline with Diff Analysis

Get timeline with automatic diff calculation:

```php
$user = User::find(1);
$timelineWithDiffs = $user->getSnapshotTimelineWithDiffs();

foreach ($timelineWithDiffs as $entry) {
    if (isset($entry['diff'])) {
        echo "Changes made:\n";
        foreach ($entry['diff']['modified'] as $field => $change) {
            echo "  {$field}: '{$change['from']}' → '{$change['to']}'\n";
        }
    }
}
```

## Statistics & Analytics

### Basic Statistics

Get comprehensive statistics for a model:

```php
use Grazulex\LaravelSnapshot\Snapshot;

$user = User::find(1);

// Get statistics for this user
$stats = Snapshot::stats($user)->get();

/*
[
    'total_snapshots' => 25,
    'snapshots_by_event' => [
        'created' => 1,
        'updated' => 23,
        'manual' => 1
    ],
    'snapshots_by_day' => [
        '2024-07-19' => 5,
        '2024-07-18' => 3,
        '2024-07-17' => 2
    ],
    'first_snapshot' => '2024-07-01T10:00:00Z',
    'last_snapshot' => '2024-07-19T15:30:00Z',
    'most_active_day' => '2024-07-19'
]
*/
```

### Most Changed Fields

Find which fields change most often:

```php
$stats = Snapshot::stats($user)
    ->mostChangedFields()
    ->get();

/*
[
    'most_changed_fields' => [
        'status' => 8,    // Status changed in 8 snapshots
        'name' => 5,      // Name changed in 5 snapshots
        'email' => 3,     // Email changed in 3 snapshots
        'role' => 1       // Role changed in 1 snapshot
    ]
]
*/
```

The result maps field names to change counts. It is sorted by count, highest first, and limited to the top 10 fields.

#### How changes are tracked

Each time an Eloquent model snapshot is created (manual, automatic or scheduled), the package compares the new attributes with the previous snapshot of the same model instance. The names of fields that were added, modified or removed are stored in the snapshot's `metadata['changed_fields']`:

```php
$snapshot = $user->snapshots()->first();

$snapshot->metadata;
/*
[
    'created_by' => 1,
    'ip_address' => '127.0.0.1',
    'user_agent' => 'Mozilla/5.0 ...',
    'changed_fields' => ['name', 'email'],
]
*/
```

Notes:

- The first snapshot of a model has no earlier snapshot to compare with, so its `changed_fields` is an empty list.
- Fields listed in `snapshot.automatic.exclude_fields` (by default `created_at`, `updated_at`, `password` and `remember_token`) are not stored in snapshots, so they never appear in `changed_fields`.
- Encrypted fields are compared on their decrypted values, so they are only listed when they really changed. Masked fields always hold the same mask and are never listed.
- `ip_address` and `user_agent` are `null` when `snapshot.metadata.capture_ip_address` or `snapshot.metadata.capture_user_agent` is `false`.
- Snapshots created before this feature existed have no `changed_fields` entry and are ignored by `mostChangedFields()`.

### Change Frequency Analysis

Analyze how often snapshots are taken over time:

```php
$stats = Snapshot::stats($user)
    ->changeFrequency()
    ->get();

/*
[
    'changes_by_day' => ['2024-07-19' => 4, ...],
    'changes_by_week' => ['2024-29' => 12, ...],
    'changes_by_month' => ['2024-07' => 30, ...],
    'average_changes_per_day' => 2.3
]
*/
```

### Global Statistics

Get statistics across all models:

```php
// Global statistics
$globalStats = Snapshot::stats()->global()->get();

/*
[
    'total_snapshots' => 1500,
    'snapshots_by_model' => [
        'App\\Models\\User' => 800,
        'App\\Models\\Order' => 500,
        'App\\Models\\Product' => 200
    ],
    'snapshots_by_event' => [
        'created' => 300,
        'updated' => 1000,
        'deleted' => 100,
        'manual' => 100
    ],
    'snapshots_by_day' => [...],
    'most_active_models' => [
        'App\\Models\\User',
        'App\\Models\\Order'
    ]
]
*/
```

### Performance Metrics

Analyze snapshot performance and storage usage:

```php
$performanceStats = Snapshot::stats()
    ->performance()
    ->storage()
    ->get();

/*
[
    'storage_usage' => [
        'total_size' => '125.5MB',
        'average_snapshot_size' => '2.3KB',
        'largest_snapshot' => '45KB',
        'smallest_snapshot' => '0.8KB'
    ],
    'performance_metrics' => [
        'average_creation_time' => '23ms',
        'average_load_time' => '12ms',
        'total_snapshots_today' => 45
    ]
]
*/
```

## Custom Analytics

### Change Pattern Analysis

Analyze specific change patterns:

```php
class UserAnalytics
{
    public function analyzeProfileCompleteness()
    {
        $users = User::all();
        $analysis = [];
        
        foreach ($users as $user) {
            $snapshots = $user->snapshots()->orderBy('created_at')->get();
            $completeness = [];
            
            foreach ($snapshots as $snapshot) {
                $data = json_decode($snapshot->data, true);
                $attributes = $data['attributes'];
                
                $score = 0;
                $score += isset($attributes['name']) ? 25 : 0;
                $score += isset($attributes['email']) ? 25 : 0;
                $score += isset($attributes['phone']) ? 25 : 0;
                $score += isset($attributes['address']) ? 25 : 0;
                
                $completeness[] = [
                    'date' => $snapshot->created_at,
                    'completeness_score' => $score
                ];
            }
            
            $analysis[$user->id] = $completeness;
        }
        
        return $analysis;
    }
}
```

### Business Metrics

Calculate business-specific metrics from snapshots:

```php
class OrderAnalytics
{
    public function analyzeOrderValueProgression(Order $order)
    {
        $snapshots = $order->snapshots()->orderBy('created_at')->get();
        $progression = [];
        
        foreach ($snapshots as $snapshot) {
            $data = json_decode($snapshot->data, true);
            $total = $data['attributes']['total'] ?? 0;
            
            $progression[] = [
                'timestamp' => $snapshot->created_at,
                'total' => $total,
                'event' => $snapshot->event_type
            ];
        }
        
        return [
            'initial_value' => $progression[0]['total'] ?? 0,
            'final_value' => end($progression)['total'] ?? 0,
            'value_changes' => count($progression) - 1,
            'progression' => $progression
        ];
    }
    
    public function calculateDiscountImpact(Order $order)
    {
        $snapshots = $order->snapshots()
            ->where('event_type', 'updated')
            ->orderBy('created_at')
            ->get();
            
        $discounts = [];
        $previousTotal = null;
        
        foreach ($snapshots as $snapshot) {
            $data = json_decode($snapshot->data, true);
            $currentTotal = $data['attributes']['total'];
            
            if ($previousTotal && $currentTotal < $previousTotal) {
                $discounts[] = [
                    'timestamp' => $snapshot->created_at,
                    'discount_amount' => $previousTotal - $currentTotal,
                    'discount_percentage' => (($previousTotal - $currentTotal) / $previousTotal) * 100
                ];
            }
            
            $previousTotal = $currentTotal;
        }
        
        return $discounts;
    }
}
```

## Report Templates

### Custom HTML Templates

Create custom HTML report templates:

```php
// config/snapshot.php
'reports' => [
    'templates' => [
        'default' => 'snapshot::reports.default',
        'admin' => 'snapshot::reports.admin',
        'customer' => 'snapshot::reports.customer',
    ]
];

// Usage
$report = $user->getHistoryReport('html', ['template' => 'admin']);
```

**Custom Template Example:**
```blade
{{-- resources/views/snapshot/reports/admin.blade.php --}}
<!DOCTYPE html>
<html>
<head>
    <title>Admin Report: {{ $model['type'] }} #{{ $model['id'] }}</title>
    <style>
        .timeline { margin: 20px 0; }
        .snapshot { border: 1px solid #ddd; margin: 10px 0; padding: 15px; }
        .changes { background: #f9f9f9; padding: 10px; }
        .added { color: green; }
        .removed { color: red; }
        .modified { color: orange; }
    </style>
</head>
<body>
    <h1>Model History Report</h1>
    
    <div class="model-info">
        <h2>{{ $model['type'] }} #{{ $model['id'] }}</h2>
        <p>Report generated: {{ $generated_at }}</p>
    </div>
    
    <div class="statistics">
        <h3>Statistics</h3>
        <ul>
            <li>Total Snapshots: {{ $statistics['total_snapshots'] }}</li>
            <li>Most Changed Fields: {{ implode(', ', array_keys($statistics['most_changed_fields'])) }}</li>
        </ul>
    </div>
    
    <div class="timeline">
        <h3>Timeline</h3>
        @foreach($timeline as $entry)
            <div class="snapshot">
                <h4>{{ $entry['label'] }} ({{ $entry['event_type'] }})</h4>
                <p>{{ $entry['created_at'] }}</p>
                
                @if(isset($entry['changes']))
                    <div class="changes">
                        @foreach($entry['changes']['modified'] as $field => $change)
                            <div class="modified">
                                <strong>{{ $field }}:</strong> 
                                "{{ $change['from'] }}" → "{{ $change['to'] }}"
                            </div>
                        @endforeach
                    </div>
                @endif
            </div>
        @endforeach
    </div>
</body>
</html>
```

### Report Filters

Apply filters to customize reports:

```php
// Get report with custom filters
$filteredReport = $user->getHistoryReport('json', [
    'events' => ['updated'],           // Only show updates
    'fields' => ['name', 'email'],     // Only show specific fields
    'start_date' => '2024-07-01',      // Date range filter
    'end_date' => '2024-07-31',
    'limit' => 50                      // Limit number of entries
]);
```

## Exporting & Sharing

### Scheduled Reports

Generate and email reports automatically:

```php
class GenerateSnapshotReports extends Command
{
    public function handle()
    {
        $criticalUsers = User::where('role', 'admin')->get();
        
        foreach ($criticalUsers as $user) {
            $report = $user->getHistoryReport('html');
            
            Mail::to('admin@company.com')
                ->send(new UserActivityReport($user, $report));
        }
    }
}

// Schedule in Kernel.php
$schedule->command('snapshot:generate-reports')->weekly();
```

### Dashboard Integration

Integrate with dashboards like Laravel Nova, Filament, or custom admin panels:

```php
// Nova resource
public function fields(Request $request)
{
    return [
        // ... other fields
        
        Text::make('Snapshot Count', function () {
            return $this->snapshots()->count();
        }),
        
        Text::make('Last Change', function () {
            $latest = $this->snapshots()->latest()->first();
            return $latest ? $latest->created_at->diffForHumans() : 'Never';
        }),
        
        // Custom snapshot timeline view
        HasMany::make('Snapshots', 'snapshots', SnapshotResource::class),
    ];
}
```

## Performance Optimization

### Report Caching

Cache expensive reports for better performance:

```php
public function getCachedHistoryReport(string $format = 'html'): string
{
    $cacheKey = "snapshot_report_{$this->getMorphClass()}_{$this->getKey()}_{$format}";
    $cacheTTL = 3600; // 1 hour
    
    return Cache::remember($cacheKey, $cacheTTL, function () use ($format) {
        return $this->getHistoryReport($format);
    });
}
```

### Efficient Queries

Optimize database queries for large datasets:

```php
// Efficient timeline query with pagination
public function getTimelinePaginated(int $perPage = 20)
{
    return $this->snapshots()
        ->select(['id', 'label', 'event_type', 'created_at'])
        ->orderBy('created_at', 'desc')
        ->paginate($perPage);
}

// Efficient statistics with raw queries
public function getQuickStats()
{
    return DB::table('snapshots')
        ->where('model_type', $this->getMorphClass())
        ->where('model_id', $this->getKey())
        ->selectRaw('
            COUNT(*) as total,
            COUNT(CASE WHEN event_type = "created" THEN 1 END) as created_count,
            COUNT(CASE WHEN event_type = "updated" THEN 1 END) as updated_count,
            MAX(created_at) as last_snapshot
        ')
        ->first();
}
```

## Next Steps

- [Explore advanced usage patterns](Advanced-Usage)
- [Learn about console commands](Console-Commands)
- [See troubleshooting guide](Troubleshooting)
