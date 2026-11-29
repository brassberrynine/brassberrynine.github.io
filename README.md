# Dugar Portfolio (web app) v2.4.0

Family portfolio tracker (stocks, MFs, FDs, PPF/EPF/NPS…). Static PWA: all data stays in the browser on the device.

## What's new in 2.1.0
- 13 themes (Settings › Appearance & behaviour).
- Back button option: go back to the previous screen and exit only from Home (default), press twice on Home to exit, or always exit.
- Dashboard tiles are tappable: Advances / declines opens the list of advancing and declining stocks (heatmap or colour list, default set in Settings); Dividends opens dividend earned by each share; Holdings and In profit open the filtered holdings list.
- Update button: Menu › Check for updates (also Settings and About). The app also checks `version.json` on its own.

## What's new in 2.4.0
- **Company names instead of ISINs / numbers.** Holdings imported with only an ISIN or a numeric code (e.g. NLC India from an Upstox / broker statement, `INE589A01014` or `513683`) are shown by company name everywhere: holdings (list and combined view), dashboard tiles and treemap, advances / declines, heatmaps, reports, insights and analysis. Order: the name in the import file → names already resolved on the device (`state.names`, kept in backups) → a small built-in ISIN / BSE-code list (`Core.KNOWN_NAMES` in `js/core.js`) → the name from the price quote → a Yahoo Finance search by ISIN / code (needs network; at most 15 lookups per refresh, a miss is retried after 24 h). The ISIN stays visible as secondary detail.
- **Market indices heatmap.** Nifty 50, Sensex, Bank Nifty and the other benchmark and sector indices are shown as a heatmap tile grid (green / red intensity by today's % change, same colour scale as the advances / declines heatmap; full colour at ±2 %, India VIX coloured inversely). Benchmarks first, sectors sorted by move, up / down count, legend; tap a tile for level and previous close. On the dashboard, Reports › Heatmaps and Analysis › Sector-wise.
- **Exit confirmation is enforced.** On the Home dashboard, back always shows a Yes / No dialog "Exit Dugar Portfolio?" (browser, installed PWA and Android app). The older back-button choices (exit without asking, press twice, always exit) are retired and existing settings are migrated. Menu › Exit app asks the same. Back while the dialog is open = No.
- **Three layouts** (Settings › Appearance & behaviour › Layout, separate from colour themes, saved on the device): *Classic* (as before), *Compact* (dense lists, smaller cards, 4-across KPIs, tighter tables), *Cards / grid* (big tile dashboard with quick-access tiles, rounded large KPI tiles, bottom navigation bar; the side menu becomes a pop-out "More").
- **"Dugar Family" splash** for about 1.5 s when the app starts (app icon, current theme colours, fades out, tap to skip).

## Releasing an update
1. Change the files.
2. Bump `APP_VERSION` in `js/app.js`, `VERSION` in `sw.js`, and `version` (+ notes) in `version.json` to the same number.
3. Commit / push. Installed apps show "Update available"; tapping Update now refreshes the app files (portfolio data is kept).

## What's new in 2.3.0
- Back on Home asks before exiting (default; Settings › Back button).
- Import: asks whose holdings and which account, reads holder / PAN / client ID / as-on date from the file, shows differences and applies the latest. Upstox xlsx and Mehta Equities PDF (rotated pages) parsed; rows without a symbol keep the statement price.
- Settings › Brokers, banks & accounts.
- Holdings: Unlisted, delisted & zero-value section; per-stock Listing status.
- Advances / declines column list; dashboard allocation chips.

## What's new in 2.2.0
- Profiles (menu): per-person name, DOB, PAN, Aadhaar, banks; Scan PAN / Aadhaar fills them from a photo.
- FD scan: PDF / photo of an FD receipt fills bank, principal, rate, dates, FD no., maturity amount. OCR runs on the device (lib/ocr, tesseract.js). Receipt saved to Documents › FD receipts.
- FD maturity reminders (Settings): dashboard card, notifications, .ics / Google Calendar.
- Documents (menu): folders for FD receipts, ID proofs, etc.
- Analysis (menu): sector-wise (Yahoo sector data, editable), industry, concentration, asset mix by person, FD ladder + ₹5 L DICGC check, income, tax view.
