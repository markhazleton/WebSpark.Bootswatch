# Work: Remove the mom and texecon themes, resolve them to Yeti

**Status**: Complete
**Branch**: `002-work-remove-legacy-themes`
**Intake**: Developer decision, 2026-12-10 (precursor to ps-002; ps-002 still delivers the
`makeboldsolutions` theme)

## Intended Outcome

The package no longer ships the site-specific `mom` and `texecon` themes. Any request for either
name returns Yeti, so a site that still uses one gets a working theme instead of unstyled Bootstrap.
Yeti is always in the catalog, even when the Bootswatch API is unavailable. The public API is
unchanged, so this ships as 2.6.0.

## Acceptance Evidence

- `wwwroot/style/mom` and `wwwroot/style/texecon` are deleted, and the provider no longer lists them.
- `StyleCache.GetStyle` and `IStyleProvider.GetAsync(name)` return Yeti for `mom` and `texecon`
  (any casing), including while the API is unavailable.
- Yeti (Bootswatch 5.3.8 on jsDelivr) is appended only when the API catalog lacks it, and is the
  only theme when the API fails.
- Package validation against 2.5.1 passes: no public API change.
- The constitution (1.1.0), CHANGELOG, README, package release notes, demo page, and Knowledge
  describe the removal and the Yeti fallback.
- Release build with `-warnaserror`: 0 warnings, 0 errors. All tests pass.

## Material Exclusions

- The `makeboldsolutions` theme (ps-002).
- Publishing 2.6.0: this branch bumps the version; a `v2.6.0` tag publishes it.

## Result

- Release build with `-warnaserror`: 0 warnings, 0 errors, and package validation passed. Tests:
  26/26 passed, 6 of them new: Yeti fallback, no duplicate Yeti, and the alias in the provider,
  including offline, and in the cache.
- `.nupkg` size: 6.2 MB (2.5.1) to 69 KB (2.6.0), because the theme assets were packed twice (as
  static web assets and as embedded resources).
- Knowledge index check and planning-reference check pass.
- The roadmap records ps-001 as complete (moved to `specs/complete/`) and the theme decisions.
