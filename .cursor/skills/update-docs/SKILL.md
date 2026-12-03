---
name: update-docs
description: "Updates CourtRivals project documentation whenever a new feature is added, an existing feature is revised, a new route is registered, a new model or service is introduced, or any user-facing behaviour changes. Use when: adding a feature, changing a route, updating a model, changing auth/billing behaviour, revising environment variables. Produces: targeted edits to README.md and/or context.md — never invent a Docs.vue page."
argument-hint: "Brief description of what changed, e.g. 'added open-play sessions', 'new /api/v1/invoices route', 'added trial middleware'"
---

# Update Docs Skill

Keeps project documentation accurate after any meaningful change.

## Documentation Targets

This project is a **React SPA + Sanctum JSON API**. There is **no** `resources/js/pages/Docs.vue` and no Inertia docs page.

| File | When to update |
| ---- | -------------- |
| `README.md` | Setup steps, stack summary, env vars, high-level feature list |
| `context.md` | Detailed codebase map — prefer triggering `context-sync` for structural changes |

If `context.md` does not exist and the change is structural (new model/route/feature), run a `context-sync` full or targeted update instead of inventing a frontend Docs page.

## Procedure

### Step 1 — Identify what changed

- New **model / table** → `context.md` (Models), optionally README feature list
- New **API route** → `context.md` (Routes), README if public-facing
- New **feature / React page** → README features + `context.md` Features
- New **env variable** → README env section + `.env.example` (if not already present) + `context.md` Environment
- Changed **auth** → README + `context.md` Auth & Middleware

### Step 2 — Read current docs and source

Read `README.md` (and `context.md` if present). Read the changed source files — do not guess.

### Step 3 — Apply minimal edits

- Prefer small, targeted edits
- Do not rewrite the entire README
- Do not create Vue/Inertia documentation pages
- Keep tone practical and accurate to CourtRivals (court booking / gym operations for business owners)

### Step 4 — Confirm

Tell the user which files/sections were updated.

## Anti-patterns

- Creating or editing `resources/js/pages/Docs.vue`
- Referencing DokHub, doctors, patients, or Pest
- Documenting Inertia/Vue routes that do not exist
