# Page to-do (from the Nov 17, 2026 owner interview)

The docs were updated on Nov 17, 2026, but these pages weren't. Do these before going
live (target: before Black Friday, Nov 27). Follow the price checklist in
[pricing.md](pricing.md): page body, price table, FAQ, JSON-LD `AggregateOffer` and FAQ
text, home page, all together.

## Must fix before launch

1. **Clear acrylic → opaque acrylic.** The laser can't cut clear acrylic. Reword to
   "black, white, colored or mirror acrylic", including photo-box captions and alt text,
   FAQ answers and JSON-LD, on:
   `custom-acrylic-signs`, `custom-cake-toppers`, `qr-code-table-stands`,
   `laser-engraving-service`, `christmas-ornaments-gifts`, `birthday-party-favors`,
   `restaurant-table-numbers`, `3d-printing-queens`, `about`.
2. **Black Friday cap 75 → 25 orders** on `pricing`, `custom-clicker-keychains` and
   `christmas-ornaments-gifts`.
3. **Delivery fees.** $10 in Queens and Westchester only; other NYC boroughs, Long Island
   and northern NJ are "$20 or quoted". About 21 pages say "$10 local delivery" for the
   whole area (home "Where we deliver" and FAQ, area pages, product page FAQs, footer
   or `areaServed` text). Also the `/contact/` pickup dropdown option "Local delivery
   ($10)": rename it, for example "Local delivery ($10 Queens/Westchester)". It's an
   option label, not a new required field.
4. **New prices** (see [pricing.md](pricing.md)):
   - Ornaments $8 / $6 / $5, single $12: `christmas-ornaments-gifts`, `pricing`, home
     holiday section if it mentions ornaments.
   - NFC review stands $35, $30 at 5 or more: `google-review-stands`, `pricing`.
   - Acrylic signs $35 small (up to 8 x 10 in), $65 medium (up to 12 x 18 in):
     `custom-acrylic-signs`, `pricing`.
   - One-off prints $15 minimum: `3d-printing-service`, `pricing`.
   - Update the "Not listed? quoted per job" box on `pricing` and the "ask for a quote"
     lines on those pages.
   - Update the minimum-order rule wherever it's listed (home FAQ, `pricing`, `faq`).

## Should fix

5. **Payment and deposit.** Add "50% deposit after you approve the proof, the rest at
   pickup. Zelle, Venmo, Cash App, cash or card" to `faq`, the "How ordering works"
   steps on the home page, and `contact`.
6. **Pickup times.** "Weekday evenings and weekends, arranged by message" in the home
   and `faq` location answers and the two area pages.
7. **About page.** Replace the "Founder bio to confirm" draft with the hobby-to-shop
   story, no name ("a NYC STEM teacher and maker"). Update "The shop" list: five Bambu
   Lab A1s, a P1S, an Anycubic Kobra, a 40 W diode laser; PLA (silk, glow), PETG, TPU,
   birch plywood, opaque acrylic. Drop "cast acrylic".
8. **Social links.** Add Instagram and TikTok @glitchprints to the footer on all 25
   pages and `sameAs` in the `LocalBusiness` JSON-LD.

## Later

9. **Photos.** Add the `PRODUCTS/` photos from `main` (resized to about 1200 px, in
   `assets/`) to the flexi favor, birthday and drawing-to-toy pages once each design's
   license is confirmed. Skip `small charmander.png` and the AI images. Clicker and
   laser photos come after the owner shoots samples.
10. **Google Business Profile** after launch (service-area business, no address), then
    link it from the review placeholders.
