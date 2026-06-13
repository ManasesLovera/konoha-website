# Task 04 — Ichiraku Counter: Live Cart + Order Summary

**Branch:** `task/04-ichiraku-cart`
**Complexity:** Medium-High (~120 lines JS)
**File to EDIT:** `ichiraku-counter.html`
**Depends on:** Task 01 (`js/cart.js` and `js/loyalty.js` must exist)

---

## Goal
Wire the "Add" buttons on menu cards to the shared cart. Re-render the `.order-summary`
panel in the `.commerce-rail` dynamically from live cart state.

---

## Step 1 — Load the cart scripts

Add these two lines just before `</body>`:
```html
<script src="js/cart.js"></script>
<script src="js/loyalty.js"></script>
```
Place them BEFORE your inline `<script>` block.

---

## Step 2 — Add data attributes to "Add" buttons

Each `.btn-order-sm` inside a `.menu-card` needs product data:

| Card title | data-id | data-price | data-emoji | data-name |
|---|---|---|---|---|
| Sunfire Ramen | `sunfire-ramen` | `18` | `🍜` | `Sunfire Ramen` |
| Storm Katsu Slider | `storm-katsu` | `16` | `🍱` | `Storm Katsu Slider` |
| Moonleaf Spritz | `moonleaf-spritz` | `13` | `🍹` | `Moonleaf Spritz` |
| Omakase Tasting (from Task 03) | `omakase-tasting` | `45` | `🎋` | `Omakase Tasting` |
| Sakura Staff Roll (from Task 03) | `sakura-roll` | `22` | `🌸` | `Sakura Staff Roll` |

Also add `data-category="food"` to food buttons, `data-category="cocktail"` to Moonleaf Spritz.

---

## Step 3 — Wire "Add" buttons

In your inline script:
```js
document.querySelectorAll('.btn-order-sm').forEach(function(btn) {
  btn.addEventListener('click', function() {
    var id = btn.getAttribute('data-id');
    var name = btn.getAttribute('data-name');
    var price = parseFloat(btn.getAttribute('data-price'));
    var emoji = btn.getAttribute('data-emoji');
    var category = btn.getAttribute('data-category') || 'food';
    KonohaCart.addItem(id, name, price, 1, emoji, category);

    // Visual feedback
    var orig = btn.textContent;
    btn.textContent = 'Added!';
    btn.disabled = true;
    setTimeout(function() { btn.textContent = orig; btn.disabled = false; }, 1000);
  });
});
```

---

## Step 4 — `renderOrderSummary()` function

The `.order-summary` div contains (in order):
1. `.order-heading` — "Tray & Booth" — **keep**
2. `.progress-panel` — kitchen progress steps — **keep**
3. One or more `.order-item-row` divs — **REPLACE these dynamically**
4. `.totals` — subtotal/tax/grand — **keep, update values**
5. `.btn-checkout` — "Confirm Order" — **keep**

```js
function renderOrderSummary() {
  var summary = document.querySelector('.order-summary');

  // Remove existing .order-item-row elements
  summary.querySelectorAll('.order-item-row').forEach(function(r) { r.remove(); });

  // Remove empty-state placeholder if exists
  var placeholder = summary.querySelector('.empty-tray');
  if (placeholder) placeholder.remove();

  var items = KonohaCart.getItems();
  var totals = summary.querySelector('.totals');

  if (items.length === 0) {
    var ph = document.createElement('div');
    ph.className = 'empty-tray';
    ph.style.cssText = 'padding:12px;text-align:center;color:#8E8E93;font-size:13px;';
    ph.textContent = 'Your tray is empty — add items above.';
    summary.insertBefore(ph, totals);
  } else {
    items.forEach(function(item) {
      var row = document.createElement('div');
      row.className = 'order-item-row';
      row.innerHTML =
        '<div class="order-item-left">' +
          '<div class="order-item-badge">' + (item.emoji || '🍽') + '</div>' +
          '<div>' +
            '<div class="order-item-name">' + item.name + '</div>' +
            '<div class="order-item-sub">qty ' + item.qty + '</div>' +
          '</div>' +
        '</div>' +
        '<div style="display:flex;align-items:center;gap:8px;">' +
          '<div style="display:flex;align-items:center;gap:4px;">' +
            '<button onclick="KonohaCart.updateQty(\'' + item.id + '\',-1)" ' +
              'style="background:#FFFFFF12;border:1px solid #FFFFFF1A;color:#F5F5F7;' +
              'width:22px;height:22px;border-radius:6px;cursor:pointer;font-size:14px;line-height:1;">−</button>' +
            '<span style="font-size:12px;color:#F5F5F7;min-width:16px;text-align:center;">' + item.qty + '</span>' +
            '<button onclick="KonohaCart.updateQty(\'' + item.id + '\',1)" ' +
              'style="background:#FFFFFF12;border:1px solid #FFFFFF1A;color:#F5F5F7;' +
              'width:22px;height:22px;border-radius:6px;cursor:pointer;font-size:14px;line-height:1;">+</button>' +
          '</div>' +
          '<div class="order-item-price">$' + (item.price * item.qty) + '</div>' +
        '</div>';
      summary.insertBefore(row, totals);
    });
  }

  // Update totals
  var total = KonohaCart.getTotal();
  var totalRows = summary.querySelectorAll('.total-row .value');
  // First .value = Subtotal, last .value = Grand total
  if (totalRows.length >= 1) totalRows[0].textContent = '$' + total;
  if (totalRows.length >= 3) totalRows[2].textContent = '$' + total;
}
```

---

## Step 5 — Wire up cart listeners

```js
KonohaCart.onChange(renderOrderSummary);
renderOrderSummary(); // initial render on page load
```

---

## Step 6 — "Confirm Order" button

```js
document.querySelector('.btn-checkout').addEventListener('click', function() {
  if (KonohaCart.getCount() === 0) {
    showToast('Add items to your tray first!');
    return;
  }
  var total = KonohaCart.getTotal();
  KonohaLoyalty.addPoints(Math.floor(total));
  KonohaCart.clear();
  showToast('Order confirmed! +' + Math.floor(total) + ' chakra points earned.');
});
```

(Requires `showToast` — copy the toast helper from Task 02 into this script block if not already present.)

---

## Constraints
- Do NOT touch `.order-heading`, `.progress-panel`, `.totals` class structure
- The `$` in prices must be plain strings, not formatted with decimals (e.g. `$18` not `$18.00`)
- The qty controls use inline styles only — do NOT add a `<style>` block
