# Task 06 — Ninja Tools Market: Search, Filters & Sort

**Branch:** `task/06-market-filters`
**Complexity:** Medium (~100 lines JS)
**File to EDIT:** `ninja-tools-market.html`
**Depends on:** nothing (pure DOM)

---

## Goal
Make the search bar, category filter chips, faction/clan chips, and sort control
work together to filter and sort the product grid in real time.

---

## Step 1 — Add `data-*` attributes to product cards

There are 4 `.product-card` divs inside `.product-grid`. Add these attributes:

| Product name (in `.product-name`) | data-category | data-clan | data-price | data-date |
|---|---|---|---|---|
| Agave Ninja Skin | `collector` | `leaf-core` | `38` | `2` |
| Curry Lacquer Hopper | `tactical` | `anbu-black` | `44` | `1` |
| Asbu Chakra Handle | `collector` | `leaf-core` | `68` | `4` |
| Fennel Bonsai Drop | `ceremonial` | `mist-wave` | `54` | `3` |

Also add `data-category` to the 3 `.collection-card` divs in `.collection-rails`:
| Collection title (in `.coll-title`) | data-category |
|---|---|
| Collector Capsules | `collector` |
| Tropical Utility | `tactical` |
| Ceremony Shell | `ceremonial` |

---

## Step 2 — Add `data-filter` to browse filter chips

The `.browse-controls` div has 5 `.filter-chip` divs. Add `data-filter`:
- "All Items" → `data-filter="all"`
- "Collector" → `data-filter="collector"`
- "Tactical" → `data-filter="tactical"`
- "Ceremonial" → `data-filter="ceremonial"`
- "Teas & Tinctures" → `data-filter="teas-tinctures"`

---

## Step 3 — Add `data-clan` to clan chips

The `.faction-filters` div has 4 `.clan-chip` divs. Add `data-clan`:
- "Leaf Core" → `data-clan="leaf-core"`
- "Anbu Black" → `data-clan="anbu-black"`
- "Mist Wave" → `data-clan="mist-wave"`
- "Sunset Ramen" → `data-clan="sunset-ramen"`

---

## Step 4 — JavaScript (inline `<script>` at bottom of `<body>`)

```js
(function() {
  var currentFilter = 'all';
  var currentSort = 'newest';
  var sortLabels = ['Newest ▾', 'Price Low ▾', 'Price High ▾'];
  var sortValues = ['newest', 'price-asc', 'price-desc'];
  var sortIndex = 0;
  var searchDebounce = null;

  function getActiveClanSlugs() {
    var active = [];
    document.querySelectorAll('.clan-chip.on').forEach(function(c) {
      active.push(c.getAttribute('data-clan'));
    });
    return active;
  }

  function filterAndRender() {
    var search = document.querySelector('.search-shell input').value.toLowerCase().trim();
    var activeClanSlugs = getActiveClanSlugs();

    // Filter product cards
    var productCards = Array.from(document.querySelectorAll('.product-card'));
    productCards.forEach(function(card) {
      var cat = card.getAttribute('data-category') || '';
      var clan = card.getAttribute('data-clan') || '';
      var name = (card.querySelector('.product-name') || {}).textContent || '';
      var desc = (card.querySelector('.product-desc') || {}).textContent || '';
      var text = (name + ' ' + desc).toLowerCase();

      var catMatch = currentFilter === 'all' || cat === currentFilter;
      var clanMatch = activeClanSlugs.length === 0 || activeClanSlugs.indexOf(clan) !== -1;
      var searchMatch = search === '' || text.indexOf(search) !== -1;

      card.style.display = (catMatch && clanMatch && searchMatch) ? '' : 'none';
    });

    // Filter collection cards
    document.querySelectorAll('.collection-card').forEach(function(card) {
      var cat = card.getAttribute('data-category') || '';
      var match = currentFilter === 'all' || cat === currentFilter;
      card.style.display = match ? '' : 'none';
    });

    // Sort visible product cards
    var productGrid = document.querySelector('.product-grid');
    var rows = Array.from(productGrid.querySelectorAll('.product-row'));
    // Flatten all visible cards into a single sortable array
    var allCards = Array.from(productGrid.querySelectorAll('.product-card'));
    allCards.sort(function(a, b) {
      var pa = parseFloat(a.getAttribute('data-price') || 0);
      var pb = parseFloat(b.getAttribute('data-price') || 0);
      var da = parseInt(a.getAttribute('data-date') || 0, 10);
      var db = parseInt(b.getAttribute('data-date') || 0, 10);
      if (currentSort === 'price-asc') return pa - pb;
      if (currentSort === 'price-desc') return pb - pa;
      return db - da; // newest = higher date number first
    });
    // Re-append in sorted order (they already live inside .product-row divs,
    // just move them — the row containers stay empty/reused)
    var rowContainers = productGrid.querySelectorAll('.product-row');
    var cardsPerRow = 2;
    allCards.forEach(function(card, i) {
      var rowIdx = Math.floor(i / cardsPerRow);
      if (rowContainers[rowIdx]) rowContainers[rowIdx].appendChild(card);
    });
  }

  // Filter chip clicks
  document.querySelectorAll('.browse-controls .filter-chip').forEach(function(chip) {
    chip.addEventListener('click', function() {
      document.querySelectorAll('.browse-controls .filter-chip').forEach(function(c) {
        c.classList.remove('active'); c.classList.add('inactive');
      });
      chip.classList.remove('inactive'); chip.classList.add('active');
      currentFilter = chip.getAttribute('data-filter');
      filterAndRender();
    });
  });

  // Clan chip toggle
  document.querySelectorAll('.clan-chip').forEach(function(chip) {
    chip.addEventListener('click', function() {
      if (chip.classList.contains('on')) {
        chip.classList.remove('on'); chip.classList.add('off');
      } else {
        chip.classList.remove('off'); chip.classList.add('on');
      }
      filterAndRender();
    });
  });

  // Search input (debounced 300ms)
  document.querySelector('.search-shell input').addEventListener('input', function() {
    clearTimeout(searchDebounce);
    searchDebounce = setTimeout(filterAndRender, 300);
  });

  // Sort cycling
  document.querySelector('.sort-by').addEventListener('click', function() {
    sortIndex = (sortIndex + 1) % sortValues.length;
    currentSort = sortValues[sortIndex];
    document.querySelector('.sort-by').textContent = 'Sort: ' + sortLabels[sortIndex];
    filterAndRender();
  });

  // Init
  filterAndRender();
})();
```

---

## Constraints
- `.product-row` divs (there are 2) are containers — do NOT remove them
- Products sort by moving their DOM nodes between `.product-row` containers
- When all products in a row are hidden, the empty `.product-row` is fine (zero height due to flex)
- Do NOT change any CSS class definitions
