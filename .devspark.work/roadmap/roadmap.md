# Roadmap: WebSpark.Bootswatch

## Vision

[Vision](vision.md): the premier .NET Bootstrap theming package. One line to set up, every theme
bundled and served locally, fully validated, current with every supported .NET, and a model of
library best practice.

## Current Reality

Assessed 2026-12-09 against `main` at v2.5.1 (`8ad45be`); updated 2026-12-10 for ps-001, delivered
in PR #2 (`f8563e6`). The package version is still 2.5.1.

| Capability | State | Evidence |
|------------|-------|----------|
| Theme catalog | **Partial** | `BootswatchStyleProvider` fetches `https://bootswatch.com/api/5.json` at runtime (5.3.8, 27 themes today) and falls back to two embedded themes on failure. The catalog changes without a package release. |
| Theme CSS delivery | **Partial** | API themes load from jsDelivr (`cssCdn`) with no SRI hashes. 20 of 27 themes `@import` Google Fonts, so even bundled CSS would call fonts.googleapis.com. |
| Custom themes | **Missing** | None shipped. The site-specific `mom` and `texecon` themes (Bootswatch 5.1.3, no color modes, ~3 MB of images) were removed in 2.6.0, and their names resolve to Yeti, the always-available fallback. |
| Asset packaging | **Partial** | `wwwroot/**` is both a static web asset and an `EmbeddedResource`, so every asset ships twice. With the custom themes removed, the 2.6.0 `.nupkg` is 69 KB (2.5.1 was 6.2 MB), but bundling the catalog would double its size until this is fixed. |
| Setup | **Partial** | Consumers must install and register `WebSpark.HttpClientUtility` first, or `AddBootswatchStyles()` throws. Middleware must also run before `UseStaticFiles()`. |
| Configuration | **Documented but unverified** | `BootswatchStartupValidation` suggests `BootswatchOptions` (`DefaultTheme`, `EnableCaching`, `CacheDurationMinutes`) and warns about `CsvOutputFolder`. No options class exists and the library reads none of these values. |
| Theme switcher | **Verified (Razor only)** | Tag helper, `BootswatchThemeHelper`, and `bootswatch-theme-switcher.js` work with cookies. `GetHtmlAttributes` hard-codes `lang="en"`. No Blazor support. |
| Target frameworks | **Partial** | `net10.0` only. .NET 11 (STS) is released and supported; .NET 8 and 9 reached end of support on 2026-11-10. |
| Tests | **Partial** | 20 MSTest tests, offline. The provider is covered; the cache, helpers, tag helper, middleware, and startup validation have smoke coverage or none. Coverage is reported in CI but not gated. |
| Build and supply chain | **Verified** | CI builds with `-warnaserror`, so warnings and vulnerable packages fail it. Package validation against 2.5.1 catches public API breaks. CodeQL scans C# and JavaScript; Dependabot proposes NuGet and Actions updates weekly. CI publishes on `v*` tags. |
| Repository hygiene | **Verified** | Source only: build outputs, tools, historical notes, and the restore-warning suppressions are removed. No root `SECURITY.md` or `CONTRIBUTING.md` yet. |
| Demo site | **Verified** | Razor Pages demo with CSP, HSTS, compression, and health checks (see `.knowledge/architecture/bootswatch-demo-site.md`). |

## Vision Delta

| Area | Classification | Gap | Increment |
|------|----------------|-----|-----------|
| Validation baseline | Done | Delivered 2026-12-10 | [ps-001](specs/complete/ps-001-validation-and-supply-chain-baseline.md) |
| Custom themes | Add | No custom theme; add one brand theme, `makeboldsolutions`, that supports color modes | [ps-002](specs/ps-002-custom-themes-color-modes.md) |
| Asset packaging | Remove | Duplicate asset delivery inflates the package and blocks bundling the full catalog | [ps-003](specs/ps-003-single-asset-delivery-path.md) |
| Theme catalog and CSS | Replace | Runtime API fetch, CDN CSS without SRI, and Google Fonts calls | [ps-004](specs/ps-004-bundled-offline-theme-catalog.md) |
| Target frameworks | Add | Only `net10.0`; must cover every supported .NET | [ps-005](specs/ps-005-multi-target-supported-dotnet.md) |
| Setup and configuration | Improve | Companion package required; advertised options do not exist | [ps-006](specs/ps-006-one-line-setup-3-0.md) |
| Blazor | Add | No Blazor theme switcher | Medium term |
| Theme rendering quality | Add | No check that every theme works in light and dark mode | Medium term |
| Staying current | Add | No automated detection of new Bootswatch or .NET releases | Medium term |
| Extensibility | Add | No supported way to register a team's own theme | Medium term |
| Demo as showcase | Improve | Demo is good but not yet positioned as the best-practice reference | Medium term |
| Public model types | Keep | `StyleModel` and `IStyleProvider` stay stable through 2.x | — |

## Strategy

**Evolve the library, replace the theme source.** The public surface (`AddBootswatch*`,
`UseBootswatch*`, `StyleCache`, `IStyleProvider`, `StyleModel`, the tag helper) is small and sound,
so keep it and evolve it. The theme source is what blocks the Vision, so replace it: a version-pinned
catalog generated at build time from a specific Bootswatch release, with all CSS and fonts bundled
as static web assets.

Alternatives considered:

- *Keep the live API and add SRI.* Rejected: it still depends on two third parties at runtime and
  cannot be offline or deterministic.
- *Pinned catalog and CDN with SRI.* Rejected by the Vision: it keeps the CDN and font hosts as
  runtime dependencies.
- *Ship themes as separate packages per theme.* Rejected: more setup and more versions to manage,
  for a saving of under 1 MB compressed.

**Sequence breaking changes into one major.** Everything that can ship additively ships in 2.x
(ps-001 to ps-005). The breaking changes (removing `WebSpark.HttpClientUtility` and the live-API
path, plus typed options) land together in 3.0 (ps-006), checked against the 2.x API baseline
from ps-001.

**Inversion risks the path avoids:**

- Bundling the catalog while assets still ship twice would roughly double the package. ps-003 comes
  first.
- Removing the dependency before the bundled catalog exists would leave consumers with only two
  themes. ps-004 comes first.
- Shipping 3.0 without an API baseline makes "no accidental breaking changes" unprovable. ps-001
  comes first.

## Experiments and Uncertainties

- **Self-hosted fonts.** Can every Google Fonts `@import` in the 20 affected themes be replaced with
  bundled WOFF2 files and local `@font-face` rules, generated at build time, with acceptable size?
  Smallest experiment: convert one theme (Darkly, using Lato) and measure the added bytes and the
  rendering. Settled inside ps-004.
- **Package size.** All 27 themes total about 6.4 MB minified, which compresses to about 0.8 MB.
  Fonts are not yet measured. ps-003 and ps-004 must report the final `.nupkg` size.
- **Static web assets without embedding.** Does serving only through ASP.NET Core static web assets
  (`/_content/WebSpark.Bootswatch/...`) work for every hosting model consumers use, including
  single-file publish? Settled in ps-003.
- **Brand theme dark mode.** Do the Make Bold Solutions tokens, which define only a light palette
  plus dark Ink surfaces, give a dark mode with AA contrast, or does Rust need a lighter dark-mode
  tint? Settled in ps-002.

## Journey

**Near term (2.x, additive):**

1. [ps-001](specs/complete/ps-001-validation-and-supply-chain-baseline.md): validation and supply-chain
   baseline. **Complete.**
2. [ps-002](specs/ps-002-custom-themes-color-modes.md): the `makeboldsolutions` brand theme on
   Bootstrap 5.3 with working color modes.
3. [ps-003](specs/ps-003-single-asset-delivery-path.md): one asset delivery path.
4. [ps-004](specs/ps-004-bundled-offline-theme-catalog.md): bundled, offline theme catalog with
   self-hosted fonts.
5. [ps-005](specs/ps-005-multi-target-supported-dotnet.md): multi-target every supported .NET.
   Independent; can run in parallel with ps-002 to ps-004.

**Then 3.0:** [ps-006](specs/ps-006-one-line-setup-3-0.md): one-line setup, typed options, and the
dependency removed.

**Medium term:**

- Blazor theme-switcher component sharing the same catalog (static SSR and interactive). Depends on
  ps-004 and on the 3.0 options model.
- Theme rendering checks: automated light/dark rendering and contrast checks for every bundled theme.
- Release tracking: a scheduled workflow that detects new Bootswatch and .NET releases and opens an
  update pull request.
- Custom theme extension point: register a team's own theme next to the bundled catalog.
- Demo as the best-practice reference: accessibility, CSP without `unsafe-inline` where feasible, and
  a page that documents each practice.

**Long term (directional):**

- Track the next Bootstrap major. Supporting it would change the Vision's Bootstrap 5.x boundary, so
  it needs a Vision revision first.

## Open Decisions

- **2.x support after 3.0.** Will 2.x receive security fixes after 3.0 ships, and for how long?
- **Live API as an option.** Does anyone need an opt-in live catalog in 3.0, or is it dropped
  entirely? The current plan drops it.

## Decisions

- **2026-12-09: Vision established.** Bundled offline themes, no `WebSpark.HttpClientUtility`
  dependency, multi-target every supported .NET, Razor and Blazor, delivered through additive 2.x
  increments and one 3.0 major. Basis: developer-confirmed Vision; repository evidence above.
- **2026-12-09: One brand theme replaces the site-specific themes.** `mom` and `texecon` are
  dropped; a `makeboldsolutions` theme based on the MakeBoldSolutions.com and MakeBoldSpark.com
  UI takes their place (ps-002). Resolves the "custom themes in the core package" open decision.
  Basis: developer decision.
- **2026-12-10: Old themes removed in 2.6.0 and resolved to Yeti.** Because every request for
  `mom` or `texecon` gets Yeti, removing them is not a breaking change. Constitution 1.1.0 records
  that rule. Basis: developer decision.

## Delivered

| Id | Title | Delivered | Evidence |
|----|-------|-----------|----------|
| ps-001 | Validation and supply-chain baseline | 2026-12-10 | PR #2, merge `f8563e6`; see [ps-001](specs/complete/ps-001-validation-and-supply-chain-baseline.md) |
