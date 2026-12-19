---
name: storefront-design
description: >-
  Visual design for this MagicStore storefront: brand tokens from the shop's branding, a design
  direction per merchant, commerce page patterns (product card, collection, product page, cart,
  checkout, account), and a pre-flight check. Load it before any work that changes how the
  storefront looks: a new design, a redesign, restyling a page or a home section, a new component.
  It drives the other design skills (`frontend-design`, `design-taste-frontend`, `ui-ux-pro-max`,
  `impeccable`) and overrides them wherever they disagree.
---

# Storefront design

The storefront renders one merchant's shop from the MagicStore API. Its design must look like that
merchant's own store, not like a template and not like an AI landing page. The data is real and the
server owns it: prices, stock, discounts, images, reviews. Design never invents or recomputes any of
it.

The design skills work together (all in `.claude/skills/`):

- **This skill** decides what a store needs and what is off limits.
- **`design-taste-frontend`** supplies taste: the design read, the three dials, the anti-slop
  rules (its Sections 0, 1, 4, 9). Load it too.
- **`frontend-design`** (Anthropic) sets the direction: the subject's own vernacular, one bold
  idea, a deliberate type pairing, the two-pass plan → review → build. Load it with the taste skill
  for a new design or a redesign.
- **`ui-ux-pro-max`** (in the `magicstore-storefront` plugin only; skip it when absent) is a
  lookup: styles, font pairings and UX rules by product category (`scripts/search.py "<category>"
--domain style|typography|ux`). Its palettes never become brand colors (Section 2).
- **`impeccable`** (in the plugin only) is the judge: its `critique` scores the home, a
  collection and a product in `storefront-verify`'s quality gate, which a design must pass. Without
  the plugin the gate runs on its own rubric and says so. It never changes the flows of the cart,
  checkout or account.
- **`storefront-copy`**: every buyer-facing word (headings, buttons, empty states, SEO fallbacks),
  in ru, uz and en, finished with `humanizer`.
- **`web-interface-guidelines`**: keyboard, focus, forms, touch targets. Apply it to every
  interactive part (options, cart, checkout, account).
- **`vercel-react-best-practices`**: keep the design fast; server components stay server
  components, no client JS for what CSS can do.
- **`storefront-verify`**: run last. Screenshots of every page type at 390 and 1280px, checked
  against the pre-flight below.

When they disagree, **this skill wins**. The overrides are listed in [Overrides](#overrides).

## 1. Read the shop before designing

Design from the merchant's data, not from a guess. Read, through `lib/api.ts`:

| What                                                  | Why                                                                                         |
| ----------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `api.shop()`: `name`, `description`, `branding`       | Identity: logo, favicon, colors, theme                                                      |
| `api.home()`: the sections in the merchant's order    | On a merchant-managed home, what it must hold. A custom home may skip it (`PAGES.md`, Home) |
| `api.collectionsIndex()`, a few `api.productsIndex()` | Category, price range, how many products, how good the photos are                           |

`shop.branding`:

- `logo`, `favicon`: `Image | null`. With a logo, the header shows it (via `<Image>`), not the
  shop name in bold text. Without one, set the name as a wordmark in the display face.
- `colors.main`, `navbarBackground`, `navbarText`, `buttonText`, `labelBackground`, `labelText`:
  each a CSS color **or `null`**. `main` is the accent.
- `theme`: a free-form name from the merchant's admin. Treat it as a hint, not an enum.

Then write the design read from `design-taste-frontend` Section 0.B, in store terms:

> Reading this as: a _category_ store for _audience_, with a _vibe_ language, accent from
> `branding.colors.main`, leaning toward _type pairing + density_.

Category and audience come from the catalog (products, collections, price range), not from the
shop name. A kids' store, a hardware store and a jewellery store must not come out looking alike.

## 2. Brand tokens: from the API, at runtime

The merchant changes colors in the admin, and `SHOP_UPDATED` revalidates the shop. So:

- **Never hard-code the merchant's colors** into CSS. The starter does this already:
  `app/layout.tsx` puts `brandStyle(shop.branding)` (`lib/brand.ts`) on `<html style>`, and
  `app/styles/tokens.css` declares every token with the design's own fallback, used when a color is
  `null`. Keep that wiring; restyle through the tokens.
- Tokens: `--accent` / `--on-accent` (`colors.main` / `buttonText`), `--nav-bg` / `--nav-fg`
  (header), `--label-bg` / `--label-fg` (badges: "New", "Sale", "Pre-order"); the accent as text on
  the page is `--accent-text`, never `--accent` (a pale accent fails on white).
- One accent, used the same way on every page (the taste skill's Color Consistency Lock).
- A text color the merchant didn't set is picked by contrast (`readableTextOn`), never assumed
  white. Only hex colors are accepted: anything else is dropped, never written into the style.
- A pair the merchant did set is theirs, even when its contrast is low; point it out to the owner
  rather than overriding it.
- Merchant colors are unknown at design time, so check contrast with a light, a dark and a
  saturated accent, not only the one shop you are looking at.
- Everything else (neutrals, radius, spacing, type scale, shadows) belongs to the design. The
  token table, theme settings, CSS layers and the UI primitives in `components/ui/` are in
  `DESIGN.md`: read it and build from them instead of restating values or writing one-off
  components.

## 3. Page patterns

Every page handles its empty, error and not-found states (see `PAGES.md`). The patterns below are
about how pages look.

**Header.** Logo or wordmark, top collections, search, account, cart with a live count. One line at
desktop (the starter: a catalog button with a mega menu and a category bar from 1280px). On mobile:
logo, search, cart visible; the rest in a menu and the bottom tab bar
(`components/navigation/tab-bar.tsx`). Sticky is fine; the header stays at most 64px high on
mobile. Breakpoints are the tokens' contract: 768px and 1280px (`DESIGN.md`).

**Product card** (`components/product-card.tsx`, laid out by `components/product-grid.tsx`). Image with a fixed aspect ratio (no layout
shift), title (at most 2 lines), price via `<Money>`, `compareAtPrice` struck through when present.
Badges come only from data: `isNew`, a `compareAtPrice` above `price`, `preOrder`,
`availableForSale: false`. At most two badges. `rating` only when present, with its real value.
The whole card is one link; a quick-add button, if any, is a separate control.

**Collection.** Title, product count, then the grid straight away: no hero blocks pushing products
below the fold. Grid: 2 columns on mobile, 3 to 5 on desktop depending on density. Sorting and
filters sit above the grid; pagination via `<Pagination>`.

**Product page** (`app/products/[handle]`, `components/product/`). Gallery left, buy box right
on desktop; on mobile gallery, then title, price, options, add to cart. Price and add to cart are
visible without scrolling on a 390×844 screen. Options: sold-out values stay visible but disabled
(`isOptionValueAvailable`), never hidden. Stock text comes from `quantityAvailable`; do not add
urgency the API didn't send. Attributes (SKU, weight, vendor, option values) are allowed and
wanted: set them as a clean definition list.

**Cart.** Lines with a thumbnail (`<Image width={64} height={64}>`), quantity stepper, remove, line
total from the cart. Subtotal and checkout button visible without scrolling. The empty cart links
back to the catalog.

**Checkout.** Conventional and calm: one column of cards on a phone (contact, delivery, payment,
note, terms) with the pay bar at the bottom, the order panel beside them from tablet width. Clear
labels above the fields, visible errors next to the field (`error.detail`), lines and totals only
from `checkout.cost`. Restyle the blocks in `app/styles/checkout.css` and the components in
`components/checkout/` and `components/address/`, never the flow (`useCheckout`). No animation, no
decorative imagery, no experimental layout, no invented trust claims (delivery times, return
days). Trust beats taste here.

**Account, search, content pages, blog.** Same tokens, quiet layout; an article reads in one
narrow column with the cover at a fixed ratio. Search results reuse the product
card.

**Home** (`app/page.tsx`). The one place for a strong visual idea, and the page a design may
rebuild from scratch: `GET /home` is optional (`PAGES.md`, Home). On a **merchant-managed** home,
each section type keeps its renderer in `components/sections/`, restyled, in the merchant's order.
On a **custom** home, compose the layout the design needs from catalog, collection, review and
content data; merchant sections (banners, stories) may be pulled in as hero imagery where the
design wants them. Either way every block shows real API data, and an empty read renders nothing.

## 4. Telegram Mini App

The same app runs inside Telegram's in-app browser. Design mobile-first for a 360–430px viewport:
tap targets at least 44px, no hover-only controls, no information that only appears on hover,
`env(safe-area-inset-*)` padding on fixed bars. `min-height: 100dvh`, never `100vh`.

## 5. Stack

Keep the starter's approach: plain CSS with custom properties, one file per layer in
`app/styles/` (`DESIGN.md`), no UI framework. Add Tailwind v4 or Motion only when the owner of this
storefront asks for it. If you add Motion, use it only in `'use client'` leaf components on the home
page and content pages. Fonts via `next/font`. Before importing any package, check `package.json`
(taste skill Section 3.F).

## 6. References: given and researched

A design starts from what the best stores of the category already do, not from a blank page. There
are two kinds of reference:

- **Given**: a site or screenshots the merchant points at ("like this"), often their current site.
  It is the target: the result should come close to it.
- **Researched**: strong stores of the same category you find yourself. They are a source of ideas,
  never a target: the result must not look like any one of them.

Without a given reference, research 4–6 sites. With one, research 2–3 more for breadth.

### 6.1 Research

1. **Know what to look for**, from the design read (Section 1): category, audience, price level,
   region. Write the queries in the languages the buyers search in (ru, uz, en).
2. **Find candidates** with web search: half category leaders anywhere ("best <category> online
   store design", "<category> brand ecommerce site"), half the region's own stores ("<категория>
   интернет-магазин Ташкент", "<категория> интернет-магазин"). Keep only single-brand or
   single-shop storefronts that are live; skip marketplaces and aggregators (Uzum, Wildberries,
   Ozon, Amazon), template demo pages, sites that need a login and sites that refuse automated
   browsers. Never this merchant's direct local competitor as the main source of a motif.
3. **Capture each**: home and one product page at 390×844 and 1280×800, full page, into
   `.screenshots/research/<site>-<page>-<width>.png` (`storefront-verify` §3 says how). Open each
   one and look at it. A site that fails to load is replaced, not retried.
4. **Read across them** and write the research read into `DESIGN.md`, under the design read:

   | Site | Section order | Type | Density | Signature motif | Product card |
   | ---- | ------------- | ---- | ------- | --------------- | ------------ |

   Then three lines: **Category standard** (what most of them do: buyers expect it), **Ideas for
   this shop** (at most three, each from a different site, each mapped to a kit section or a new
   theme section), **Not for this shop** (what does not fit its data, audience or these rules).

No web search or browser tool in this session: say so once and design from Sections 1–5 and the
given reference alone.

### 6.2 A given reference

Capture it the same way into `.screenshots/ref-<page>-<width>.png`, then write the reference read:

> Reference: _url or files_. Taking: _section order and rhythm_, _type character_ (serif or grotesk
> display, weights, case, spacing), _density and whitespace_, _radius, card style, image treatment_,
> _one signature motif_. Leaving: _what does not fit this shop or these rules_.

### 6.3 Take ideas, never identity

Both kinds follow the same line:

| Take                                                                                         | Never take                                                                                                                                                                                   |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| The order and rhythm of the home, mapped to the section kit (`DESIGN.md`) and theme sections | Its colors written into code: the accent stays `shop.branding` (Section 2). If it is the merchant's own site and its colors differ from `branding`, say so in the report: the admin fixes it |
| Type character: a serif or grotesk display face, weights, letter-spacing, case               | Its font files, unless the font is free and covers Cyrillic and Uzbek Latin (Overrides)                                                                                                      |
| Density, whitespace, corner radius, card style, image ratio                                  | Its images, logos, illustrations, brand name, slogans or text                                                                                                                                |
| One signature motif: a dark band, an oversized wordmark, numbered steps                      | A copy of another company's site: the result must read as this merchant's store                                                                                                              |
| How its product card, header and catalog button work                                         | Claims it makes that this shop's data does not back: "original only", delivery promises, ratings                                                                                             |

From researched sites take patterns, never a page: no layout copied section for section, no
markup, CSS or code read from them. The research read names where each idea came from, so anyone
can check that the result is this merchant's own store.

## Overrides

Where `design-taste-frontend`, `frontend-design`, `ui-ux-pro-max` or `impeccable` say otherwise, this is
what applies here:

| Design skill                                            | In this storefront                                                                                                                                                                                                                 |
| ------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 4.8: generate images, use Picsum, stock photos          | **Never** for products, collections, banners or stories: those images come from the API only. A missing image renders `<Image fallback>`. Generated imagery only for decoration the merchant has no data for, and only when asked. |
| 4.8 / 9.F: logo walls, "Trusted by", testimonials       | Only real data: `api.reviewsSite()` / the store-reviews section, the shop's own logo. No invented brands, customers, ratings or review counts.                                                                                     |
| 9.D: invent realistic content                           | Never. Real product titles, prices and copy only. Placeholder copy in a shipped page is a bug.                                                                                                                                     |
| 4.6 / 13: forms and multi-step flows out of scope       | Cart, checkout and account follow Section 3 here: conventional, accessible, no creative layout.                                                                                                                                    |
| 4.9 / 9.F: spec sheets banned                           | Product attributes are allowed, as a definition list without a border on every row.                                                                                                                                                |
| 5: sticky-stack, horizontal pan, GSAP                   | Home and content pages only. Never on collection, product, cart or checkout pages.                                                                                                                                                 |
| 6.C / 8: dark mode mandatory                            | One theme per store, chosen from `branding` (Theme Lock still holds). Add a dark variant only if the brand colors pass contrast in it.                                                                                             |
| 3.A: Tailwind v4 + Motion by default                    | Section 5 here.                                                                                                                                                                                                                    |
| 12: block library files                                 | Ignore it: this storefront's blocks are its section kit (`DESIGN.md`, Section kit) and theme sections.                                                                                                                             |
| Urgency: countdowns, "only N left", "X people viewing"  | Only from data: the deal-of-day and flash-sale sections' end dates, `quantityAvailable`. Never invented.                                                                                                                           |
| `frontend-design`: 4–6 hex palette in the design plan   | The plan names neutrals and surfaces only. The accent is `branding.colors.main` at runtime (Section 2); the plan says how it is used, not which color it is.                                                                       |
| `frontend-design`: placeholder copy when none is given  | Never. Real data from the API; buyer-facing words follow `storefront-copy`.                                                                                                                                                        |
| `ui-ux-pro-max`: product palettes, design-system tokens | Use for neutrals, type and UX rules only. Never write its colors into the accent tokens; never replace `app/styles/tokens.css` wiring.                                                                                             |
| `ui-ux-pro-max` / `frontend-design`: any typeface       | Only fonts with Cyrillic and Latin Extended subsets (Uzbek Latin), loaded through `next/font`. Check the subset before choosing.                                                                                                   |
| `impeccable`: `bolder`, `overdrive`, `delight`, motion  | Home and content pages only. Collection, product, cart, checkout and account stay as Section 3 says.                                                                                                                               |
| `impeccable`: writes `PRODUCT.md` / `DESIGN.md`         | `DESIGN.md` is this storefront's design system: update it, never replace it with a generated one. Do not add `PRODUCT.md`.                                                                                                         |

## Pre-flight

Before calling a design done, tick every box:

- [ ] Design read written; category and audience taken from the catalog.
- [ ] The research read (and the reference read, when one was given) is in `DESIGN.md`, and
      nothing of any site's identity was taken (Section 6).
- [ ] Brand colors read from `shop.branding` at runtime; every token has a fallback for `null`.
- [ ] Contrast AA for text on accent, on the header and on badges, checked with light, dark and
      saturated accents.
- [ ] All images from the API via `<Image>`, fixed aspect ratios, no layout shift; the LCP image
      (hero banner or first product image) is not lazy-loaded.
- [ ] No invented data: prices, badges, ratings, reviews, stock, urgency, customer logos.
- [ ] Money only through `<Money>` / `formatMoney`.
- [ ] One `h1` per page: on the home, either `showcase-hero` or `hero`, never both.
- [ ] Home: merchant-managed — every section type from `api.home()` renders, in the merchant's
      order; custom — every block reads real API data and hides when that read is empty.
- [ ] Product page: price and add to cart visible without scrolling at 390×844.
- [ ] Cart and checkout: one column on mobile, labelled fields, errors next to fields, no motion.
- [ ] Mobile 360px: no horizontal scroll, tap targets ≥ 44px, nothing hover-only.
- [ ] Keyboard: visible focus ring on every control, logical tab order; `prefers-reduced-motion`
      respected.
- [ ] Empty, error and not-found states styled, not bare text.
- [ ] Taste skill Section 14 run for the home page and content pages.
- [ ] Every new buyer-facing string in ru, uz and en, checked with `storefront-copy`.
- [ ] Fonts cover Cyrillic and Uzbek Latin.
- [ ] `npm run typecheck`, `npm run build` and `npx create-magic-storefront check` pass.
- [ ] `storefront-verify` done: every page type looked at, at 390 and 1280px.
