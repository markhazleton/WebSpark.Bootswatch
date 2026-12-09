---
id: ps-005
title: Multi-target every supported .NET
status: proposed
order: 50
depends_on: []
blockers: []
delivery: []
---

# ps-005: Multi-target every supported .NET

## Outcome

The package targets every .NET version Microsoft currently supports, and CI builds and tests each
one. Closes the "Target frameworks" gap and the Vision's *Up to date* attribute for the runtime.

## Current Reality

All projects target `net10.0` only. As of 2026-12-09, the supported versions are .NET 10 (LTS) and
.NET 11 (STS); .NET 8 and .NET 9 reached end of support on 2026-11-10. `multi-framework-tests.yml`
tests only `net10.0`. The README and package description say "Requires .NET 10.0".

## Scope and Independence

In scope: `net10.0` and `net11.0` targets for the library and the tests; a CI matrix over both; the
package description and README stating the support policy (every supported .NET, added at release).

Out of scope: targeting out-of-support versions.

Standalone: adding a target is additive, so this ships in 2.x and can run in parallel with ps-002 to
ps-004.

## Future Health

Express the target list in one place so adding the next version is a one-line change, and keep any
version-specific code isolated.

## Dependencies and Decisions

None. Depends on each target's ASP.NET Core packages being available, which they are for .NET 11.

## Completion Expectations

The `.nupkg` contains both target frameworks, CI is green and warning-free on both, and the support
policy is published.
