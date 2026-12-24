# Bundle Security

🌐 **English** · [Français](Securite-d-un-bundle) · [日本語](バンドルのセキュリティ)

**Who:** bundle authors. The rules that keep a bundle from showing data to the wrong person, and that the browser enforces on your views.

## Protect every route

`permission:` only **names** the right a route needs. The middlewares check it, so every group needs both:

```php
$router->group('/coffee-fund', function ($r) {
    $r->get('', [CoffeeFundController::class, 'index'], permission: 'coffee_fund.view');
}, middleware: [AuthMiddleware::class, PermissionMiddleware::class]);
```

For `/api/…` routes, use `ApiAuthMiddleware` and `ApiPermissionMiddleware`.

After version 0.3.16, a route that declares a permission without both middlewares, in this order, answers 403 to everyone, Owner included. Up to 0.3.16 it was open to anyone. A route with no `permission:`, or with `'public'`, is still served as is: without `AuthMiddleware`, anyone can open it, and without `PermissionMiddleware`, `managed_store_ids` is never set and your controller reads that as "every store". The generated `ContractTest` reports both mistakes.

## The RBAC scope contract: `managed_store_ids`

Every Web route your bundle registers under `middleware: [AuthMiddleware::class, PermissionMiddleware::class]` must declare a `permission:` — either a precise key from `PermissionCatalog`, or `'public'` (a route intentionally left ungated, e.g. self-service/aggregate pages; omitting `permission:` entirely behaves the same way). `PermissionMiddleware` resolves this into a request attribute, `managed_store_ids`, that every controller down the line is expected to read rather than re-deriving:

- **`null`** — unrestricted. Either the user is Owner, or their role grants your route's permission key with the "all stores" scope checked (`role_permissions.scope = 'global'`) — which can happen even when the *assignment* linking them to that role is itself store-scoped to their home store. Both cases mean the exact same thing: no store filtering.
- **`int[]`** — restricted to exactly these store IDs.

**The one mistake that reintroduces this bug every time**: writing `$request->getAttribute('managed_store_ids') ?? []` instead of branching on `=== null`. It looks harmless because several Core repository methods treat an *empty* filter array as "no filter" — so a list query downstream can keep "working" by coincidence — but the next thing reading the same collapsed value (a store-picker dropdown, an `in_array($storeId, $managedIds)` access check) sees "zero stores", not "every store", and breaks. This exact mistake shipped in `kintai-bundle-daily-report`'s `DailyReportController::indexAll()` (fixed in `fix/global-scope-permission-store-filter`) — always handle `null` as its own branch, mirroring `is_admin`, not as something a `??` fallback can absorb.

Don't re-derive this resolution logic yourself. Reuse the contract's `kintai\Contract\Http\Concerns\HasAdminAccess` trait — `managedIds(Request $request): ?array`, `availableStores(?array $managedIds): array`, `assertStoreAccess(Request $request, int $storeId): void`, `assertAnyStoreAccess(Request $request, array $storeIds): void` — the same trait every official bundle's admin controller uses (see `StorePhotoController` in `kintai-bundle-store-photos` for a real example). It already gets the `null` case right; a hand-rolled equivalent in your own controller is exactly how this class of bug gets reintroduced, one bundle at a time.

If your bundle needs to serve an **uploaded file** (an image, a PDF, an attachment) behind this same authorization, don't build your own file-serving route for it — link into Kintai's own `/storage/{path*}` (route name `storage.file`), which already applies `managed_store_ids` (`StorageFileController::assertPathStoreAccess()`) plus its own upload-path confinement and MIME allow-list. A parallel file-serving route duplicates authorization logic Core already owns, outside of Core's own test coverage.

## Content Security Policy: no inline scripts

Kintai sends `script-src 'self' 'nonce-…'` (`SecurityHeadersMiddleware`): the browser only runs scripts served from Kintai itself, or an inline `<script>` carrying the nonce of the current request. **Inline event attributes (`onclick=`, `onchange=`, `onsubmit=`, `oninput=`…) and `javascript:` links are blocked**, silently — the button just does nothing, with no error on the server. A bundle view must therefore not use them.

- **Inline `<script>`** — only when really needed, with the request's nonce: `<script nonce="<?= csp_nonce() ?>">…</script>`. A `<script type="application/json">` data block is not executed and needs no nonce. Prefer a file in your bundle's `public/js/` (loaded with `bundle_asset()`), which needs nothing.
- **Event attributes** — replace them with declarative `data-*` attributes, handled by `public/assets/js/modules/csp-actions.js` (loaded by the app layout):

| Instead of | Write |
|---|---|
| `onclick="doThing()"` | `data-on-click="doThing"` |
| `onclick="doThing('a', 2)"` | `data-on-click="doThing" data-args='["a", 2]'` |
| `onchange="doThing(this.value)"` | `data-on-change="doThing" data-args='["@value"]'` (`"@this"`, `"@value"`, `"@checked"` are replaced at call time) |
| `onchange="this.form.submit()"` | `data-submit-on-change` |
| `onchange="document.getElementById('f').submit()"` | `data-submit-form="f"` |
| `onclick="location.href='/x'"` | `data-goto="/x"` (http/https only) |
| `onclick="event.stopPropagation()"` | `data-stop-propagation` |
| `onclick="window.print()"` | `data-on-click="@print"` (also `@close`, `@select`, `@removeParent`, `@copy`) |
| `onsubmit="return confirm('…')"`, `onclick="return confirm('…')"` | `data-confirm="…"` on the `<form>` or on the submit button (global confirmation modal) |
| `Button::attrs(['onclick' => 'f()'])` | `Button::attrs(['data-on-click' => 'f'])` |

`data-on-*` only calls a **function you defined yourself** on `window` (a function declaration in your script, or `window.f = …`): browser built-ins such as `eval` or `setTimeout` are refused on purpose, so that an injected attribute cannot become a way to run code. `Button`/`Modal` attribute values are already HTML-escaped by the component — pass the raw value, not `htmlspecialchars()` output.

### Dynamic styles: no `style="…"`

The same rule applies to styles since contract 1.22: the CSP sends `style-src 'self' 'nonce-…'` (no `'unsafe-inline'`), so a `style="…"` attribute is ignored by the browser and a `<style>` block only applies with the nonce — silently, like scripts. Static presentation belongs in your bundle's CSS. A value only known at render time (a colour picked by the user, a bar's height, a percentage) goes through `style_class()` (contract 1.22), which returns a class carrying those declarations:

```php
<div class="bar <?= style_class(['height' => $h . 'px', 'background' => $color]) ?>"></div>
<span class="avatar-chip <?= style_class(['--chip-bg' => $user['color']]) ?>"></span>
```

The rules are collected during the request and emitted in a single `<style nonce="…">` by the layout. A page rendered **without** the layout (print view, PDF preview) must emit them itself with `<?= inline_styles() ?>` just before `</body>`, and put the nonce on its own `<style>` blocks: `<style nonce="<?= csp_nonce() ?>">`. Values are filtered (letters, digits, `#`, `%`, `.`, `,`, `-`, spaces and parentheses only): anything else is dropped, so user data cannot escape the rule. Setting `element.style.x` from JavaScript is not affected by the CSP and stays allowed; building HTML with a `style="…"` attribute in JavaScript is not.

---
See also: [Testing a Bundle](Testing-a-Bundle), [Bundle Data and Views](Bundle-Data-and-Views)
