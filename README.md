# Dugar Portfolio (web app) v2.1.0

Family portfolio tracker (stocks, MFs, FDs, PPF/EPF/NPS…). Static PWA: all data stays in the browser on the device.

## What's new in 2.1.0
- 13 themes (Settings › Appearance & behaviour).
- Back button option: go back to the previous screen and exit only from Home (default), press twice on Home to exit, or always exit.
- Dashboard tiles are tappable: Advances / declines opens the list of advancing and declining stocks (heatmap or colour list, default set in Settings); Dividends opens dividend earned by each share; Holdings and In profit open the filtered holdings list.
- Update button: Menu › Check for updates (also Settings and About). The app also checks `version.json` on its own.

## Releasing an update
1. Change the files.
2. Bump `APP_VERSION` in `js/app.js`, `VERSION` in `sw.js`, and `version` (+ notes) in `version.json` to the same number.
3. Commit / push. Installed apps show "Update available"; tapping Update now refreshes the app files (portfolio data is kept).
