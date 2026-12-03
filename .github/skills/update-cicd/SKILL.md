---
name: update-cicd
description: "Updates GitHub Actions CI/CD pipeline workflows whenever a new feature, route, model, service, test, or environment variable is added or changed. Use when: adding a new feature, adding a new route, adding a new model, adding a new third-party service, adding a new environment variable, changing PHP or Node.js version, changing the test suite, adding new middleware, deploying to Laravel Cloud, updating deployment config. Produces: targeted edits to .github/workflows/ci.yml and/or .github/workflows/cd.yml — no other files."
argument-hint: "Brief description of what changed, e.g. 'added Stripe payment service', 'new /api/v1/reports route', 'upgraded to PHP 8.4'"
---

# Update CI/CD Pipelines

Keeps `.github/workflows/ci.yml` and `.github/workflows/cd.yml` accurate for this Laravel 13 + React + MySQL + Sanctum + PHPUnit codebase.

## Workflow Files

| File | Trigger | Purpose |
| ---- | ------- | ------- |
| `.github/workflows/ci.yml` | `pull_request` → `main` | Lint PHP (Pint), optionally lint JS, run PHPUnit |
| `.github/workflows/cd.yml` | `push` → `main` | Build Vite assets, deploy to Laravel Cloud |

## Stack (source of truth)

- **PHP**: match `composer.json` / AGENTS.md (currently 8.4 locally; keep CI in sync)
- **Node.js**: 20 via `actions/setup-node@v4`
- **Database**: MySQL 8.x for CI service (local PHPUnit uses sqlite `:memory:` from `phpunit.xml`)
- **Tests**: PHPUnit via `php artisan test` (not Pest)
- **Linting**: Pint (`./vendor/bin/pint --test`); JS lint only if `npm run lint` exists in `package.json`
- **Frontend build**: Vite (`npm run build`)
- **Deployment**: Laravel Cloud CLI

## Procedure

### Step 1 — Understand what changed

| Change type | Affects |
| --- | --- |
| New PHP extension | `ci.yml` + `cd.yml` → `extensions` |
| New env variable needed in tests | `ci.yml` → `env:` on test job |
| New third-party service | `ci.yml` services / secrets; `cd.yml` secrets |
| PHP version change | `ci.yml` + `cd.yml` → `php-version` |
| Node.js version change | `ci.yml` + `cd.yml` → `node-version` |
| New npm package / build step | build steps |
| New migration | usually no change (CI already migrates) |
| New route/feature only | no pipeline change if tests cover it |
| Test runner change | `ci.yml` test command |

### Step 2 — Read current workflows

Read `.github/workflows/ci.yml` and `.github/workflows/cd.yml` fully before editing.

### Step 3 — Read changed source

- `composer.json` for PHP version
- `package.json` for Node scripts / engines
- `.env.example` for new env keys
- `config/queue.php`, `config/cache.php` for infra services

### Step 4 — Apply targeted edits

- Preserve existing jobs; change only what is required
- Keep YAML indentation at 2 spaces
- Prefer `php artisan test --compact` over `./vendor/bin/pest`
- Do not assume ESLint exists — check `package.json` scripts first
- Align DB name/credentials with the MySQL service container

### Step 5 — Verify

1. Every required secret has a `secrets.` reference
2. Service containers have health checks and ports
3. Env vars required by tests are present
4. Test command matches PHPUnit

## Common Additions

### Redis service

```yaml
services:
  redis:
    image: redis:7-alpine
    options: >-
      --health-cmd "redis-cli ping"
      --health-interval 10s
      --health-timeout 5s
      --health-retries 5
    ports:
      - 6379:6379
```

### PHP extension

```yaml
- uses: shivammathur/setup-php@v2
  with:
    php-version: "8.4"
    extensions: pdo_mysql, redis
```
