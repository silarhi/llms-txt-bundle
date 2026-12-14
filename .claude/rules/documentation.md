---
paths:
    - 'docs/src/**'
    - 'docs/astro.config.mjs'
    - 'README.md'
    - 'CHANGELOG.md'
---

# API Documentation

Update the documentation when adding or modifying public API: the event, the models, the services and their
interfaces, configuration options, the route option, Twig functions, the controller route.

1. **`docs/`** — the documentation site (llms-txt-bundle.silarhi.dev): usage guides, configuration reference. Keep
   `README.md` short: update its features list or quick start only when they change.
2. **`CLAUDE.md`** — Repository Structure, Architecture Notes, Domain Exceptions.
   (Architecture Notes and Domain Exceptions now live in the `.claude/rules/` topic files.)
3. **PHPDoc blocks** — accurate `@param`, `@return` and `@throws` on interfaces and services.
4. **`CHANGELOG.md`** — an entry in the top section, titled with the next release, never a bare `[Unreleased]`
   section: the next minor (`## [X.Y.Z] - Unreleased`, link `[X.Y.Z]: …/compare/vA.B.C...HEAD`), or the next major
   for a BC break. Follow
   [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) sections (Added, Changed, Deprecated, Removed, Fixed,
   Security). When tagging the release, replace `Unreleased` with the release date and `HEAD` in its compare link with
   the tag. Prefix breaking changes with **BC break:**. Skip dependency bumps, CI and tooling changes.
