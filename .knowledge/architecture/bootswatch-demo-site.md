---
id: bootswatch-demo-site
type: architecture
title: WebSpark.Bootswatch demo site
appliesTo:
  - WebSpark.Bootswatch.Demo/Program.cs
  - WebSpark.Bootswatch.Demo/Pages/**
  - WebSpark.Bootswatch.Demo/Services/**
source_of_truth:
  - WebSpark.Bootswatch.Demo/Program.cs
  - WebSpark.Bootswatch.Demo/Pages/Shared/_Layout.cshtml
  - WebSpark.Bootswatch.Demo/Services/VersionService.cs
links:
  references:
    - bootswatch-library
aliases:
  - demo app
  - demo site
last_verified: 2026-12-09
---

# WebSpark.Bootswatch demo site

`WebSpark.Bootswatch.Demo` is a Razor Pages app that consumes the library through a project
reference and shows it working. It is not packaged; it is the public demo of the package.

## Wiring (`Program.cs`)

- Registers `IHttpRequestResultService` directly as the scoped `HttpRequestResultService`
  instead of calling `AddHttpClientUtility()`. That satisfies the registration check in
  `AddBootswatchStyles()`.
- Calls `AddBootswatchThemeSwitcher()` and `AddHttpContextAccessor()` (the tag helper needs the
  accessor), then `UseBootswatchAll()` before its own `UseStaticFiles()`, which is the order the
  library requires.
- Adds hosting concerns that are demo-specific, not library behavior: Brotli and Gzip response
  compression, response caching, HSTS, security headers with a Content Security Policy that
  allows `https://cdn.jsdelivr.net` for theme CSS and fonts, a `/health` endpoint, and a
  middleware that logs requests and 404s for `bootstrap.min.css`.
- `VersionService` supplies version details for the layout footer.

## Pages

| Page | Shows |
|------|-------|
| `Index` | Landing page and overview |
| `WebSparkBootswatch` | Library features and setup |
| `ThemeSwitcherExample` | The theme switcher in use |
| `Components`, `Accordion`, `CardLayout`, `FormsControls`, `GridSystem` | Bootstrap components rendered under the selected theme |
| `Privacy`, `Error` | Standard Razor Pages scaffolding |

Each page model is a thin `PageModel`; behavior lives in the library and the shared
`_Layout.cshtml`, which applies the selected theme and color mode.

The demo has no automated tests. It is verified by running it and switching themes.
