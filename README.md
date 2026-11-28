# Dugar Portfolio (web app) v2.2.0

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
