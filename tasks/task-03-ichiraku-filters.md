# Task 03 — Ichiraku Counter: Category Filters + Dynamic Menu

**Branch:** `task/03-ichiraku-filters`
**Complexity:** Medium (~60 lines JS)
**File to EDIT:** `ichiraku-counter.html`
**Depends on:** nothing (pure DOM)

---

## Goal
Make the category filter chips in `.category-filters` actually filter the `.menu-card`
items in `.signature-menu-strip`. Add 2 extra menu cards to make all 5 filters
demonstrable. No JS libraries, no CSS changes.

---

## Step 1 — Add `data-category` to existing menu cards

Inside `.signature-menu-strip`, find the 3 existing `.menu-card` divs and add:
```html
<!-- Sunfire Ramen card -->
<div class="menu-card" data-category="signature-bowls">

<!-- Storm Katsu Slider card -->
<div class="menu-card" data-category="cold-plates">

<!-- Moonleaf Spritz card -->
<div class="menu-card" data-category="highball-drops">
```

---

## Step 2 — Add 2 new menu cards

Append inside `.signature-menu-strip` (after the Moonleaf Spritz card):

### Omakase Tasting card
```html
<div class="menu-card" data-category="omakase">
  <div class="menu-card-image" style="display:flex;align-items:center;justify-content:center;font-size:40px;background:linear-gradient(135deg,#0d1a2e,#1a0d2a);">🎋</div>
  <div class="menu-card-eyebrow">OMAKASE</div>
  <div class="menu-card-title">Omakase Tasting</div>
  <div class="menu-card-desc">Chef's blind selection: three courses, seasonal ingredients, surprise pairing.</div>
  <div class="menu-card-footer">
    <div class="menu-price">$45</div>
    <button class="btn-order-sm">Add</button>
  </div>
</div>
```

### Sakura Staff Roll card
```html
<div class="menu-card" data-category="staff-picks">
  <div class="menu-card-image" style="display:flex;align-items:center;justify-content:center;font-size:40px;background:linear-gradient(135deg,#2a0d1a,#1a0d0d);">🌸</div>
  <div class="menu-card-eyebrow">STAFF PICKS</div>
  <div class="menu-card-title">Sakura Staff Roll</div>
  <div class="menu-card-desc">House-smoked salmon, pickled plum, and toasted sesame on charcoal nori.</div>
  <div class="menu-card-footer">
    <div class="menu-price">$22</div>
    <button class="btn-order-sm">Add</button>
  </div>
</div>
```

---

## Step 3 — Add `data-filter` to filter chips

The `.category-filters` div has 5 `.filter-chip` divs. Add a `data-filter` attribute to each:
```html
<div class="filter-chip active" data-filter="all">Signature Bowls</div>
```
Wait — the first chip says "Signature Bowls" but should be "All" for the "all" filter.
Actually, keep the text exactly as-is. Map by chip TEXT CONTENT:
- "Signature Bowls" → `data-filter="signature-bowls"`
- "Cold Plates" → `data-filter="cold-plates"`
- "Highball Drops" → `data-filter="highball-drops"`
- "Omakase" → `data-filter="omakase"`
- "Staff Picks" → `data-filter="staff-picks"`

Also add a new first chip "All" BEFORE "Signature Bowls":
```html
<div class="filter-chip active" data-filter="all">All</div>
```
And change the existing "Signature Bowls" chip from `active` to `inactive`:
```html
<div class="filter-chip inactive" data-filter="signature-bowls">Signature Bowls</div>
```

---

## Step 4 — JavaScript (inline `<script>` at bottom of `<body>`)

```js
(function() {
  var chips = document.querySelectorAll('.category-filters .filter-chip');
  var cards = document.querySelectorAll('.signature-menu-strip .menu-card');

  chips.forEach(function(chip) {
    chip.addEventListener('click', function() {
      // Toggle active state
      chips.forEach(function(c) {
        c.classList.remove('active');
        c.classList.add('inactive');
      });
      chip.classList.remove('inactive');
      chip.classList.add('active');

      var filter = chip.getAttribute('data-filter');

      // Show/hide cards
      cards.forEach(function(card) {
        if (filter === 'all' || card.getAttribute('data-category') === filter) {
          card.style.display = '';
          card.style.opacity = '0';
          setTimeout(function() { card.style.transition = 'opacity 0.2s'; card.style.opacity = '1'; }, 10);
        } else {
          card.style.display = 'none';
        }
      });
    });
  });
})();
```

---

## Constraints
- Do NOT change any CSS class definitions
- Do NOT add any `<style>` blocks
- The `.signature-menu-strip` uses `display:flex;gap:16px` — hiding cards with `display:none` is correct
- The new cards must use the EXACT same class names as existing cards
