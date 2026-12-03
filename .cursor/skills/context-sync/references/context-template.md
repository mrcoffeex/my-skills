# context.md Template

Use this template verbatim for the structure of every generated `context.md`. Replace placeholder text in `{curly braces}` with real content discovered from the codebase.

---

```markdown
# {Project Name} — Codebase Context

> Last updated: {YYYY-MM-DD}  
> Stack: {framework} · {frontend} · {database} · {deployment}

---

## Overview

{One paragraph: what the product does, who the users are, what problem it solves.}

### User Roles

| Role    | Description   |
| ------- | ------------- |
| `guest` | {description} |
| `owner` | {description} |
| `admin` | {description} |

---

## Architecture
```

{top-level directory tree — max 2 levels deep, annotate each line}
app/
Http/Controllers/Api/ — JSON API handlers (Sanctum)
Http/Requests/ — FormRequest validation
Http/Resources/ — Eloquent API Resources
Http/Concerns/ — Shared response helpers (ApiResponse)
Models/ — Eloquent models
Services/ — Business logic (when extracted)
database/
migrations/ — Schema definitions
factories/ — Test data factories
seeders/ — DB seeders
resources/js/
pages/ — React page components (.jsx)
components/ — Shared React components
routes/
api.php — Versioned API routes (`/api/v1/...`)
web.php — SPA shell / web routes
tests/
Feature/ — HTTP integration tests (PHPUnit)
Unit/ — Model unit tests (PHPUnit)

```

### Request Lifecycle

{Arrow diagram or numbered steps: Request → Sanctum middleware → Controller → (Service) → ApiResponse / JsonResource}

---

## Models & Relationships

### {ModelName}

**File**: `app/Models/{ModelName}.php`
**Table**: `{table_name}`
**Traits**: {HasFactory, HasApiTokens, …}

**Key columns**: `{col}`, `{col}`, `{col}`
**Casts**: `{col}` → `{type}`

**Relationships**:
- {relationType} {RelatedModel} (via `{foreign_key}`)

**Key methods**: `{method}()` — {brief}

---

## Routes

### {Group name} (`{prefix}` · middleware: `{list}`)

| Method | Path | Controller action | Middleware |
| ------ | ---- | ----------------- | ---------- |
| GET    | /api/v1/... | Controller@action | auth:sanctum |

---

## Auth & Middleware

| Alias / Guard | Class or mechanism | Guards |
| ------------- | ------------------ | ------ |
| `auth:sanctum` | Laravel Sanctum | Authenticated API users |
| `trial.active` | {middleware class} | Active trial / subscription |

---

## Features

### Owner
- [x] {Feature} — {brief}

### Admin
- [x] {Feature} — {brief}

### Guest
- [x] {Feature} — {brief}

---

## Services & Integrations

| Service | Purpose | Config / env |
| ------- | ------- | ------------ |
| {name}  | {why}   | {keys}       |

---

## Environment Variables

### {Group}
| Key | Description |
| --- | ----------- |
| `{KEY}` | {hint} |

---

## Test Coverage

| Test file | Covers |
| --------- | ------ |
| `tests/Feature/{Name}Test.php` | {feature / controller} |
```
