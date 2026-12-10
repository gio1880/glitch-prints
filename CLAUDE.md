# CLAUDE.md

Context for AI assistants (Claude, Claude Code) working on the GlitchPrints website.

## The business in one paragraph

GlitchPrints is a small custom-order shop: 3D printed and laser cut pieces made in batches
for families, schools, teams, restaurants and events. Customers get a free digital proof,
free local pickup in Flushing (Queens) or Hartsdale (Westchester), and pieces in days.
GlitchPrints is its own business. Don't mix it with any other program or brand.

## Read these before changing content

1. [docs/business.md](docs/business.md): who we sell to and how ordering works
2. [docs/pricing.md](docs/pricing.md): prices, bundles, holiday deals, what's still unpriced
3. [docs/search.md](docs/search.md): which searches each page targets
4. [docs/service-areas.md](docs/service-areas.md): where we pick up, deliver and ship
5. [docs/brand.md](docs/brand.md): colors, fonts, voice
6. [CONTRIBUTING.md](CONTRIBUTING.md): how to edit pages safely

## Rules

- **Static site, no build.** Pages are hand-maintained HTML at `<slug>/index.html`.
  Shared CSS, header and footer are copied into every page. A site-wide change means
  editing all 24 pages (and `404.html`) the same way.
- **Keep prices in sync.** A price appears on `/pricing/`, on its product page, often in
  that page's JSON-LD (`AggregateOffer`) and FAQ, and sometimes on the home page.
  Change all of them together. `docs/pricing.md` is the reference.
- **Never invent facts.** No made-up reviews, customer names, certifications, safety
  claims, awards or business registrations. Unknowns stay as "ask for a quote" or a
  marked placeholder. Photo and review spots are marked in the HTML.
- **Every page keeps its SEO basics:** unique `<title>` and meta description, canonical
  URL with trailing slash, Open Graph tags, `BreadcrumbList` and `FAQPage` JSON-LD, one
  `<h1>`. New pages also go in `sitemap.xml` and in the header or footer links.
- **Quote form:** `/contact/` posts to FormSubmit (`https://formsubmit.co/printsglitch@gmail.com`)
  with `_next` set to `https://glitchprints.com/thanks/`. Don't change the address or add
  required fields without asking.
- **This repo is public.** Don't commit customer names or contact details, prospect lists,
  costs or margins, passwords or API keys, or personal details about the owner.
- **Deploys:** GitHub Pages serves this branch from the root. Don't touch the `main`
  branch (an older Render site), `CNAME`, DNS or Pages settings unless asked.

## Confirmed by the owner (Nov 17, 2026)

Details are in the docs; the short version:

- One-person shop, selling since 2026. The About page names no one ("a NYC STEM teacher
  and maker"); the story is a hobby that turned into a shop.
- Payment: 50% deposit after the proof, the rest at pickup. Zelle, Venmo, Cash App, cash
  or a Stripe card link. The site takes no payments.
- The laser is a 40 W+ diode: **no clear acrylic**, only black, white, colored or mirror.
- New prices for ornaments, signs, NFC stands and one-off prints are in `docs/pricing.md`
  but not on the pages yet. Black Friday is capped at 25 orders, not 75.
- Delivery is $10 in Queens and Westchester only; $20 or quoted elsewhere.
- Real photos: only `PRODUCTS/` on `main`. No AI images, no Pokémon prints.
- Pending page changes are in [docs/page-todo.md](docs/page-todo.md).

## Still unconfirmed

- Exact laser model and bed size (a 40 W+ Creality, Atomstack or similar diode).
- When delivery outside Queens and Westchester is $20 and when it's quoted.
- Shipping prices.
- Photos of clickers and laser work (none yet), and a shop photo.
- Real customer reviews (none yet).
- Google Business Profile (wanted, not set up).
- Licenses for downloaded print models: check before selling or showing a design.

Print files (STL, 3MF) live in `models/` on the `main` branch, not on `website`. A local
copy is extracted to the gitignored `print-files/models/` folder.

Private notes (business registration and other personal details) live in the gitignored
`private/` folder. Never move them into tracked files.
