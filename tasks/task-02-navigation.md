# Task 02 — Cross-Page Navigation Wiring

**Branch:** `task/02-navigation`
**Complexity:** Low (~40 lines JS)
**Files to EDIT:** `konoha-home.html`, `ichiraku-counter.html`, `ninja-tools-market.html`, `mission-checkout.html`
**Depends on:** nothing

---

## Goal
Add a `<script>` block at the bottom of each `<body>` that wires up all nav items,
dock buttons, and CTA links. Do NOT rewrite any CSS or existing HTML.

---

## Toast helper (add to EVERY page)
Add this function inside each page's script block:
```js
function showToast(msg) {
  var t = document.createElement('div');
  t.textContent = msg;
  t.style.cssText = 'position:fixed;bottom:90px;left:50%;transform:translateX(-50%);' +
    'background:#FF6B00;color:#111;font-family:Inter,sans-serif;font-weight:700;' +
    'font-size:13px;padding:10px 20px;border-radius:999px;z-index:9999;' +
    'opacity:1;transition:opacity 0.4s;pointer-events:none;white-space:nowrap;';
  document.body.appendChild(t);
  setTimeout(function(){ t.style.opacity='0'; }, 1600);
  setTimeout(function(){ t.remove(); }, 2100);
}
```

---

## `konoha-home.html` wiring

Target elements by their CSS class (use `querySelector`):

| Element | Selector | Action |
|---|---|---|
| "Order delivery" button | `.btn-delivery` | `window.location = 'ichiraku-counter.html'` |
| "Open lounge menu" button | `.btn-lounge` | `window.location = 'ichiraku-counter.html'` |
| "See all" link | `.feature-link` | `window.location = 'ninja-tools-market.html'` |
| Merch "Drift →" span | `.disc-cta-link` | `window.location = 'ninja-tools-market.html'` |
| "Delivery in under 30" card | `.quick-card.cyan-border` | `window.location = 'ichiraku-counter.html'` |
| "After-hours booth rituals" card | `.quick-card.pink-border` | `window.location = 'ichiraku-counter.html'` |

Bottom dock nav items (there are 4 `.nav-item` divs; match by label text in `.nav-label`):
- "Home" → noop (already active)
- "Delivery" → `window.location = 'ichiraku-counter.html'`
- "Lounge" → `window.location = 'ichiraku-counter.html'`
- "Merch" → `window.location = 'ninja-tools-market.html'`

Add cursor:pointer to all dock items via `el.style.cursor = 'pointer'`.

---

## `ichiraku-counter.html` wiring

Top nav chips (`.nav-chip` divs — match by text content):
- "Counter" → noop (already active)
- "Lounge" → `showToast('Lounge menu coming soon')`
- "Reservations" → open the reservation modal: `document.getElementById('reservation-modal').style.display = 'flex'`
  (Note: the modal is added in Task 05. Guard this with: `var m = document.getElementById('reservation-modal'); if(m) m.style.display='flex';`)
- "Chef Drops" → `window.location = 'ninja-tools-market.html'`

Other elements:
- `.btn-reserve` "Reserve Lounge Booth" → same as Reservations chip above
- `.btn-view` "View lounge →" → `window.location = 'ninja-tools-market.html'`
- `.brand-seal` (orange circle logo) → `window.location = 'index.html'`; add `cursor:pointer`

---

## `ninja-tools-market.html` wiring

Sidebar nav items (`.nav-item` divs — match by text in the `<span>` child):
- "Market Hall" → noop (already active)
- "Clan Drops" → `showToast('Clan Drops coming soon')`
- "Hydration Gear" → `showToast('Hydration Gear coming soon')`
- "Night Garden Sets" → `showToast('Night Garden Sets coming soon')`
- "Rewards & Scrolls" → `showToast('Rewards coming soon')`

Other elements:
- `.btn-order-now` "Proceed to Shrine Delivery →" → `window.location = 'mission-checkout.html'`
  (Note: Task 07 will replace this click. Guard: only add if not already handled)
- `.brand-title` (the "NINJA TOOLS MARKET" div) → `window.location = 'index.html'`; cursor:pointer

---

## `mission-checkout.html` wiring

Bottom dock items (`.dock-item` divs — match by `.dock-label` text):
- "Home" → `window.location = 'konoha-home.html'`
- "Counter" → `window.location = 'ichiraku-counter.html'`
- "Track" → noop (already active)
- "Market" → `window.location = 'ninja-tools-market.html'`
- "Profile" → `showToast('Profile coming soon')`

Add `cursor:pointer` to all dock items.

---

## Implementation notes
- Use `document.querySelectorAll` + loop OR individual `querySelector` — your choice
- To match nav items by text: `el.querySelector('.nav-label').textContent.trim() === 'Home'`
- All `window.location` assignments should be bare relative paths (e.g. `'ichiraku-counter.html'`)
- Place the entire script in ONE `<script>` block just before `</body>` in each file
