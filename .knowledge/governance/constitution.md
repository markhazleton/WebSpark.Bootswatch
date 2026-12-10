# WebSpark.Bootswatch Constitution

## Core Principles

### I. Backward Compatibility (NON-NEGOTIABLE)

WebSpark.Bootswatch is a published NuGet package. Its public API, configuration surface, and default
behavior follow semantic versioning: breaking changes ship only in a new major version, with a
documented migration path in `CHANGELOG.md`. New capabilities are additive and opt-in.

Themes are content, not API. A minor version may remove a theme only if every request for its
name resolves to a named, always-available replacement theme, and `CHANGELOG.md` records the
removal and the replacement. Removing a theme so that its name returns no theme is a breaking
change. Removed so far: `mom` and `texecon` (2.6.0), which resolve to Yeti.

### II. Explicit Over Implied (NON-NEGOTIABLE)

Scope, configuration, and behavior must be declared explicitly. Ambiguous input or missing
configuration must produce a clear error or a documented default, not a silent guess.

### III. Simplicity

Prefer conventions over configuration and simple resolution models over flexible ones. Complexity
must be justified and tracked. Reject abstractions that serve only one use case. Keep dependencies
minimal and aligned with the WebSpark ecosystem.

### IV. Verification Discipline (MUST)

Every change is verified by evidence, not assertion.

- The solution builds with zero warnings and all MSTest tests pass before merge.
- Tests run offline: no test may contact a live service or depend on network reachability.
- Verification commands are non-interactive, bounded, and show their output.
- Run the narrowest check that can disprove a change first; reserve the full suite for final
  confirmation.

Violations are MEDIUM severity in PR review; HIGH when they block CI.

### V. Knowledge Currency (MUST)

Durable behavior, the tests that prove it, and the Knowledge under `.knowledge/` that describes it
remain synchronized. A change that alters durable behavior updates the describing Knowledge in the
same change, or states why no durable truth moved. Knowledge describes current truth, not
implementation history.

## Technology

- C# / .NET 10
- ASP.NET Core Razor Class Library (WebSpark.Bootswatch) with a demo web app (WebSpark.Bootswatch.Demo)
- Bootstrap 5 with Bootswatch themes
- MSTest (WebSpark.Bootswatch.Tests)
- NuGet packaging (strong-name signed) and GitHub Actions CI

## Development Workflow

- All PRs and reviews verify compliance with this constitution; violations are showstopper severity.
- Planning depth matches demonstrated uncertainty. Quickfixes and direct changes are valid entry
  points; a retroactive spec is never required to legitimize implemented code.
- Agents may propose scope and risk classification but may not waive required evidence or infer
  acceptance from silence.

## Governance

This constitution supersedes other development practices in this repository. Amendments require
documenting the change and the maintainer's approval.

**Version**: 1.1.0 | **Ratified**: 2026-12-09 | **Last Amended**: 2026-12-10

### Amendments

- **1.1.0 (2026-12-10)**: Principle I states when a minor version may remove a theme: only with a
  named, always-available replacement. Records the removal of `mom` and `texecon` in favor of Yeti.
  Approved by the maintainer.
