# Service areas

## Pickup (free)

- **Flushing, Queens**
- **Hartsdale, Westchester**

Pickups are on **weekday evenings and weekends** (confirmed Nov 17, 2026). The exact
time and spot are set by message when an order is ready. Don't publish a street address
on the site.

## Local delivery

Confirmed Nov 17, 2026:

| Area | Delivery fee |
| --- | --- |
| Queens | $10 |
| Westchester County | $10 |
| Brooklyn, Manhattan, the Bronx, Staten Island | $20 or quoted |
| Long Island | $20 or quoted |
| Northern New Jersey | $20 or quoted |

The pages still say "$10 local delivery" across NYC, Westchester, Long Island and northern
New Jersey. That's out of date; see [page-todo.md](page-todo.md).
When to charge $20 and when to quote isn't fixed yet, so the pages should say
"$20 or quoted" for areas outside Queens and Westchester.

## Shipping

Anywhere in the US, quoted per order.

## Where this appears on the site

- `LocalBusiness` JSON-LD `areaServed` on every page
- Home page "Where we deliver" section
- `/3d-printing-queens/` and `/3d-printing-westchester/` area pages
- FAQ answers about location and delivery

Keep all of them consistent when an area changes.
