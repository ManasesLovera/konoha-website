# Konoha Food & Drinks — Feature Implementation Plan

## Context

5 beautifully designed HTML files (zero JS). Every button, filter, nav, and cart is decorative only.
Goal: wire up all UI surfaces with working functionality. Vanilla JS only — no frameworks, no bundler.
State persists in `localStorage`.

## Tech constraints
- No npm, no bundler, no external libraries
- Inline `<script>` tags or `<script src="js/...">` only
- Do NOT rewrite or rename any existing CSS class
- Do NOT change the visual design in any way

## File Map
| File | Type | Viewport |
|---|---|---|
| `index.html` | Hub/selector | Any |
| `ichiraku-counter.html` | Restaurant counter | Desktop 1440px |
| `ninja-tools-market.html` | Merch marketplace | Desktop 1440px |
| `mission-checkout.html` | Delivery tracker | Mobile 430px |
| `konoha-home.html` | Mobile home | Mobile 430px |

## Shared localStorage schemas
```
konoha-cart   → [{ id, name, price, qty, emoji, category }]
konoha-loyalty → { points: N }
```

## Tasks & Worktrees

| # | Task | Branch | Complexity | File |
|---|---|---|---|---|
| 1 | Cart + Loyalty module | `task/01-cart-module` | Low | `tasks/task-01-cart-module.md` |
| 2 | Navigation wiring | `task/02-navigation` | Low | `tasks/task-02-navigation.md` |
| 3 | Ichiraku: Category filters | `task/03-ichiraku-filters` | Medium | `tasks/task-03-ichiraku-filters.md` |
| 4 | Ichiraku: Live cart & order summary | `task/04-ichiraku-cart` | Medium-High | `tasks/task-04-ichiraku-cart.md` |
| 5 | Ichiraku: Reservation modal | `task/05-reservation-modal` | Low-Medium | `tasks/task-05-reservation-modal.md` |
| 6 | Market: Search, filters & sort | `task/06-market-filters` | Medium | `tasks/task-06-market-filters.md` |
| 7 | Market: Cart integration | `task/07-market-cart` | Medium | `tasks/task-07-market-cart.md` |
| 8 | Mission checkout: Delivery animation | `task/08-mission-tracking` | Medium-High | `tasks/task-08-mission-tracking.md` |
| 9 | Konoha home: Full interactivity | `task/09-home-interactivity` | Low-Medium | `tasks/task-09-home-interactivity.md` |

## Implementation order (dependency graph)
```
Batch A: Task 1  (no deps — foundational module)
Batch B: Tasks 2, 3, 5, 6  (no cart dep — can run in parallel after A)
Batch C: Tasks 4, 7, 8, 9  (require js/cart.js from Task 1)
```

## Golden-path verification
1. `konoha-home.html` → "Order delivery" → `ichiraku-counter.html` → filter "Highball Drops" → Add Moonleaf Spritz → summary updates → Confirm Order → cart clears, chakra points earned
2. `ninja-tools-market.html` → search "agave" → 1 result → Add → Cart (1) → Proceed → `mission-checkout.html` → items visible
3. `mission-checkout.html` → ETA ticks, rider moves, steps advance → ORDER NOW → points earned, cart cleared
4. `ichiraku-counter.html` → Reserve Lounge Booth → modal opens → fill form → Confirm → toast shows date/time
