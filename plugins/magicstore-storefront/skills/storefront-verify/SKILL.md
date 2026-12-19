---
name: storefront-verify
description: >-
  Look at the storefront before calling visual work done: build it, run it against the real shop,
  screenshot every page type at phone and desktop width, check the screenshots against the
  `storefront-design` pre-flight and the Web Interface Guidelines, score home, collection and
  product with `impeccable` against a quality gate, fix, repeat. Use after any change
  to how the storefront looks or behaves (a design, a restyle, a new section or component), and
  whenever asked to "check", "verify", "screenshot" or "show" the storefront.
---

# Verify the storefront

Code that type-checks can still look broken. After visual work, **look at the result** before
saying it is done. Never describe a page you have not looked at.

## 1. Build and run

```bash
npm run typecheck
npm run build
npx create-magic-storefront check
npm start -- -p 3100          # in the background; needs .env.local (MAGICSTORE_SHOP_DOMAIN)
```

A build or `check` failure is fixed first; screenshots of a broken build prove nothing. Stop the
server when you are done.

## 2. Pick the pages

Real data only, from the running shop:

| Page       | URL                                                                                       |
| ---------- | ----------------------------------------------------------------------------------------- |
| Home       | `/`                                                                                       |
| Collection | the first `/collections/…` link in the home page's HTML or its menu                       |
| Product    | the first `/products/…` link, plus one sold out or with options if the shop has one       |
| Search     | `/search?q=<a word from a product title>` and one with no results                         |
| Blog       | `/blog` and the first `/blog/…` article, when the header links the blog (`features.blog`) |
| Cart       | `/cart` (empty), then again after adding a product                                        |
| Checkout   | `/checkout` with that cart                                                                |
| Not found  | `/products/this-does-not-exist`                                                           |

Never place an order while verifying: stop at the checkout form.

## 3. Screenshot at two widths

Phone **390×844** (also the Telegram Mini App) and desktop **1280×800**, full page.

- With a browser tool in your environment (Playwright MCP, Chrome DevTools, Claude in Chrome), use
  it: resize, navigate, screenshot. It can also click through the cart and read the console.
- Otherwise, with the Playwright CLI (the first run downloads Chromium,
  `npx -y playwright install chromium`):

  ```bash
  mkdir -p .screenshots
  npx -y playwright screenshot --viewport-size "390,844" --full-page \
    http://localhost:3100/ .screenshots/home-390.png
  npx -y playwright screenshot --viewport-size "1280,800" --full-page \
    http://localhost:3100/ .screenshots/home-1280.png
  ```

  Then open each image and look at it. `.screenshots/` is ignored by git.

In a browser tool, also check each phone-width page for horizontal scroll:
`document.documentElement.scrollWidth > window.innerWidth` must be `false`. And read the console:
no errors, no hydration warnings.

## 4. Check what you see

For every screenshot, against `storefront-design`'s pre-flight:

- Nothing overflows, overlaps or is cut off; no horizontal scroll at 390px.
- Product page at 390×844: price and add to cart visible in the first screen.
- Header readable on the merchant's colors; logo not stretched; badges readable.
- Images keep their aspect ratio; a missing image shows the fallback, not a broken icon.
- Empty cart, no search results and not found look designed, not like bare text.
- Text is in the storefront's language, with no placeholder or invented copy.

- Every word reads as `storefront-copy` asks: plain, in all three languages, nothing cut off in the
  longest one.

Then run a `web-interface-guidelines` review of the files you changed.

## 5. Quality gate

Looking is not judging. After a design, a redesign or a restyle of the home, score the three pages a
buyer judges a store by: the **home**, a **collection** and a **product**, on the running storefront
(`http://localhost:3100/…`), at 390 and 1280. A fix to one component needs only §4.

- **Score with `impeccable`'s `critique`**, one run per page, as a delegated run: no questions to the
  user and no snapshot needed; its report header names the mode. When `impeccable` is not installed,
  say once how to get it (`/plugin marketplace add o2b3k/magic-hydrogen`, then
  `/plugin install magicstore-storefront@magicstore`) and score the same pages yourself: Nielsen's ten
  heuristics 0–4 plus the `storefront-design` pre-flight, with the report marked `no impeccable`.
- **Filter the findings through `storefront-design`.** A finding its Overrides forbid (a creative
  checkout, invented trust signals, a palette for the accent, motion on a product page) is recorded as
  `override` and not fixed.
- **With a given reference** (`storefront-design` §6.2): put the home and product screenshots beside the
  `ref-*` ones at both widths. Each item of the reference read's "Taking" list that still differs is a
  P2 finding.
- **Against the research** (§6.1): every idea the research read took for this shop is in place,
  and the home does not read as a copy of any one researched site (put it beside each). A missing
  idea is P2; a near copy is P1.
- **The gate passes** when each of the three pages has a Design Health Score of at least 70% of its
  applicable maximum (28/40, the "Good" band), no open P0 or P1 finding (overrides aside), and the
  `storefront-design` pre-flight ticked.

## 6. Fix and repeat

Fix P0 and P1 first, then the P2 findings that fit `storefront-design`. Rebuild, re-shoot, and
re-score only the pages a fix touched. At most **five rounds**. The work is done only when the gate
passes; after five rounds below it, stop and report it as not passed, with the scores, the open
findings and the screenshots' paths. Never call it done below the gate.

Finish with a short report: pages checked and at which widths; the score of each gated page per
round (`home 24 → 29 → 31/40`); what was fixed; the overrides; what is left.
