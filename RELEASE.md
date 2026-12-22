> v0.2.0 ~ "Vehicle Rentals in the window UI"

# v0.2.0 — Vehicle Rentals in the window UI

---
## New

### Windows and the dock
- **Rentals' pages are in the canvas dock flyout**, grouped as Operations, Resources, Analytics and Settings. The classic sidebar is shown only outside the canvas.
- **The availability calendar is a window**: its period, view and **+ New rental** sit in the window bar. A chosen period or a block opens a sheet over the calendar with the vehicle in its header and the rent and block choices below.
- **Today and Reports** are windows too: Today's date, refresh and + New rental sit in the window bar, and each page scrolls inside its window.
- A rental's sheet names the rental in the crumb and the window instead of "Details".
- The Rentals and Renters status tabs sit beside the title, so + New rental is no longer pushed off a narrow window.

### Settings
- **Rentals settings** is a settings page in its own window: sections of rows with tooltips and short help, units beside the numbers, and a **Kilometres · Miles** choice. The settings bar saves and discards; the Save button remains in the classic layout.

### Look and feel
- Rentals uses the console's `--fb` design tokens in pages, sheets, the calendar and widgets, in light and dark.
- Every text field has a placeholder, and fields named by the server show their label.

---
## Fixed

- **Amounts in currencies without decimals** (JPY, MNT, …) are no longer divided by a hundred, on screen and in report spreadsheets.
- Table cells stay on one line: a vehicle's plate, a charge's type and quantity and a price line's quantity follow after a dot and truncate.

---
## Upgrading

- Requires **Fleetbase console v0.10.0** or later: `@fleetbase/ember-core` and `@fleetbase/ember-ui` **^0.5.0**, **fleetbase/core-api ^2.1.0**, and **fleetbase/fleetops-api ^0.7.4 or ^0.8.0** (Fleet-Ops v0.8.0 is the matching release).
- No migrations and no configuration changes.

---
## Need help?
- [GitHub Discussions](https://github.com/fleetbase/fleetbase/discussions)
- [Discord](https://discord.gg/HnTqQ6zAVn)
---
