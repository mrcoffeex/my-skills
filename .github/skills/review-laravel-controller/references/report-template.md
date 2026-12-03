# Controller Review: `{ControllerName}`

## Summary

| Rule | Status | Violations |
| ---- | ------ | ---------- |
| FormRequests | ✅ Pass / ❌ Fail | N |
| No business logic | ✅ Pass / ❌ Fail | N |
| ApiResponse + JsonResource | ✅ Pass / ❌ Fail | N |

---

## Rule 1 — FormRequests

### `{methodName}()` ❌

**Violation:** Inline validation instead of a FormRequest.

```php
// Current
public function store(Request $request)
{
    $validated = $request->validate([
        'name' => ['required', 'string', 'max:100'],
    ]);
```

**Fix:** Create `app/Http/Requests/...Request.php` and type-hint it:

```php
public function store(StoreCourtRequest $request): JsonResponse
{
    $validated = $request->validated();
```

---

## Rule 2 — No business logic

### `{methodName}()` ❌

**Violation:** Multi-step business rules live in the controller.

```php
// Current — conflict checks / orchestration in controller
```

**Fix:** Move to `app/Services/{Domain}Service.php` and keep the controller as validate → service → resource.

---

## Rule 3 — ApiResponse + JsonResource

### `{methodName}()` ❌

**Violation:** Returns raw JSON or a plain model instead of `ApiResponse` + JsonResource.

```php
// Current
return response()->json($court);
```

**Fix:**

```php
return $this->success(new CourtResource($court));
// or
return $this->created(new CourtResource($court));
```

---

## Recommended next steps

1. Create missing FormRequest classes: `{list}`
2. Create missing Service classes: `{list}`
3. Create missing Resource classes: `{list}`
4. Refactor controller to use `ApiResponse` consistently
