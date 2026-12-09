---
id: ps-002
title: Custom themes with working color modes
status: proposed
order: 20
depends_on: []
blockers:
  - Decide whether mom and texecon stay in the core package (roadmap Open Decisions)
delivery: []
---

# ps-002: Custom themes with working color modes

## Outcome

The `mom` and `texecon` themes are built on the current Bootswatch 5.3.x line and respond to the
library's light/dark toggle. Closes the "Custom themes" gap. This is the only near-term increment that
fixes a user-visible defect.

## Current Reality

Both `wwwroot/style/*/css/bootstrap.min.css` files declare Bootswatch v5.1.3, which predates Bootstrap
5.3 `data-bs-theme` color modes. `bootswatch-theme-switcher.js` toggles `data-bs-theme`, so the toggle
likely has no effect on these themes. Each theme also ships a ~1.5 MB `background.jpg`.

## Scope and Independence

In scope: rebuild both themes on Bootswatch 5.3.x with color-mode support; confirm the toggle works
on both; optimize their images.

Out of scope: rendering checks for the full catalog (medium term); moving the themes to another
package (an Open Decision; if they move, this PS applies to wherever they land).

Standalone: ships as a 2.x patch or minor with no API change.

## Future Health

Rebuild from source variables if they exist, so later Bootswatch updates are repeatable rather than
hand-edited.

## Dependencies and Decisions

Blocked on the decision about where the custom themes live.

## Completion Expectations

Both themes render correctly in light and dark mode in the demo, and the package is smaller. It must
show whether a Bootswatch rebuild alone gives working dark mode, or whether custom rules need dark
variants. That answer informs the medium-term rendering checks.
