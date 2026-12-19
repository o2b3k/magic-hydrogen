---
name: storefront-build
description: >-
  Build or redesign a professional MagicStore storefront end to end on the SDK: scaffold it when
  there is none, read the shop, choose a design direction for this merchant, build pages and theme
  sections, write the words in ru / uz / en, and verify with screenshots. The entry point that
  drives `storefront-design`, `frontend-design`, `design-taste-frontend`, `storefront-copy`,
  `theme-section` and `storefront-verify` in order. Use when asked to "build a storefront", "make a
  professional site for the shop", "redesign the store", "make it look professional", "сделай
  профессиональный сайт", "сделай витрину красивой", "редизайн магазина".
---

# Build a storefront

One request turns a MagicStore shop into a storefront that looks and reads like the merchant's own,
built only on the SDK's public API. This skill is the order of work; each step links the skill
that owns it. Do not restate those skills: open them when the step says so.

## Inputs

| Input       | Where it comes from                                                                                                                         |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| shop domain | `MAGICSTORE_SHOP_DOMAIN` in `.env.local` when inside a storefront; otherwise ask once                                                       |
| locale      | the locale the pages render in: `ru` (default), `uz` or `en`                                                                                |
| brief       | anything the user said about the look or the audience; may be empty                                                                         |
| reference   | a site to match (often the merchant's current one) as a URL or screenshots; may be empty: similar stores are researched either way (step 2) |

Ask only for what is missing, once, then run to the end. Stop only on a failure you cannot fix or a
decision that is the user's (a paid font, a new dependency, a change to cart or checkout flow).

## 0. Where am I

- **Inside a storefront**: `package.json` depends on `@magicstoreai/hydrogen`. Read `AGENTS.md`,
  `llms.txt`, `PAGES.md`, `DESIGN.md` and
  `node_modules/@magicstoreai/hydrogen/CATALOGUE.md` before writing code. Run `npm install` if
  `node_modules` is missing.
- **Empty directory**: scaffold, then continue inside it:

  ```bash
  npx create-magic-storefront@latest <directory> --shop <domain> --locale <locale>
  cd <directory> && npm install
  ```

  Check: `package.json` and `.env.local` exist. The skills this one links come from the
  `magicstore-storefront` plugin, or from `<directory>/.claude/skills/` (storefronts scaffolded by
  `create-magic-storefront` 0.15 or later carry all of them except `ui-ux-pro-max` and `impeccable`).

- **Anything else** (another framework, an unrelated app): stop and say this skill builds
  MagicStore storefronts only.

Check before going on: `npm run typecheck` passes on the untouched storefront. If it does not, the
problem is in the setup, not in the design: fix or report it first.

Check the judge too: `impeccable` is in your skills (the `magicstore-storefront` plugin). When it is
not, say once that the quality gate will run on its own rubric and how to install the plugin
(`storefront-verify` §5), then go on.

## 1. Read the shop

Follow `storefront-design` Section 1 (shop, branding, home, collections, a few products) and
`storefront-copy` Section 1. Write both reads into your notes; they go into the final report:

> Reading this as: a _category_ store for _audience_, with a _vibe_ language, accent from
> `branding.colors.main`, leaning toward _type pairing + density_.
>
> Voice: _register_, addresses the buyer as _вы · siz · you_, words to use _…_, words to avoid _…_.

An empty shop (no products, no branding) still gets a design; say so in the report and keep every
block that needs data hidden when it is empty.

## 2. Choose the direction

`storefront-design` Section 6 comes first: research 4–6 strong stores of this category (2–3 when a
reference was given), capture them and the reference, and write the research read (and the
reference read) into `DESIGN.md`. Every step below works from it: toward the given reference, with
ideas from the researched ones, inside the rules that skill sets.

1. `frontend-design`: the two-pass plan (type, layout, principles; one memorable idea), then the
   review against the brief.
2. `design-taste-frontend` Sections 0, 1, 4, 9: the three dials and the anti-slop rules.
3. `ui-ux-pro-max`, when installed: look up the category
   (`scripts/search.py "<category> <audience>" --domain style`, then `--domain typography`) and
   take type and UX rules from it, never colors.
4. Constrain all of it with `storefront-design` Sections 2–5 and its Overrides: brand colors at
   runtime, images only from the API, cart and checkout conventional, fonts with Cyrillic and Uzbek
   Latin.

Write the plan into `DESIGN.md` (its token table and type section), not into a new file.
The starter's own look is the Magicstore storefront (magicbotui); a merchant's redesign starts from
`DESIGN.md`, "Reskin in 5 minutes", and changes tokens before it changes any component.

## 3. Build

- Tokens and type first (`app/styles/tokens.css`, `next/font` in `app/layout.tsx`), then the
  primitives in `components/ui/`, then pages in the order buyers meet them: header and footer,
  home, collection, product, cart, search, content pages, account, checkout last and lightest.
- Home: start from the section kit (`DESIGN.md`, Section kit). Pick the sections this shop's data
  fills, order them in `theme/templates/index.json` (with the reference's rhythm when there is one)
  and restyle them in `app/styles/kit.css` and `--font-display`. `collection-steps` and
  `collection-spotlight` take this shop's handles in `DEFAULT_STEPS` / `DEFAULT_COLLECTION` (and
  their `info` hint says so). One `h1`: `showcase-hero` replaces `hero`. Write a
  new section only for what the kit lacks. A custom home without the theme stays possible
  (`PAGES.md`, Home).
- A new block the merchant should edit is a theme section: follow `theme-section`. Bump `version`
  in `theme/index.ts` when sections or templates change.
- The SDK rules hold on every line (`AGENTS.md`, Rules): public entry points only, money only via
  `<Money>` / `formatMoney`, `MagicStoreError.code` for branching and `error.detail` for the
  buyer, cart and checkout ids and tokens never in a URL or a log, personal data only in client
  components under `MagicStoreProvider`.
- React and Next.js code follows `vercel-react-best-practices`; interactive parts follow
  `web-interface-guidelines`.

## 4. Write the words

Follow `storefront-copy` Section 8, in order, for every string this build added or changed: all
three languages, the slot limits, nothing invented, then the `humanizer` pass.

## 5. Verify

```bash
npm run theme:check
npx create-magic-storefront check
npm run typecheck
npm run build
```

All four pass, then follow `storefront-verify` to the end: screenshots of every page type at 390
and 1280px, the `storefront-design` pre-flight, the `web-interface-guidelines` review, and the
quality gate (its §5): home, a collection and a product scored with `impeccable`, each at 70% or
more with no open P0 or P1, and beside the reference when there is one. At most five rounds. The
build is done only when the gate passes; otherwise the report says it did not, and why.

## 6. Report

- The design read, the voice read and the direction in three lines; the sites researched and the
  ideas taken from each; the reference read, if any.
- The quality gate: passed or not, each page's score per round, open findings, overrides.
- What was built or changed, by page, with the screenshot paths.
- What the merchant should do in the admin: logo, brand colors, empty collections, missing product
  photos, SEO fields, content pages the copy links to (delivery, returns).
- What is left, if anything, with the reason.

Deploying is not part of this skill. When asked: `new-storefront` (where available) creates the
repo, site and credentials; otherwise point to the storefront's `README.md`.

## Common mistakes

| Mistake                                                           | Instead                                                         |
| ----------------------------------------------------------------- | --------------------------------------------------------------- |
| Hard-coding the merchant's colors from `get-branding` or the API  | Tokens read `shop.branding` at runtime (`storefront-design` §2) |
| A palette from `ui-ux-pro-max` or `frontend-design` as the accent | Neutrals and type only; the accent is the merchant's            |
| Stock photos, invented reviews, "−30%", "доставка за 1 день"      | Only API data; leave a setting empty (`storefront-copy` §2)     |
| English copy translated word for word into ru / uz                | Write each language on its own terms (`storefront-copy` §6)     |
| A creative checkout                                               | Restyle its blocks; never its flow (`storefront-design` §3)     |
| Calling it done from the code                                     | Screenshots first (`storefront-verify`)                         |
| Calling it done below the quality gate                            | Five rounds, then report it as not passed                       |
| Copying the reference's colors, images, logo or words             | Its structure and type only (`storefront-design` §6)            |
| Rebuilding one researched site                                    | Patterns from several, each named in the research read          |
| A new hero or brand block when the kit has one                    | Restyle the kit section (`DESIGN.md`, Section kit)              |
| `fetch('/api/v2/storefront/…')`, imports from `dist/` or `src/`   | Client methods and public entry points; `check` must pass       |
