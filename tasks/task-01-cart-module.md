# Task 01 — Shared Cart & Loyalty Module

**Branch:** `task/01-cart-module`
**Complexity:** Low (~80 lines JS)
**Files to CREATE:** `js/cart.js`, `js/loyalty.js`
**Depends on:** nothing

---

## Goal
Create two vanilla-JS modules that all other pages load via `<script src="...">`.
These expose global objects (`window.KonohaCart`, `window.KonohaLoyalty`) backed by `localStorage`.

---

## Deliverable 1 — `js/cart.js`

Wrap in an IIFE. Expose `window.KonohaCart` with these methods:

### `KonohaCart.getItems() → Array`
Reads and returns the JSON array stored at localStorage key `"konoha-cart"`.
Returns `[]` if empty or malformed.

### `KonohaCart.addItem(id, name, price, qty, emoji, category)`
- Load current items.
- If an item with `id` already exists, increment its `qty` by `qty` (default 1).
- Otherwise push `{ id, name, price: Number(price), qty: qty||1, emoji: emoji||'', category: category||'' }`.
- Save and fire listeners.

### `KonohaCart.removeItem(id)`
Filter out item with matching id, save, fire listeners.

### `KonohaCart.updateQty(id, delta)`
Add `delta` to matching item's qty. If qty reaches 0 or below, remove the item.
Save and fire listeners.

### `KonohaCart.getTotal() → Number`
Sum of `item.price * item.qty` for all items.

### `KonohaCart.getCount() → Number`
Sum of `item.qty` for all items.

### `KonohaCart.clear()`
Set cart to `[]`, save, fire listeners.

### `KonohaCart.onChange(fn)`
Register `fn` as a listener. Called (no args) after every save.

---

## Deliverable 2 — `js/loyalty.js`

Wrap in an IIFE. Storage key: `"konoha-loyalty"`. Schema: `{ points: N }`.
Expose `window.KonohaLoyalty`:

- `getPoints() → Number` — reads `points` field, returns 0 if missing
- `addPoints(n)` — adds n to current points, saves
- `setPoints(n)` — sets points to n, saves

---

## Constraints
- Pure ES5-compatible vanilla JS (no arrow functions, no const/let, no classes if you prefer IE-safe)
- ES6 is fine if you prefer — just no imports/exports or module syntax
- No `console.log` left in the final code
- No external dependencies

---

## Example usage (for reference, do not include in the files)
```js
KonohaCart.addItem('sunfire-ramen', 'Sunfire Ramen', 18, 1, '🍜', 'food');
KonohaCart.getTotal(); // 18
KonohaCart.updateQty('sunfire-ramen', 2); // qty is now 3
KonohaCart.getCount(); // 3
KonohaCart.clear();
KonohaLoyalty.addPoints(18); // now has 18 points
```
