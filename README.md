# magicstore-storefront

A Claude Code plugin that builds professional storefronts for MagicStore shops on the Storefront
API v2 SDK (`@magicstoreai/storefront-client`, `@magicstoreai/hydrogen`).
One request scaffolds a Next.js storefront, reads the shop, picks a design direction for this
merchant, builds pages and theme sections, writes the words in plain Russian, Uzbek and English,
and checks the result on screenshots.

## Install

```text
/plugin marketplace add o2b3k/magic-hydrogen
/plugin install magicstore-storefront@magicstore
```

Then, in an empty directory or inside a storefront:

```text
> сделай профессиональную витрину для магазина shop.example.uz
> build a storefront for shop.example.uz
```

## Skills

| Skill                         | What it does                                                                                                                                          |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| `storefront-build`            | The entry point: scaffold → read the shop → direction → build → words → verify                                                                        |
| `storefront-design`           | What a store needs: brand colors from the shop at runtime, commerce page patterns, pre-flight; decides between the design skills below                |
| `storefront-copy`             | Buyer-facing words in ru / uz / en: voice from the shop's data, slot limits, nothing invented                                                         |
| `storefront-verify`           | Build, run, screenshot every page type at 390 and 1280px, fix, repeat                                                                                 |
| `theme-section`               | A new section the merchant edits in the admin's theme editor                                                                                          |
| `frontend-design`             | Aesthetic direction and typography (Anthropic, Apache-2.0)                                                                                            |
| `design-taste-frontend`       | Anti-slop rules and design dials ([taste-skill](https://github.com/Leonxlnx/taste-skill), MIT)                                                        |
| `ui-ux-pro-max`               | Styles, font pairings and UX rules by category ([ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill), MIT; search needs Python 3) |
| `impeccable`                  | Critique, audit and polish pass ([impeccable](https://github.com/pbakaus/impeccable), Apache-2.0)                                                     |
| `humanizer`                   | Removes the patterns that make text sound generated ([humanizer](https://github.com/blader/humanizer), MIT)                                           |
| `web-interface-guidelines`    | Keyboard, focus, forms, touch targets ([Vercel](https://github.com/vercel-labs/web-interface-guidelines), MIT)                                        |
| `vercel-react-best-practices` | React and Next.js performance ([Vercel](https://github.com/vercel-labs/agent-skills), MIT)                                                            |

Every vendored skill is copied unchanged; its `SOURCE.md` names the upstream repository, commit and
license. Where they disagree, `storefront-design` and `storefront-copy` win.

## License

MIT for the MagicStore skills. Vendored skills keep their own licenses (see each `SOURCE.md`).
