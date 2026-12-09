# Source

Vendored unchanged from
[nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill),
`.claude/skills/ui-ux-pro-max/` at commit `7a2be2524d438f1b9518172cdefcafde63d8ef9a` (MIT, see
`LICENSE`, copied from the repository root). Left out: `scripts/tests/` (the upstream test suite,
not used by the skill).

`scripts/search.py` needs Python 3 (no dependencies). Without Python the skill still works: read
the CSV files in `data/` directly.

This skill ships only in the `magicstore-storefront` plugin, not in the storefront template (it is
3.4 MB). In a storefront, its palettes never replace the merchant's colors, which come from
`shop.branding` at runtime: `storefront-design` decides, and wins wherever the two disagree.

Do not edit files here. To update, copy the upstream directory over this one (still without
`scripts/tests/`) and record the new commit above.
