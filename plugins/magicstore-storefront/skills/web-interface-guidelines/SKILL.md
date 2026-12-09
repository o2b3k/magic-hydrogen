---
name: web-interface-guidelines
description: >-
  Vercel's Web Interface Guidelines: keyboard and focus, forms, touch targets, animation, layout,
  content, performance and contrast rules for accessible, polished UIs. Use when building or
  reviewing any interactive UI in this storefront (header, product options, cart, checkout,
  account forms, dialogs, menus), when asked to "review the UI", "check accessibility" or "audit
  UX", and as the review pass of `storefront-verify`.
license: MIT
---

# Web Interface Guidelines

The rules are in [`guidelines.md`](guidelines.md) (MUST / SHOULD / NEVER), vendored from Vercel so
they work offline. Read it before building or reviewing interactive UI.

## Building

Apply the MUST rules as you write. The ones a storefront breaks most often:

- Forms (checkout, account, OTP): a `<label>` for every field, the right `type`, `inputmode` and
  `autocomplete` (`tel`, `one-time-code`, `street-address`), errors next to the field, focus on the
  first error on submit, the submit button enabled until the request starts.
- Targets: at least 44px on mobile (the storefront also runs as a Telegram Mini App), mobile
  `<input>` font-size at least 16px.
- Focus: a visible `:focus-visible` ring on every control; a sticky header never covers it.
- Feedback: cart and checkout updates announced with `aria-live="polite"`.
- Images: `alt` from the API or the product title; decorative images `alt=""`.

Where `storefront-design` and this file disagree, `storefront-design` wins (it knows the API: for
example, contrast of a color pair the merchant set is reported, not overridden).

## Reviewing

1. Read `guidelines.md`.
2. Read the files under review (or every file changed since the last commit:
   `git diff --name-only HEAD`).
3. Report every violation as `path:line — rule — fix`, most severe first (MUST before SHOULD).
   No findings: say so in one line.
4. Fix the MUST violations unless asked only to review.
