---
id: ps-004
title: Bundled offline theme catalog
status: proposed
order: 40
depends_on: [ps-003]
blockers: []
delivery: []
---

# ps-004: Bundled offline theme catalog

## Outcome

The package contains every theme from one pinned Bootswatch release, with its CSS and fonts. The
library serves the catalog locally and makes no runtime network calls. Closes the "Theme catalog and
CSS" gap, the core of the Vision's *Safe* attribute.

## Current Reality

`BootswatchStyleProvider` calls `https://bootswatch.com/api/5.json` through
`IHttpRequestResultService` and returns `cssCdn` URLs on jsDelivr, with no SRI. 20 of the 27 current
themes (5.3.8) `@import` Google Fonts. Minified CSS for all 27 themes totals about 6.4 MB, compressing
to about 0.8 MB.

## Scope and Independence

In scope: a build-time, reproducible import of one pinned Bootswatch version (CSS and catalog
metadata); self-hosted WOFF2 fonts with local `@font-face` rules replacing the Google Fonts imports;
attribution for the bundled assets (MIT, plus each font's license); and provider and model URLs that
point at local `/_content/...` paths.

Out of scope: removing `WebSpark.HttpClientUtility` from the package, and the setup changes (ps-006).
In 2.x the dependency stays declared so no consumer breaks, but the library no longer calls it.

Standalone: in 2.x, consumers get the full catalog offline with the same API. `GetAsync()` returns the
same shape of data, now from the package.

## Future Health

The import must be a scripted, repeatable step that takes a Bootswatch version as input, because the
medium-term release-tracking workflow will run it. Keep the catalog format internal so it can change
without an API break.

## Dependencies and Decisions

Depends on ps-003, so the bundled CSS ships once. Decides the font approach: start with one theme
(Darkly, Lato), measure, then apply it to all.

## Completion Expectations

With all outbound network access blocked, the demo shows and switches between all themes with correct
fonts. The package size is recorded. A scripted re-import of the same Bootswatch version produces
byte-identical assets.
