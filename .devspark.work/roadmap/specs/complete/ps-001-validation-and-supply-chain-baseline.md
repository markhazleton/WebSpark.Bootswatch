---
id: ps-001
title: Validation and supply-chain baseline
status: complete
order: 10
depends_on: []
blockers: []
delivery:
  - "PR #2 (merge f8563e6, 2026-12-10)"
---

# ps-001: Validation and supply-chain baseline

## Outcome

Every change is checked automatically for API compatibility, dependency vulnerabilities, code
scanning findings, and test coverage, and the repository holds only source. Closes the
"Validation baseline" gap and gives later increments, especially the 3.0 major, a way to prove what
they change.

## Current Reality

CI builds, tests, and publishes on `v*` tags (`.github/workflows/dotnet.yml`). There is no
Dependabot, no CodeQL, no package validation against a previous version, and no coverage reporting.
Build outputs and tools are committed (`nupkgs/`, `nupkg/`, `nuget.exe`), along with historical notes
(`copilot/`, `.github/upgrades/`, `RELEASE_v2.0.0.md`). `Directory.Build.props` suppresses restore
warnings (`NU1101`, `NU1102`, `NU1603`, `NU1604`) and ignores failed restore sources.

## Scope and Independence

In scope: package validation with 2.5.1 as the API baseline; Dependabot for NuGet and GitHub Actions;
CodeQL; coverage collection and reporting; removing committed build outputs and stale notes; and
reviewing the restore warning suppressions so a real restore problem cannot hide.

Out of scope: new tests for untested components (later increments add tests for what they change);
release automation changes.

Standalone: with this alone, the package is unchanged for consumers and the repository is safer to
change.

## Future Health

The API baseline is what lets ps-006 show its breaking changes are intentional and complete. Keep the
baseline version easy to move forward after each release.

## Dependencies and Decisions

None.

- **2026-12-09: Coverage is reported, not gated.** CI writes line and branch rates to the job
  summary and uploads the Cobertura report. A threshold can be added once later increments raise
  coverage. Basis: the low current coverage of untested components would make any gate arbitrary.

## Completion Expectations

CI fails on an unintended public API change, Dependabot and CodeQL are active, coverage is visible on
every pull request, and the repository contains no build outputs. It must show whether the current
restore warning suppressions hide anything.

## Delivered

Merged in PR #2 (`f8563e6`, 2026-12-10); every expectation above is met on `main`:

- Package validation against 2.5.1 runs on `dotnet build`; a deliberate public API removal failed
  with `CP0002`.
- Dependabot is active for NuGet and GitHub Actions (its first update PRs opened after merge).
  CodeQL scans C# and JavaScript on every pull request.
- Coverage appears in the CI job summary on every pull request; CI also builds with `-warnaserror`.
- `nupkgs/`, `nupkg/`, `nuget.exe`, `copilot/`, `.github/upgrades/`, and `RELEASE_v2.0.0.md` are
  removed.
- The restore suppressions in `Directory.Build.props` hid nothing (a clean restore emits no NU
  warnings), so the file was deleted.
