# PHP Enums: Syntax, Architecture, and Flow

This guide breaks down modern PHP Enums (PHP 8.1+) and how they are structured, typed, and integrated across Laravel within PulseForge.

---

## 1. Core Anatomy of an Enum

Here is the baseline implementation from [`app/Enums/IncidentSeverity.php`](file:///e:/PulseForge-Project-n-Documentation/PulseForge-L13/app/Enums/IncidentSeverity.php):

```php
<?php

declare(strict_types=1);

namespace App\Enums;

enum IncidentSeverity: string
{
    case Minor = 'minor';
    case Major = 'major';
    case Critical = 'critical';

    /**
     * Determine badge color for frontend presentation.
     */
    public function color(): string
    {
        return match ($this) {
            self::Minor => 'yellow',
            self::Major => 'orange',
            self::Critical => 'red',
        };
    }
}
```

### Breakdown of Syntax:
1. **`enum IncidentSeverity: string`**:
   - Declares a **Backed Enum**.
   - The `: string` indicates that each enum case is backed by an underlying scalar string.
2. **`case Minor = 'minor';`**:
   - **Case Identifier (Key)**: Written in **TitleCase / PascalCase** (`Minor`, `Major`, `Critical`).
   - **Backing Value**: The scalar value (`'minor'`, `'major'`, `'critical'`) stored in the database or serialized into JSON.
3. **Methods on Enums (`color(): string`)**:
   - Enums can contain methods, interfaces, and traits.
   - Inside an enum method, `$this` refers to the specific case instance currently being evaluated.
4. **Exhaustive `match ($this)`**:
   - PHP's `match` ensures compile-time/runtime exhaustiveness. If a new severity case is added later but omitted in `color()`, PHP throws an `UnhandledMatchError`, immediately preventing undetected missing cases.

---

## 2. What Does "Backed" Mean?

In PHP, enums come in two flavors:

### A. Pure Enums (Unit Enums)
```php
enum IncidentSeverity
{
    case Minor;
    case Major;
    case Critical;
}
```
- Cases are purely identity-based singleton objects.
- **No scalar value**: `$severity->value` does not exist and throws an error.
- **No DB storage**: Cannot be easily saved to a database column because databases require scalar strings (`VARCHAR`) or numbers (`INT`).

### B. Backed Enums
```php
enum IncidentSeverity: string
{
    case Minor = 'minor';
    case Major = 'major';
    case Critical = 'critical';
}
```
- Each case is backed by a primitive scalar (`string` or `int`).
- Bridges PHP's object domain and the database's scalar storage.

### Rules for Backed Enums:
1. **Permitted Types**: Only `: string` or `: int` (no `float`, `bool`, or `array`).
2. **Strict Uniformity**: Every case must define a value of the specified type.
3. **Uniqueness**: Values must be unique across all cases.

---

## 3. Built-in Properties and Methods

PHP backed enums provide built-in properties and static helper methods:

| Feature | Syntax | Output Example |
| :--- | :--- | :--- |
| **Case Name** | `IncidentSeverity::Minor->name` | `'Minor'` |
| **Scalar Value** | `IncidentSeverity::Minor->value` | `'minor'` |
| **Strict Hydration** | `IncidentSeverity::from('major')` | `IncidentSeverity::Major` (throws `ValueError` if missing) |
| **Safe Hydration** | `IncidentSeverity::tryFrom('unknown')` | `null` |
| **All Cases Array**| `IncidentSeverity::cases()` | `[IncidentSeverity::Minor, IncidentSeverity::Major, ...]` |

---

## 4. Are Enums Classes?

**Yes.** Under the hood in the PHP engine, an Enum is a specialized, sealed class that implements internal interfaces (`UnitEnum` and `BackedEnum`).

Because enums are classes:
- The `::class` pseudo-constant is valid: `IncidentSeverity::class` resolves to `"App\Enums\IncidentSeverity"`.
- Cases are singleton objects: `$severity instanceof IncidentSeverity` is `true`.

### Comparison: Enum vs. Regular Class

| Capability | Regular Class | Enum |
| :--- | :---: | :---: |
| `::class` string resolution | ✅ | ✅ |
| Methods & static methods | ✅ | ✅ |
| Implements interfaces | ✅ | ✅ |
| Uses traits | ✅ | ✅ |
| Instantiation via `new` | ✅ | ❌ (Forbidden) |
| Class inheritance (`extends`) | ✅ | ❌ (Forbidden) |
| Arbitrary instance properties | ✅ | ❌ (Only `name` & `value`) |
| Cloning (`clone`) | ✅ | ❌ (Forbidden, strict singletons) |

---

## 5. End-to-End Lifecycle & Integration in Laravel

### Step 1: Eloquent Model Casting
In [`app/Models/Incident.php`](file:///e:/PulseForge-Project-n-Documentation/PulseForge-L13/app/Models/Incident.php#L53-L63):

```php
protected function casts(): array
{
    return [
        'severity' => IncidentSeverity::class,
        'status' => IncidentStatus::class,
    ];
}
```
- **Reading from DB**: `'major'` stored in the database is automatically hydrated into `IncidentSeverity::Major`.
- **Writing to DB**: Passing an enum instance to `$incident->severity = IncidentSeverity::Critical` automatically writes `'critical'` to the database.

---

### Step 2: Request Validation
In Form Requests or Controllers:

```php
use App\Enums\IncidentSeverity;
use Illuminate\Validation\Rule;

$request->validate([
    'severity' => ['required', Rule::enum(IncidentSeverity::class)],
]);
```
Laravel validates that the incoming payload contains one of the backing string values (`'minor'`, `'major'`, `'critical'`).

---

### Step 3: Type-Safe Business Logic
In Actions or Services (e.g. [`app/Actions/Incidents/ProcessMonitorFailureAction.php`](file:///e:/PulseForge-Project-n-Documentation/PulseForge-L13/app/Actions/Incidents/ProcessMonitorFailureAction.php)):

```php
use App\Enums\IncidentSeverity;
use App\Enums\IncidentStatus;

Incident::create([
    'tenant_id' => $monitor->tenant_id,
    'monitor_id' => $monitor->id,
    'title' => "Outage detected: {$monitor->name}",
    'status' => IncidentStatus::Investigating,
    'severity' => IncidentSeverity::Major,
    'started_at' => now(),
]);
```
Typing mistakes (e.g., `'critcal'`) are completely eliminated at design time by PHP and static analysis.

---

### Step 4: Presentation / UI
In Blade or Inertia templates:

```blade
<span class="badge text-{{ $incident->severity->color() }}-600 bg-{{ $incident->severity->color() }}-100">
    {{ $incident->severity->name }}
</span>
```
All UI presentation logic (colors, labels, icons) remains encapsulated inside the Enum instead of spilling into templates or controllers.
