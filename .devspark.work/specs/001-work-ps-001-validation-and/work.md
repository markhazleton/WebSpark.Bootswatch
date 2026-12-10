# Work: ps-001 Validation and supply-chain baseline

**Status**: Complete
**Branch**: `001-work-ps-001-validation-and`
**Intake**: Prospective Spec ps-001 (`.devspark.work/roadmap/specs/ps-001-validation-and-supply-chain-baseline.md`)

## Intended Outcome

Every change is checked automatically for public API compatibility, dependency vulnerabilities, code
scanning findings, and test coverage, and the repository tracks only source and live documentation.
The published package's behavior and public API are unchanged.

## Acceptance Evidence

- `dotnet pack` runs package validation against the published **2.5.1** baseline and fails on an
  unintended public API change. Shown by a deliberate local break that fails, then a revert that
  passes.
- `.github/dependabot.yml` covers NuGet and GitHub Actions.
- A CodeQL workflow for C# runs on push, pull request, and a schedule, with least-privilege
  `permissions`.
- CI collects coverage and reports it on every run (summary plus artifact).
- Tracked leftovers are removed from the repository: `nuget.exe`, `RELEASE_v2.0.0.md`, `copilot/`,
  `.github/upgrades/`.
- Each restore warning suppression in `Directory.Build.props` (`NU1101`, `NU1102`, `NU1603`,
  `NU1604`, `RestoreIgnoreFailedSources`) is removed, or kept with a stated reason. A clean restore
  shows what, if anything, they were hiding.
- Release build: 0 warnings, 0 errors. All tests pass.

## Material Exclusions

- No new tests for components that are not already covered (later increments add tests for what they
  change).
- No change to release or publish behavior in `dotnet.yml` beyond adding coverage.
- No library code or public API change.
- `.github/copilot-instructions.md` stays: it is active agent configuration, not a leftover.

## Operating Assumptions

- CI runs on GitHub Actions (`ubuntu-latest`, .NET 10 SDK) as today.
- WebSpark.Bootswatch 2.5.1 on nuget.org is the API baseline.
- The repository owner is the decision owner for workflow permissions and for which notes are deleted.

## Corrections to the Prospective Spec

- `nupkgs/` and `nupkg/` are **not** tracked (`.gitignore` excludes `*.nupkg`); they are local build
  output only. The tracked leftovers are the 38 files listed under Acceptance Evidence.

## Decisions

- **Coverage is reported, not gated, in this increment.** Basis: the PS leaves the gate as an open
  question, and current coverage is low (3 of 11 library files tested). A threshold would fail
  immediately or be set too low to mean anything. Revisit once ps-002 to ps-004 add tests.

## Invariants

- Architectural constraint: the public API and runtime behavior of the 2.x package do not change.
  Package validation against 2.5.1 is the proof.

## Verification

- Change shape: CI workflow and build configuration. The workflow behavior (CodeQL, Dependabot,
  coverage reporting) can only be shown on GitHub after push. That proof is `stage: post-deploy`,
  `evidence_class: ci-run`, separate from local evidence.
- Local proof: `dotnet build` and `dotnet test` (Release, zero warnings), `dotnet pack` with package
  validation, and the deliberate-break check above.

## Implementation Status (2026-12-09)

Local acceptance evidence observed:

- Package validation against 2.5.1: a deliberate public-to-internal change on a public helper method
  failed `dotnet build` with `CP0002`; the revert passed ("APICompat ran successfully without finding
  any breaking changes"). It runs during `dotnet build` (pack on build). A standalone `dotnet pack`
  after an up-to-date build skips the check, so `dotnet build` is the enforcement point. CI already
  builds before it packs.
- Restore suppressions: `Directory.Build.props` removed entirely. `dotnet restore --force` and the
  Release build are clean with no NU warnings, so the suppressions were hiding nothing. Its
  remaining settings were defaults or duplicated `NuGet.config`.
- Removed 40 tracked files: the 38 listed above, plus the unreferenced `SkipSelfReference.targets`
  and `Directory.Build.props`.
- Coverage baseline: 26.3% lines (111/422), 16.9% branches (25/148).
- Final tree: Release build 0 warnings, 0 errors; tests 20/20 passed; knowledge builds; planning
  reference check ok.

Also changed, as part of honest reporting: the `dotnet.yml` Test Summary job printed "PASSED"
unconditionally; it now reports and enforces the build job's real result. `dotnet.yml` now runs
with read-only token permissions, granting `contents: write` only to the publish job.

Post-deploy (not pre-merge) obligation: confirm on GitHub after push that CodeQL (C# and
JavaScript) completes, Dependabot opens its first update PRs, and the coverage table appears in
the job summary. `stage: post-deploy`, `evidence_class: ci-run`.

## Next Useful Action

Commit, push, and open a pull request (`/devspark-create-pr`), then check the post-deploy CI evidence.
