# Task 07 — Ninja Tools Market: Cart Integration

**Branch:** `task/07-market-cart`
**Complexity:** Medium (~80 lines JS)
**File to EDIT:** `ninja-tools-market.html`
**Depends on:** Task 01 (`js/cart.js` and `js/loyalty.js` must exist)

---

## Goal
Wire the "Add" buttons on product cards and "Add Bundle" to the shared cart.
Re-render the `.order-rail` panel dynamically. Cart count badge in header updates live.

---

## Step 1 — Load cart scripts

Add just before `</body>`:
```html
<script src="js/cart.js"></script>
<script src="js/loyalty.js"></script>
```
Place BEFORE your inline `<script>` block.

---

## Step 2 — Add data attributes to product buttons

Each `.btn-add-sm` button inside a `.product-card` needs:

| Product (`.product-name` text) | data-id | data-name | data-price | data-emoji |
|---|---|---|---|---|
| Agave Ninja Skin | `agave-ninja` | `Agave Ninja Skin` | `38` | `🏺` |
| Curry Lacquer Hopper | `curry-hopper` | `Curry Lacquer Hopper` | `44` | `🧴` |
| Asbu Chakra Handle | `asbu-handle` | `Asbu Chakra Handle` | `68` | `🎋` |
| Fennel Bonsai Drop | `fennel-bonsai` | `Fennel Bonsai Drop` | `54` | `🌿` |

Also add to the "Add Bundle" button (`.btn-primary-hero` inside `.hero-commerce`):
```html
data-id="anbu-kit" data-name="Anbu Night Garden Kit" data-price="169" data-emoji="📦"
```

And to the collection cards' "Add" links — add a `.btn-add-coll` class and data attrs:
| Collection | data-id | data-price | data-name | data-emoji |
|---|---|---|---|---|
| Collector Capsules | `collector-capsules` | `42` | `Collector Capsules` | `💊` |
| Tropical Utility | `tropical-utility` | `56` | `Tropical Utility` | `🧰` |
| Ceremony Shell | `ceremony-shell` | `89` | `Ceremony Shell` | `🐚` |

For collection cards, add a small "Add" button inside each `.collection-card` after `.coll-price`:
```html
<button class="btn-add-coll btn-add-sm"
  data-id="collector-capsules" data-name="Collector Capsules" data-price="42" data-emoji="💊"
  style="margin-top:8px;width:100%;">+ Add</button>
```

---

## Step 3 — Wire "Add" buttons

```js
function wireAddButton(btn) {
  btn.addEventListener('click', function() {
    KonohaCart.addItem(
      btn.getAttribute('data-id'),
      btn.getAttribute('data-name'),
      parseFloat(btn.getAttribute('data-price')),
      1,
      btn.getAttribute('data-emoji') || '',
      'merch'
    );
    var orig = btn.textContent;
    btn.textContent = 'Added!';
    btn.disabled = true;
    setTimeout(function() { btn.textContent = orig; btn.disabled = false; }, 1000);
  });
}

document.querySelectorAll('.btn-add-sm, .btn-primary-hero[data-id]').forEach(wireAddButton);
```

---

## Step 4 — Cart count badge in header

```js
function updateCartBadge() {
  var btn = document.querySelector('.btn-cart');
  if (btn) btn.textContent = '🛒 Cart (' + KonohaCart.getCount() + ')';
}
KonohaCart.onChange(updateCartBadge);
updateCartBadge();
```

---

## Step 5 — `renderOrderRail()` function

The `.order-summary-card` inside `.order-rail` currently has static hardcoded items.
Replace with dynamic rendering:

```js
function renderOrderRail() {
  var card = document.querySelector('.order-summary-card');
  if (!card) return;

  // Keep: .clan-cart-label, .btn-order-now
  // Remove old static content (cart-item rows, cart-grand, cart-totals)
  card.querySelectorAll('.cart-item, .cart-grand, .cart-totals').forEach(function(el) { el.remove(); });
  var oldPlaceholder = card.querySelector('.empty-market');
  if (oldPlaceholder) oldPlaceholder.remove();

  var items = KonohaCart.getItems();
  var total = KonohaCart.getTotal();
  var label = card.querySelector('.clan-cart-label');
  var orderBtn = card.querySelector('.btn-order-now');

  // Grand total
  var grand = document.createElement('div');
  grand.className = 'cart-grand';
  grand.textContent = '$' + total;
  card.insertBefore(grand, orderBtn);

  if (items.length === 0) {
    var ph = document.createElement('div');
    ph.className = 'empty-market';
    ph.style.cssText = 'font-size:13px;color:#8E8E93;padding:8px 0;';
    ph.textContent = 'No items yet — start shopping.';
    card.insertBefore(ph, orderBtn);
  } else {
    var itemsContainer = document.createElement('div');
    itemsContainer.style.cssText = 'display:flex;flex-direction:column;gap:4px;';
    items.forEach(function(item) {
      var row = document.createElement('div');
      row.className = 'cart-item';
      row.innerHTML =
        '<div><div class="cart-item-name">' + item.name + '</div>' +
        '<div class="cart-item-sub">' + (item.category || 'item') + ' × ' + item.qty + '</div></div>' +
        '<div class="cart-item-price">$' + (item.price * item.qty) + '</div>';
      itemsContainer.appendChild(row);
    });
    card.insertBefore(itemsContainer, orderBtn);

    // Totals
    var points = KonohaLoyalty.getPoints();
    var discount = points >= 50 ? Math.round(total * 0.12) : 0;
    var totalsDiv = document.createElement('div');
    totalsDiv.className = 'cart-totals';
    totalsDiv.innerHTML =
      '<div class="cart-total-row"><span class="lbl">Subtotal</span><span class="val">$' + total + '</span></div>' +
      (discount > 0 ? '<div class="cart-total-row"><span class="lbl">Scroll discount</span><span class="val" style="color:#9BFFCB;">−$' + discount + '</span></div>' : '') +
      '<div class="cart-total-row"><span class="lbl">Clan delivery</span><span class="val">Free</span></div>';
    card.insertBefore(totalsDiv, orderBtn);
  }
}
```

---

## Step 6 — Proceed button + cart listeners

```js
KonohaCart.onChange(renderOrderRail);
renderOrderRail();

document.querySelector('.btn-order-now').addEventListener('click', function() {
  if (KonohaCart.getCount() === 0) {
    showToast('Add items to your cart first!');
    return;
  }
  window.location = 'mission-checkout.html';
});
```

(Requires `showToast` — copy toast helper from Task 02.)

---

## Constraints
- The `.order-rail` width is fixed at 286px — do not change it
- `.cart-grand` uses Anton font at 28px per existing CSS — apply by class name only
- Do NOT remove `.clan-cart-label` or `.btn-order-now` from the DOM
