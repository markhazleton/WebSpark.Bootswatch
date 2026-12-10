---
id: bootswatch-library
type: architecture
title: WebSpark.Bootswatch library architecture
appliesTo:
  - WebSpark.Bootswatch/BootswatchExtensions.cs
  - WebSpark.Bootswatch/Model/**
  - WebSpark.Bootswatch/Provider/**
  - WebSpark.Bootswatch/Services/**
  - WebSpark.Bootswatch/Helpers/**
  - WebSpark.Bootswatch/TagHelpers/**
  - WebSpark.Bootswatch/Components/**
  - WebSpark.Bootswatch/wwwroot/js/**
source_of_truth:
  - WebSpark.Bootswatch/BootswatchExtensions.cs
  - WebSpark.Bootswatch/Provider/BootswatchStyleProvider.cs
  - WebSpark.Bootswatch/Provider/ThemeAliases.cs
  - WebSpark.Bootswatch/Services/StyleCache.cs
  - WebSpark.Bootswatch/Services/BootswatchStartupValidation.cs
  - WebSpark.Bootswatch/Helpers/BootswatchThemeHelper.cs
  - WebSpark.Bootswatch/TagHelpers/BootswatchThemeSwitcherTagHelper.cs
  - WebSpark.Bootswatch/Model/IStyleProvider.cs
  - WebSpark.Bootswatch/Model/StyleModel.cs
  - WebSpark.Bootswatch/Model/BootswatchStyle.cs
  - WebSpark.Bootswatch/Model/Bootswatch.cs
  - WebSpark.Bootswatch/wwwroot/js/bootswatch-theme-switcher.js
links:
  references:
    - bootswatch-test-suite
    - bootswatch-demo-site
aliases:
  - theme switcher
  - style provider
  - style cache
  - bootswatch themes
last_verified: 2026-12-10
---

# WebSpark.Bootswatch library architecture

WebSpark.Bootswatch is a Razor Class Library (`net10.0`, strong-name signed) that gives an
ASP.NET Core app a catalog of Bootstrap 5 themes and a client-side theme switcher. It
depends on `WebSpark.HttpClientUtility` for the outbound call to the Bootswatch API.

## Public contracts (`Model/`)

| Type | Role |
|------|------|
| `IStyleProvider` | `GetAsync()` returns all themes; `GetAsync(string name)` returns one theme. |
| `StyleModel` | The theme record consumers see: `name`, `description`, `thumbnail`, `preview`, `css`, `cssMin`, `cssCdn`, `less`, `lessVariables`, `scss`, `scssVariables` (all nullable strings, lowercase names). |
| `BootswatchStyle` | One theme as returned by the Bootswatch API; same field set as `StyleModel`. |
| `BootswatchResponse` | The API envelope: `version` and `themes` (`List<BootswatchStyle>?`). |
| `BootswatchTheme`, `Theme` | Alternative API shape that also carries RTL CSS fields. Not used by the provider. |

The lowercase property names mirror the Bootswatch JSON and are part of the public API, so
renaming them is a breaking change.

## Theme catalog

`BootswatchStyleProvider` (registered **scoped** as `IStyleProvider`) builds the catalog:

1. It requests `https://bootswatch.com/api/5.json` through `IHttpRequestResultService` and
   returns the API themes in API order. The request asks for a 20-minute cache
   duration, but that only takes effect if the registered `IHttpRequestResultService` caches
   (the demo registers the plain, non-caching `HttpRequestResultService`). In practice
   `StyleCache` loads the catalog once per process either way.
2. If the response is not `200 OK`, has no theme list, or the call throws, it logs and
   continues with no API themes. A failed API call never surfaces to the caller.
3. If no theme named Yeti is in the list (case-insensitive), it appends a built-in Yeti entry
   pinned to Bootswatch 5.3.8 on jsDelivr. Yeti is therefore always in the catalog, and is the only
   theme when the API is unavailable.

The library ships no theme CSS of its own.

**Removed theme names.** `ThemeAliases` maps names of themes the package no longer ships to their
replacement: `mom` and `texecon` (removed in 2.6.0) resolve to Yeti, case-insensitively. Both
`GetAsync(name)` and `StyleCache.GetStyle(name)` resolve the alias before looking the name up, so
a stored theme cookie with a removed name still gets a working theme.

`GetAsync(name)` matches names case-insensitively and returns an empty `StyleModel` (all fields
null) for a null, empty, or unknown name.

## Style cache

`StyleCache` is a **singleton** that holds the catalog in frozen collections:

- `StartInitialization()` starts one background load (guarded so it runs only once). The load
  resolves `IStyleProvider` from a new scope, because the provider is scoped.
- `GetAllStyles()` returns the cached list. If the first load is still running it waits up to
  3 seconds, then returns whatever is cached (an empty list before the first load completes).
- `GetStyle(name)` resolves removed theme names (see above), looks names up case-insensitively,
  waits up to 1 second if the first load is still running, and returns an empty `StyleModel` when
  nothing matches.
- The cache loads once per process; it does not refresh on a timer.

## Registration and middleware (`BootswatchExtensions`)

| Method | Effect |
|--------|--------|
| `AddBootswatchStyles()` | Throws `InvalidOperationException` with setup instructions if `IHttpRequestResultService` is not already registered; otherwise adds `HttpClient` and the scoped `IStyleProvider`. |
| `AddBootswatchStylesWithCache()` | The above plus the singleton `StyleCache`. |
| `AddBootswatchThemeSwitcher()` | The above plus the `BootswatchStartupValidation` hosted service and the library assembly as an MVC application part. The recommended entry point. |
| `UseBootswatchStyleCache()` | Starts the background cache load. |
| `UseBootswatchStaticFiles()` | Serves the library's embedded resources at `/_content/WebSpark.Bootswatch`. CSS and JS get `Cache-Control: public, max-age=31536000, must-revalidate`; other files get `max-age=86400`. Every response carries `X-Served-By: WebSpark.Bootswatch.EmbeddedFileProvider`. |
| `UseBootswatchAll()` | `UseBootswatchStyleCache()` then `UseBootswatchStaticFiles()`. Must run before the app's own `UseStaticFiles()`. |

Registration order matters: the HttpClientUtility services must be registered before any
`AddBootswatch*` call, or startup fails with the exception above.

## Startup validation

`BootswatchStartupValidation` runs once at host start and only **logs**; it never stops the
app. It warns when `CsvOutputFolder` is missing, when the `HttpRequestResultPollyOptions`
section is missing, or when that section lacks `MaxRetryAttempts` or `RetryDelaySeconds`. It
logs an informational message when `BootswatchOptions` is missing. The library itself reads
none of these values; they configure WebSpark.HttpClientUtility or are advisory.

## Theme switcher

- **Server side.** `BootswatchThemeHelper` reads the `bootswatch-theme` cookie (default
  `"default"`) and the `bootswatch-color-mode` cookie (default `"light"`). `GetThemeUrl` returns
  the theme's `cssCdn`, or the app's own Bootstrap path for `"default"` or an unknown theme.
  `GetThemeSwitcherHtml` renders a color-mode button and a dropdown with one item per cached
  theme, HTML-encoding each name and URL and marking the current theme `active`.
  `GetHtmlAttributes` returns `lang="en"` and `data-bs-theme` set to the color mode.
- **Tag helper.** `<bootswatch-theme-switcher>` renders that HTML in place of the tag, and
  renders nothing when there is no current `HttpContext`. It needs `IHttpContextAccessor`
  registered by the app.
- **Razor components.** `Components/ThemeSwitcher.cshtml` and `Components/BootswatchLayout.cshtml`
  are embedded views; `Samples/BootswatchLayout.cshtml` ships in the package as a layout example.
- **Client side.** `wwwroot/js/bootswatch-theme-switcher.js` swaps the theme stylesheet `href`
  when a dropdown item is clicked, toggles `data-bs-theme` on `<html>`, and stores both choices
  in 30-day `path=/` cookies (`bootswatch-theme`, `bootswatch-color-mode`) that the server reads
  on the next request.

## Evidence

The catalog merge, the fallback, and name lookup are covered offline by
`WebSpark.Bootswatch.Tests/BootswatchStyleProviderTests.cs`; see `bootswatch-test-suite`.
The cache, startup validation, helper, and tag helper have only smoke coverage or none.
