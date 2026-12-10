---
id: bootswatch-test-suite
type: engineering-pattern
title: WebSpark.Bootswatch test suite
appliesTo:
  - WebSpark.Bootswatch.Tests/BootswatchStyleProviderTests.cs
  - WebSpark.Bootswatch.Tests/StyleCacheTests.cs
  - WebSpark.Bootswatch.Tests/StyleModelTests.cs
  - WebSpark.Bootswatch.Tests/FrameworkCompatibilityTests.cs
  - WebSpark.Bootswatch.Tests/WebSpark.Bootswatch.Tests.csproj
  - .github/workflows/dotnet.yml
  - .github/workflows/codeql.yml
  - .github/dependabot.yml
source_of_truth:
  - WebSpark.Bootswatch.Tests/WebSpark.Bootswatch.Tests.csproj
  - WebSpark.Bootswatch.Tests/BootswatchStyleProviderTests.cs
  - WebSpark.Bootswatch.Tests/StyleCacheTests.cs
  - WebSpark.Bootswatch.Tests/StyleModelTests.cs
  - WebSpark.Bootswatch.Tests/FrameworkCompatibilityTests.cs
links:
  references:
    - bootswatch-library
aliases:
  - unit tests
  - mstest
last_verified: 2026-12-09
---

# WebSpark.Bootswatch test suite

`WebSpark.Bootswatch.Tests` is an MSTest project (`net10.0`) with FluentAssertions. Run it with
`dotnet test WebSpark.Bootswatch.Tests/WebSpark.Bootswatch.Tests.csproj`.

## Build-time checks

- **Public API compatibility.** The library enables package validation against the last published
  release (`PackageValidationBaselineVersion` in `WebSpark.Bootswatch.csproj`). Because the project
  packs on build, `dotnet build` fails with a `CP` error on any unintended public API change. Move
  the baseline forward after each release.
- **Zero warnings.** CI builds Release with `-warnaserror`, so any compiler or NuGet audit warning
  (including a vulnerable-package warning) fails the build. Local builds don't use the flag.
- **Coverage.** CI (`.github/workflows/dotnet.yml`) collects Cobertura coverage with
  `coverlet.collector`, writes line and branch rates to the job summary, and uploads the report as an
  artifact. Coverage is reported, not gated.
- **Code scanning and dependencies.** CodeQL (`.github/workflows/codeql.yml`) scans C# and the
  library's JavaScript; Dependabot (`.github/dependabot.yml`) proposes NuGet and GitHub Actions
  updates weekly.

## Rules

- **Offline.** No test may call bootswatch.com or any other network service. Code that reaches
  the network through `IHttpRequestResultService` is tested with a hand-written fake that
  implements the interface and returns a canned `HttpRequestResult<T>` or throws. The project
  has no mocking library.
- **Behavior first.** Assert what a consumer observes, such as the order of returned theme names,
  rather than internal calls.

## Coverage

| File | What it proves |
|------|----------------|
| `BootswatchStyleProviderTests.cs` | API themes in API order with the built-in Yeti appended only when the API lacks Yeti; the API URL requested; fallback to Yeti alone on a non-OK status, a missing theme list, an `HttpRequestException`, or any other exception; `mom` and `texecon` resolve to Yeti, including while the API is unavailable; case-insensitive lookup; an empty model for a null, empty, or unknown name. |
| `StyleCacheTests.cs` | Mostly smoke tests: the cache constructs, returns a list, and returns a model for an unknown name before any load has run. After a load from a fixed provider, `GetStyle` resolves `mom` and `texecon` to Yeti. |
| `StyleModelTests.cs` | `StyleModel` constructs with default values and stores theme names. |
| `FrameworkCompatibilityTests.cs` | The target framework is correct, `StyleCache` constructs, and file providers work. |

Not covered: `StyleCache` loading and its wait timeouts, `BootswatchStartupValidation`,
`BootswatchThemeHelper`, the tag helper, and the static-file middleware.
