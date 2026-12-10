# Vision: WebSpark.Bootswatch

## Product Purpose

Give any ASP.NET Core application professional, switchable Bootstrap theming in minutes, safely:
no runtime downloads, nothing unverified. The package itself is a model of how a well-built .NET
library should look.

## Target Users and Outcomes

.NET developers building MVC, Razor Pages, or Blazor applications. They install one package, add one
registration line, and their users can choose a theme and a light or dark color mode that is
remembered between visits.

## Defining Attributes

- **Safe**: every theme's CSS ships inside the package. The application makes no network calls to
  third parties, and every asset is version-pinned.
- **Fully validated**: every public behavior is covered by tests, public API compatibility is checked
  in CI, and builds are warning-free and reproducible.
- **Up to date**: supports every .NET version Microsoft supports, and ships new Bootswatch releases
  promptly.
- **Easy to use**: no companion packages to install, sensible defaults, and every documented option
  works.
- **Demonstrates best practices**: the demo site and the repository are examples worth copying:
  security headers, accessibility, CI, and release process.

## Essential Capabilities

- The full Bootswatch catalog plus custom themes, served locally from the package.
- Theme and color-mode switching that works with every theme.
- Typed configuration options, such as the default theme and the allowed themes.
- A Razor tag helper and a Blazor component for the theme switcher.
- An extension point for teams to add their own themes.

## Explicit Exclusions

- No theme designer and no SCSS compilation.
- Bootstrap 5.x only; no other Bootstrap major versions and no non-Bootstrap CSS frameworks.
- No runtime downloads of themes, catalogs, or fonts.

## Success Criteria

- Setup is one registration line, with no other package to install or register.
- Zero runtime network calls made by the library.
- Every theme renders correctly in both light and dark color modes.
- CI is green on every supported .NET version, with zero warnings.
- A new Bootswatch release ships within one package release.
- No breaking change ever ships outside a major version.

## Nonnegotiable Constraints

- Semantic versioning: breaking changes only in a major version, with a documented migration path.
- Bundled Bootswatch assets respect their MIT license and carry attribution.
