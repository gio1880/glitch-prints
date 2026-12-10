# Prices and offers

These are the public prices shown on `/pricing/` as of Nov 17, 2026, plus the prices the
owner set on Nov 17, 2026 that aren't on the pages yet (marked **new**). Prices are per
piece at 10 / 25 / 50 pieces unless noted.

The owner confirmed the clicker prices below on Nov 17, 2026. The button-count prices in
`clicker-pricing.js` on the `store-stripe-july` branch are retired; don't bring them back.

## Party and school items

| Item | Price | Made with | Ready in |
| --- | --- | --- | --- |
| Name fidget clicker keychain | $5 / $4 / $3.50 | 3D printer | 4 to 7 days |
| Wood name keychain | $4 / $3 / $2.50 | Laser | 2 to 4 days |
| Wood place cards or favor tags | $3 / $2.50 / $2 | Laser | 2 to 4 days |
| Acrylic cake topper | $25 flat, design included | Laser | 2 to 4 days |
| Team or camp medal with ribbon | $7 / $6 / $5 | 3D printer | 4 to 7 days |

## Restaurant and business items

| Item | Price | Made with | Ready in |
| --- | --- | --- | --- |
| Freestanding wood table numbers | $5 / $4 / $3.50 | Laser | 2 to 4 days |
| Black or white acrylic QR code table stand with logo | $12 / $10 / $8 | Laser | 3 to 5 days |
| NFC tap-to-review Google review stand with logo (**new**) | $35 each, $30 each at 5 or more | Laser | 3 to 5 days |
| Acrylic sign, small, up to 8 x 10 in (**new**) | $35 | Laser | 2 to 4 days |
| Acrylic sign, medium, up to 12 x 18 in (**new**) | $65 | Laser | 2 to 4 days |
| Engraved logo coasters (1/4 in wood) | $5 / $4 / $3 | Laser | 2 to 4 days |
| Wood menu or card holder | $6 / $5 / $4 | Laser | 2 to 4 days |

Acrylic is always black, white, colored or mirror. The laser can't cut clear acrylic (see
[business.md](business.md)). Signs bigger than 12 x 18 in are quoted.

## Christmas ornaments (**new**)

| Item | Price | Ready in |
| --- | --- | --- |
| Personalized ornament with a name (3D printed or laser cut wood) | $8 / $6 / $5 each at 10 / 25 / 50; a single ornament $12 | Laser 2 to 4 days, 3D printed 4 to 7 days |

Single ornaments at $12 are an exception to the 10-piece minimum.

## One-off prints and replacement parts (**new**)

From the customer's own file: **$15 minimum**, then quoted by size and print time. No
10-piece minimum.

## Custom toys

| Item | Price | Ready in |
| --- | --- | --- |
| Flexi dragon or animal favors | 10 for $25, 25 for $50, 50 for $90; add a name for $0.50 each | 4 to 7 days |
| Custom favor toy in your theme | $25 design, then $3 each at 25 or $2.50 each at 50 | 5 to 8 days |
| Toy or figure from a kid's drawing (about 4 in) | $59, extra copies $15 | 7 to 10 days |

## Bundles

| Bundle | What's in it | Price |
| --- | --- | --- |
| Birthday party pack | 12 named clickers or flexi favors plus a cake topper | $69 |
| Class pack | 25 named clickers or flexi favors with wood name tags | $95 |
| Big class pack | 50 named clickers or flexi favors with wood name tags | $175 |
| Team pack | A medal and a name keychain per player, 10 minimum | $10 per player |
| Restaurant starter | 20 table numbers and 10 QR stands with logo, setup included | $179 |
| Restaurant plus | The starter plus 50 logo coasters | $299 |

## Order rules

- Minimum 10 pieces, except cake toppers, toys from a drawing, single ornaments, signs,
  review stands and one-off prints.
- Payment: 50% deposit once the proof is approved, the rest at pickup or delivery.
  Zelle, Venmo, Cash App, cash at pickup, or card by Stripe invoice or payment link.
- Names, ages and table numbers are free to customize.
- Custom logo or new design: $25 one-time setup, reused free on reorders.
- Rush under 3 days: add 25%.
- Reorders of the same design: 10% off.
- Pickup free in Flushing and Hartsdale; delivery $10 in Queens and Westchester, $20 or
  quoted elsewhere; shipping quoted. See [service-areas.md](service-areas.md).

## Holiday 2026

- **Christmas name clickers** (tree, snowman, ornament, gingerbread, candy cane):
  3-pack $12, 6-pack $21, class or team 25-pack with wood gift tags $95.
- **Black Friday, Nov 27 to 29:** buy 25 clickers, get 5 free (30 for $100), and free
  wood gift tags on clicker orders of 10 or more. **Capped at 25 orders** (lowered from
  75 on Nov 17, 2026). Capacity check: at 50 to 150 clickers a week, Nov 27 to Dec 14
  allows roughly 125 to 375 clickers, and 25 full 30-clicker orders would be 750. The
  owner chose to keep 25 and expects most orders to be smaller. If orders run large,
  close the deal early.
- **Cyber Monday, Nov 30:** free logo setup on restaurant or team orders of 25 or more,
  and 15% off laser items.
- **Order-by dates:** 3D printed items by Dec 14, laser items by Dec 16, for pickup by
  Dec 22. Shipped orders by Dec 9.

After the season, remove or update the holiday sections on `/pricing/`,
`/christmas-ornaments-gifts/` and the home page.

## Not priced yet (quoted per job)

- Acrylic signs bigger than 12 x 18 in
- Shipping

Ornaments, small and medium signs, NFC review stands and the one-off minimum were priced
on Nov 17, 2026 (marked **new** above) but aren't on the pages yet. Add them to `/pricing/`
and the matching product pages using the checklist below.

## Checklist when a price changes

1. `/pricing/` table
2. The product's own page (body text, price table, FAQ answers)
3. That page's JSON-LD (`AggregateOffer` low and high price, FAQ answer text)
4. Home page bundles and chips, if the item appears there
5. This file
