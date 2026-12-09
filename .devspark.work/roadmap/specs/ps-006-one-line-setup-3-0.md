---
id: ps-006
title: One-line setup and typed options (3.0)
status: proposed
order: 60
depends_on: [ps-001, ps-004]
blockers: []
delivery: []
---

# ps-006: One-line setup and typed options (3.0)

## Outcome

WebSpark.Bootswatch 3.0 needs no companion package: one registration call configures everything, and
every documented option is real and typed. Closes the "Setup and configuration" gap and meets the
Vision's *Easy to use* success criterion.

## Current Reality

`AddBootswatchStyles()` throws unless `WebSpark.HttpClientUtility` is registered first. The package
description and the startup log require HttpClientUtility Polly settings. `BootswatchStartupValidation`
suggests `BootswatchOptions` and `CsvOutputFolder`, which nothing reads. After ps-004 the library no
longer uses the HTTP dependency at all.

## Scope and Independence

In scope:

- remove the `WebSpark.HttpClientUtility` dependency and the live-API code path;
- add a typed `BootswatchOptions` (at least the default theme, the allowed themes, and the default
  color mode) bound from configuration and code;
- make startup validation check only real options, and fail clearly on invalid values;
- remove the members marked obsolete in 2.x;
- write a 2.x to 3.0 migration guide and update the package description.

Out of scope: Blazor (medium term) and the custom theme extension point (medium term). The options
model must leave room for both.

Standalone: 3.0 is complete and releasable on its own; later items extend it additively.

## Future Health

Every breaking change is listed by the package validation from ps-001 against the 2.x baseline and
appears in the migration guide; nothing breaks by accident. Leave `IStyleProvider` and `StyleModel`
compatible unless a change is required and documented.

## Dependencies and Decisions

Depends on ps-001 (API baseline) and ps-004 (bundled catalog). Open decisions from the roadmap: the 2.x
support window, and whether any opt-in live catalog survives (the current plan drops it).

## Completion Expectations

A new Razor Pages app works with only the package installed and `AddBootswatchThemeSwitcher()` plus
`UseBootswatchAll()`. Every option is covered by tests. Package validation shows only the intended
breaking changes, each documented in the migration guide.
