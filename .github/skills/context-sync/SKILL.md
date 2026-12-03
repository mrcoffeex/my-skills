---
name: context-sync
description: "Generates and maintains context.md — a single living document capturing the full CourtRivals codebase: models, routes, services, features, middleware, and environment variables. Use when: generating context.md for the first time, adding a new feature, adding a new model, adding a new route, adding a new service or integration, changing auth/middleware, changing env vars, onboarding to the codebase, understanding the project, updating project documentation. Produces: targeted edits to context.md (or creates it if absent) — no other files."
argument-hint: "What changed, e.g. 'added open-play sessions', 'new invoice module', 'new calendar filters', or 'full regeneration'"
---

# Context Sync Skill

Generates and keeps `context.md` accurate — a living codebase map for developer onboarding, AI context priming, and change tracking.

## Output File

**Location**: `context.md` (project root)  
**Purpose**: Single source of truth about the codebase — what it does, how it's structured, every model/route/service/feature.  
**Audience**: Developers, CI, AI agents needing full project context.

---

## Sections in context.md

| Section                      | Content                                                                 |
| ---------------------------- | ----------------------------------------------------------------------- |
| `## Overview`                | What CourtRivals is, who uses it, tech stack summary                       |
| `## Architecture`            | Directory map, key file roles, request lifecycle                        |
| `## Models & Relationships`  | Every Eloquent model, columns, relationships, key methods              |
| `## Routes`                  | All API routes grouped by prefix, with method, path, controller, middleware |
| `## Auth & Middleware`       | Sanctum auth, middleware aliases, what each guards                      |
| `## Features`                | Features grouped by role (Owner / Admin / Guest)                        |
| `## Services & Integrations` | Third-party services and internal service classes                       |
| `## Environment Variables`   | All `.env` keys grouped by service with description                     |
| `## Test Coverage`           | Test file → feature/controller mapping                                  |

---

## Trigger → Section Mapping

| Change type                      | Sections to update                                                              |
| -------------------------------- | ------------------------------------------------------------------------------- |
| New model                        | Models & Relationships, Features (if user-facing), Routes (if model has routes) |
| New route / controller           | Routes, Features, Auth & Middleware (if new middleware)                         |
| New feature                      | Features, Routes, Models & Relationships (if new model)                         |
| New third-party service          | Services & Integrations, Environment Variables                                  |
| New middleware                   | Auth & Middleware                                                               |
| New env variable                 | Environment Variables                                                           |
| New test file                    | Test Coverage                                                                   |
| "full regeneration" or first run | All sections                                                                    |

---

## Procedure

### Step 1 — Determine mode

- If `context.md` does not exist → **full generation** (all sections).
- If argument says "full regeneration" or "regenerate" → **full generation**.
- Otherwise → **targeted update** (see Trigger → Section Mapping above).

### Step 2 — Read relevant source files

For **full generation**, read all of the following in parallel batches:

**Batch A** (structure):

- `composer.json`, `package.json` — tech stack versions
- `app/Models/` — list all model files
- `routes/api.php`, `routes/web.php` — full route map
- `bootstrap/app.php` — middleware aliases

**Batch B** (models — read each):

- Every file in `app/Models/` — fillable, casts, relationships, key methods

**Batch C** (features):

- `app/Http/Controllers/Api/` — list all controllers
- `resources/js/pages/` — list all React (`.jsx`) pages
- `app/Services/` — list all services (if present)

**Batch D** (config/env):

- `.env.example` or `config/services.php`, `config/mail.php`, `config/queue.php`
- `app/Http/Middleware/` — every middleware file

For **targeted updates**, read only the files relevant to what changed.

### Step 3 — Write or update context.md

Follow the template in [./references/context-template.md](./references/context-template.md).

**Rules for writing:**

- Use `###` for model names, route groups, feature names — never go deeper than `####`
- Relationships: one bullet per relation, format `- hasMany Court (via business_id)`
- Routes table: 4 columns — Method | Path | Controller action | Middleware
- Keep each section self-contained
- For features, use checkboxes: `- [x] Feature name — brief description`
- Do NOT include code blocks of full file contents — summaries only
- Maximum file length: 600 lines. If it would exceed that, trim the Routes section to only list route groups

### Step 4 — Validate

After writing:

1. Check every model mentioned in Routes exists in Models & Relationships
2. Check every middleware alias used in Routes exists in Auth & Middleware
3. Check Features covers all visible pages in `resources/js/pages/`
4. Confirm `context.md` is in the project root

---

## context.md Freshness Contract

| Trigger                                   | What to pass as argument |
| ----------------------------------------- | ------------------------ |
| After `feature-test-suite` completes      | The feature name         |
| After `update-docs` completes             | The change description   |
| After a new model migration is created    | `new model: ModelName`   |
| After a new environment variable is added | `new env: VAR_NAME`      |
| On demand / codebase onboarding           | `full regeneration`      |

---

## Quality Criteria

- [ ] Every model in `app/Models/` has an entry
- [ ] Every route group in `routes/api.php` is represented
- [ ] All middleware aliases from `bootstrap/app.php` are listed
- [ ] All third-party services in `config/services.php` are documented
- [ ] Feature list matches pages in `resources/js/pages/`
- [ ] File stays under 600 lines
