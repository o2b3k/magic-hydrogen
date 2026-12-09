# Source

Vendored unchanged from [pbakaus/impeccable](https://github.com/pbakaus/impeccable),
`plugin/skills/impeccable/` (the Claude Code plugin build, which resolves its scripts through
`${CLAUDE_SKILL_DIR}`) at commit `06588f921cfe1dd0d4744976a8ca71edb2955237` (Apache License 2.0,
see `LICENSE` and `NOTICE.md`, copied from the repository root).

`scripts/impeccable` is a launcher: on first run it downloads the version-pinned engine binary and
verifies it against `scripts/engine-checksums.txt`. Binaries are never committed here.

This skill ships only in the `magicstore-storefront` plugin, not in the storefront template (it is
2.3 MB). In a storefront it is the audit and polish pass of `storefront-verify`; `storefront-design`
wins wherever the two disagree.

Do not edit files here. To update, copy the upstream directory over this one and record the new
commit above.
