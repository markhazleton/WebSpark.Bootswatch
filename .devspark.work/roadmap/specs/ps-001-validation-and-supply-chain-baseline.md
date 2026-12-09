---
id: ps-001
title: Validation and supply-chain baseline
status: proposed
order: 10
depends_on: []
blockers: []
delivery: []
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

None. Open question: should the coverage gate fail the build at a threshold, or only report coverage
at first?

## Completion Expectations

CI fails on an unintended public API change, Dependabot and CodeQL are active, coverage is visible on
every pull request, and the repository contains no build outputs. It must show whether the current
restore warning suppressions hide anything.
