---
name: review-laravel-controller
description: "Reviews Laravel controllers for architectural compliance. Use when: auditing a controller, reviewing a controller, checking controller quality, validating controller structure, ensuring FormRequest usage, checking for business logic in controllers, verifying JsonResource / ApiResponse responses. Enforces three rules: (1) validation via FormRequests only, (2) no inline business logic (must live in Services), (3) all API responses use ApiResponse + JsonResource."
argument-hint: "Path to the controller file or directory, e.g. app/Http/Controllers/Api/ReservationController.php"
---

# Review Laravel Controller

Reviews one or more Laravel API controllers and enforces the three architectural rules for CourtRivals.

## Rules

| # | Rule | Pass Condition | Common Violation |
| --- | --- | --- | --- |
| 1 | **FormRequests** | Every write/input method uses a typed `FormRequest` | `$request->validate([...])`, bare `Request` on store/update |
| 2 | **No business logic** | Controllers stay thin; multi-step rules live in Services | Complex queries, conflict checks, mail, orchestration in controller |
| 3 | **ApiResponse + JsonResource** | Responses go through `ApiResponse` helpers wrapping JsonResources | Raw `response()->json($array)`, returning plain models/collections |

## Project conventions

- Controllers live under `app/Http/Controllers/Api/`
- Shared helpers: `App\Http\Concerns\ApiResponse` (`success`, `created`, `paginated`, etc.)
- Resources: `app/Http/Resources/`
- FormRequests: `app/Http/Requests/`
- Auth: Sanctum (`auth:sanctum`); business scoping via `business_id`
- Frontend is React consuming JSON — there is **no** Inertia

## Procedure

### 1. Identify scope

If the user named a specific file, read that file.  
If no file is given, list `app/Http/Controllers/Api/` and review the requested set (or ask).

### 2. For each controller

#### 2a. Read the file

Note namespace, public methods, parameter types, and imports.

#### 2b. Rule 1 — FormRequests

Flag:

- `$request->validate([`
- Bare `Illuminate\Http\Request` on methods that accept user input (`store`, `update`, etc.)

Pass when the parameter extends `FormRequest`.

#### 2c. Rule 2 — No business logic

Flag Eloquent create/update/delete orchestration beyond simple CRUD, mail sending, conflict/limit checks, and multi-step workflows. Simple scoped queries for index/show may be noted as soft guidance if the codebase already does them inline — prefer Services for non-trivial logic.

#### 2d. Rule 3 — ApiResponse + JsonResource

Flag:

- `response()->json($array)` without Resource
- `return $model` / `return $collection`
- Missing `ApiResponse` trait usage when siblings use it

Pass when returning `$this->success(new XxxResource(...))`, `$this->created(...)`, `$this->paginated(..., XxxResource::class)`, etc.

### 3. Produce the review report

Use [./references/report-template.md](./references/report-template.md).

For every violation: quote lines, name the rule, give a concrete fix.

### 4. Offer to fix

Ask before implementing. If yes: create missing FormRequests, Services, and Resources; refactor one controller at a time; re-validate.
