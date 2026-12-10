---
id: ps-002
title: MakeBoldSolutions theme with working color modes
status: proposed
order: 20
depends_on: []
blockers: []
delivery: []
---

# ps-002: MakeBoldSolutions theme with working color modes

## Outcome

The package ships one custom theme, `makeboldsolutions`. It is built on Bootstrap 5.3, styled from
the Make Bold Solutions design system, and works in both light and dark mode with the library's
toggle. Closes the "Custom themes" gap.

## Current Reality

As of 2.6.0 the package ships no custom theme. The site-specific `mom` and `texecon` themes were
removed, and their names resolve to Yeti. Yeti, pinned to Bootswatch 5.3.8 on jsDelivr, is the
always-available fallback when the Bootswatch API is unavailable.

## Scope and Independence

In scope:

- **A `makeboldsolutions` theme compiled from Bootstrap 5.3 Sass.**
  - Source: the Make Bold Solutions design tokens (`MakeBoldSolutionsCom` design system;
    `MakeBoldSpark.com` `brand.css` uses the same palette).
  - Primary: Rust `#982407`. Secondary: Ember `#C6620C`.
  - Body text: Ink `#1E1E1E`. Light-mode page: Cream `#F8F6F2`, with white cards.
  - Dark mode: Ink surfaces (`#1E1E1E` / `#2C2C2B`) with Cream text, and a lighter Rust tint for
    contrast.
  - Muted semantic colors from the tokens (positive `#2F6F4C`, caution `#B8821A`, critical
    `#A8321A`, info `#2F5A8F`).
  - Radii of 4 to 10 px and warm, tight shadows.
  - Fonts: Inter Tight for body and UI, Be Vietnam Pro for headings. Both are bundled as WOFF2 under
    the SIL Open Font License, with their license files included.
  - The CSS has no background images and no external font requests.
- **The new theme is served from the package** (`/_content/WebSpark.Bootswatch/style/makeboldsolutions/`)
  and is always in the catalog, like Yeti.
- **The demo uses `makeboldsolutions`** to show light and dark mode.

Out of scope:

- Rendering checks for the full catalog (medium term).

Standalone: ships as a 2.x minor. The only addition is a theme, and the public API does not change.

## Future Health

Keep the theme's Sass source (`_variables.scss` plus a small `_bootswatch.scss`) in the repository
and compile it at build time. Then a brand or Bootstrap update means recompiling, not hand-editing
minified CSS. This is the same pipeline ps-004 needs for the bundled catalog. The self-hosted font
approach here is the pilot for ps-004's font experiment.

## Dependencies and Decisions

- **2026-12-09: replace the site-specific themes with one brand theme.** Drop `mom` and `texecon`,
  and add `makeboldsolutions`, based on the MakeBoldSolutions.com and MakeBoldSpark.com UI. Basis:
  developer decision; both old themes are site-specific and carry about 3 MB of images.
- **2026-12-10: remove the old themes in 2.6.0, resolving them to Yeti.** Removing them now is
  compatible because every request for either name gets Yeti instead of unstyled Bootstrap.
  Constitution 1.1.0 (Principle I) states this rule for theme removal. Basis: developer decision.

## Completion Expectations

- `makeboldsolutions` renders correctly in light and dark mode in the demo, and its text and button
  color pairs meet WCAG AA contrast in both modes.
- The theme makes no request outside the package.
- It must report the added `.nupkg` bytes for the theme and its fonts.
