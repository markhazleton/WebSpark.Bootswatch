---
id: ps-003
title: One asset delivery path
status: proposed
order: 30
depends_on: []
blockers: []
delivery: []
---

# ps-003: One asset delivery path

## Outcome

Every library asset ships once, as an ASP.NET Core static web asset, and the package shrinks
accordingly. Closes the "Asset packaging" gap and is the prerequisite for bundling the full theme
catalog without doubling the package.

## Current Reality

`WebSpark.Bootswatch.csproj` includes `wwwroot/**` and `Components/**/*.cshtml` as both `Content` and
`EmbeddedResource`. The 2.5.1 `.nupkg` is 6.2 MB: a 3.6 MB DLL of embedded copies, plus the same files
under `staticwebassets/`. `UseBootswatchStaticFiles()` serves the embedded copies with custom cache
headers.

## Scope and Independence

In scope: serve assets only as static web assets; keep `UseBootswatchStaticFiles()` and
`UseBootswatchAll()` working (they may become thin or no-ops, marked obsolete for 3.0 removal);
preserve the cache headers through supported static-asset configuration; and report the new package
size.

Out of scope: adding themes (ps-004).

Standalone: consumers see the same URLs under `/_content/WebSpark.Bootswatch/` and the same behavior,
with a smaller package. Ships in 2.x.

## Future Health

Removes the custom embedded file provider. This simplifies the pipeline and removes the "must call
before `UseStaticFiles()`" ordering rule if static web assets make it unnecessary.

## Dependencies and Decisions

Settles the uncertainty about whether static web assets alone work for every hosting model consumers
use, including single-file publish and the demo's Azure hosting.

## Completion Expectations

The DLL no longer contains asset copies, the package is substantially smaller, the demo serves every
asset at its existing URL, and the hosting-model check is recorded.
