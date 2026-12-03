---
name: feature-test-suite
description: "Generates a complete PHPUnit test suite whenever a new feature or module is added to the codebase. Use when: adding a new feature, new module, new controller, new route group, new model, new API endpoint, writing tests for existing untested code, new booking flow, new registration flow, new middleware-protected section. Produces: factory, Unit model tests, Feature controller tests covering happy path + guards + validation + ownership + authorization."
argument-hint: "Name or path of the new feature/module, e.g. 'reservations', 'app/Http/Controllers/Api/InvoiceController.php'"
---

# Feature Test Suite

Generates a complete, passing PHPUnit test suite for a new feature or module in this Laravel 13 + React + Sanctum API + MySQL codebase.

## Stack Conventions

- **Framework**: Laravel 13, PHPUnit 12, MySQL (sqlite `:memory:` in `phpunit.xml` for local tests)
- **Auth**: Sanctum — use `$this->actingAs($user, 'sanctum')` for authenticated API calls
- **API style**: JSON under `/api/v1/...` — prefer `postJson` / `getJson` / `putJson` / `deleteJson`
- **Roles**: `owner` (business-scoped) and `admin` (platform) via `User::$role`
- **Trial**: Owner routes under `trial.active` need a business with active `trial_ends_at` / subscription
- **Factories**: `database/factories/` — each model needs its own factory with relevant states
- **RefreshDatabase**: Use the trait on every Feature/Unit test class that hits the DB
- **File locations**: `tests/Unit/` for model logic, `tests/Feature/` for HTTP tests
- **Create tests with**: `php artisan make:test --phpunit {Name}`

## Procedure

### Step 1 — Explore the feature

Read the relevant files to understand the feature:

- The model(s): `app/Models/`
- The controller(s): `app/Http/Controllers/Api/`
- The routes: `routes/api.php`
- FormRequests: `app/Http/Requests/`
- Resources: `app/Http/Resources/`
- Any middleware applied to the route group

Answer these questions before writing any test:

1. What HTTP method and URL does each action use?
2. What validation rules does the FormRequest enforce?
3. What middleware guards the routes? (`auth:sanctum`, `trial.active`, admin-only, etc.)
4. Does the controller return `ApiResponse` + JsonResource?
5. Does the model use `SoftDeletes`, `HasFactory`, or custom casts/methods?
6. Is the resource scoped by `business_id`?

### Step 2 — Create or update the Factory

Check if a factory already exists in `database/factories/`. If not, create one.

**Factory conventions:**

```php
namespace Database\Factories;

use App\Models\MyModel;
use Illuminate\Database\Eloquent\Factories\Factory;

class MyModelFactory extends Factory
{
    protected $model = MyModel::class;

    public function definition(): array
    {
        return [
            // all required columns with sensible fakes
        ];
    }

    public function active(): static
    {
        return $this->state(['status' => 'active']);
    }
}
```

Add `use HasFactory;` to the model if it is missing.

### Step 3 — Write Unit tests (model logic only)

File: `tests/Unit/{ModelName}Test.php`

Cover every non-trivial method on the model:

- Computed attributes / accessors
- Boolean state checkers (`isOwner()`, `isAdmin()`, trial helpers, etc.)
- Relationships (assert `instanceof` of related class)
- Casts (use `\DateTimeInterface::class` for date casts)

**Unit test template:**

```php
<?php

namespace Tests\Unit;

use App\Models\MyModel;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class MyModelTest extends TestCase
{
    use RefreshDatabase;

    public function test_some_method_returns_true_when_condition_a(): void
    {
        $model = MyModel::factory()->make(['field' => 'value']);

        $this->assertTrue($model->someMethod());
    }
}
```

### Step 4 — Write Feature tests (HTTP layer)

File: `tests/Feature/{Feature}Test.php`

For each controller action, write tests in this order:

#### 4a. Happy path

```php
public function test_owner_can_create_resource(): void
{
    $user = User::factory()->create(['role' => 'owner']);
    $business = Business::factory()->create([
        'trial_ends_at' => now()->addDays(10),
        'subscription_status' => 'trial',
    ]);
    $user->update(['business_id' => $business->id]);

    $response = $this->actingAs($user, 'sanctum')->postJson('/api/v1/resource', [
        // payload
    ]);

    $response->assertCreated()
        ->assertJsonPath('success', true);

    $this->assertDatabaseHas('table', [/* ... */]);
}
```

**Response type decision:**

| Controller return | Test assertion |
|---|---|
| `$this->created(...)` | `->assertCreated()` |
| `$this->success(...)` / `$this->paginated(...)` | `->assertOk()->assertJsonPath('success', true)` |
| Validation failure | `->assertUnprocessable()->assertJsonValidationErrors([...])` |
| Unauthorized | `->assertUnauthorized()` |
| Forbidden | `->assertForbidden()` |

#### 4b. Auth guard

```php
public function test_unauthenticated_users_cannot_access_resource(): void
{
    $this->getJson('/api/v1/protected')->assertUnauthorized();
}
```

#### 4c. Ownership / business scoping

```php
public function test_owner_cannot_access_another_business_resource(): void
{
    $owner = User::factory()->create(['role' => 'owner', 'business_id' => $businessA->id]);
    $foreign = SomeModel::factory()->create(['business_id' => $businessB->id]);

    $this->actingAs($owner, 'sanctum')
        ->getJson("/api/v1/resources/{$foreign->id}")
        ->assertForbidden(); // or assertNotFound — match controller behaviour
}
```

#### 4d. Validation

```php
public function test_store_requires_name(): void
{
    $user = /* owner with active trial */;

    $this->actingAs($user, 'sanctum')
        ->postJson('/api/v1/resource', ['name' => ''])
        ->assertUnprocessable()
        ->assertJsonValidationErrors(['name']);
}
```

#### 4e. Business rule guards

Cover trial expiry, slot conflicts, duplicate names, deactivated owners, admin-only routes, etc.

### Step 5 — Run and fix

```bash
php artisan test --compact --filter=MyFeatureTest
```

Common failures and fixes:

| Failure | Fix |
| --- | --- |
| `Call to undefined method Model::factory()` | Add `use HasFactory;` to the model |
| `Expected 401` but got redirect | Use `*Json` helpers, not `get`/`post` |
| Trial middleware blocks request | Set `trial_ends_at` in the future and `subscription_status` to `trial`/`active` |
| Wrong business data leaked | Assert queries are scoped by `business_id` |
| `assertSoftDeleted` vs null | If model uses `SoftDeletes`, use `$this->assertSoftDeleted($model)` |

Then run related tests only; ask before running the full suite.

## Checklist

Before declaring done:

- [ ] Factory exists with required states
- [ ] `HasFactory` is on the model
- [ ] Unit tests cover non-trivial model methods
- [ ] Feature tests cover: happy path, auth guard, ownership, validation, business rules
- [ ] Assertions match `ApiResponse` / JsonResource shape
- [ ] Trial-protected routes use an active-trial business
- [ ] Filtered `php artisan test` shows 0 failures

## Reference: Route → Auth Setup

| Route group | Setup |
| --- | --- |
| Public (`auth/register`, `auth/login`) | No auth |
| `auth:sanctum` | `$this->actingAs($user, 'sanctum')` |
| `auth:sanctum` + `trial.active` | Owner user + business with active trial |
| Admin routes | `User::factory()->create(['role' => 'admin'])` + `actingAs(..., 'sanctum')` |
