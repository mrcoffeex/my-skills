---
name: phpunit-testing
description: "Use this skill for PHPUnit testing in this Laravel project. Trigger whenever any test is being written, edited, fixed, or refactored — including fixing tests that broke after a code change, adding assertions, and TDD workflows. Always activate when the user asks how to write tests, mentions test files or directories (tests/Feature, tests/Unit), or needs feature/unit coverage. Covers: PHPUnit class tests, RefreshDatabase, Sanctum actingAs, JSON API assertions, factories. Do not use for factories, seeders, migrations, controllers, models, or non-test PHP code beyond what the test needs."
license: MIT
metadata:
    author: courtrivals
---

# PHPUnit Testing

This application uses **PHPUnit 12** (not Pest). All tests must be PHPUnit classes.

## Documentation

Use `search-docs` for Laravel testing patterns. Prefer existing tests in `tests/Feature/` as the style source of truth.

## Creating Tests

```bash
php artisan make:test --phpunit {Name}
php artisan make:test --phpunit --unit {Name}
```

Do **not** use `--pest`. Do **not** convert existing PHPUnit tests to Pest.

## Test Organization

- Feature tests: `tests/Feature/`
- Unit tests: `tests/Unit/`
- Do NOT remove tests without approval

## Basic Structure

Match sibling files. Typical pattern:

```php
<?php

namespace Tests\Feature;

use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class ExampleTest extends TestCase
{
    use RefreshDatabase;

    public function test_example(): void
    {
        $user = User::factory()->create();

        $this->actingAs($user, 'sanctum')
            ->getJson('/api/v1/auth/me')
            ->assertOk();
    }
}
```

## Running Tests

- Minimal filter: `php artisan test --compact --filter=testName`
- Single file: `php artisan test --compact tests/Feature/ExampleTest.php`
- Full suite: `php artisan test --compact` (ask before running all)

## API Assertions

Prefer specific helpers over raw status codes:

| Use | Instead of |
| --- | --- |
| `assertSuccessful()` / `assertOk()` | `assertStatus(200)` |
| `assertCreated()` | `assertStatus(201)` |
| `assertUnauthorized()` | `assertStatus(401)` |
| `assertForbidden()` | `assertStatus(403)` |
| `assertUnprocessable()` | `assertStatus(422)` |
| `assertJsonValidationErrors([...])` | Manual JSON digging for validation |

Use `*Json` request helpers for API routes so Accept headers are correct.

## Auth

```php
$this->actingAs($user, 'sanctum');
```

Unauthenticated API calls should `assertUnauthorized()` (401), not expect a login redirect.

## Factories

Use model factories. Check for custom states before manually setting attributes.

## Common Pitfalls

- Writing Pest `it()` / `expect()` syntax in this PHPUnit project
- Using `get()`/`post()` instead of `getJson()`/`postJson()` for `/api/v1` routes
- Forgetting `RefreshDatabase`
- Forgetting Sanctum guard: `actingAs($user, 'sanctum')`
- Using `assertStatus(200)` instead of `assertOk()` / `assertSuccessful()`
- Deleting tests without approval
