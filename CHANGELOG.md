# Dugar Portfolio 2.6.0 (from 2.5.0)

Data compatibility: STATE_VERSION stays **2** (all additions are optional settings: `lockOnOpen`, `cardCls`,
object-form `sectorOverride`). 2.5.0 data, older v1 data and old backups load and migrate exactly as before
(the `fp_state_v1_pre2` safety copy is still made). API keys, the biometric record and Dropbox access live in
separate local keys (`fp_secure_v1`, `fp_bio_v1`, `fp_dbx_on`), outside the portfolio state.

## New files
| File | What |
|---|---|
| `js/secure.js` | AES-256-GCM + PBKDF2-SHA256 (310k) encryption, passphrase envelopes for encrypted backups (gzip before encryption), API-key vault (random data key wrapped by the passphrase and optionally by a fingerprint-derived key via WebAuthn PRF), WebAuthn platform authenticator enrol / verify (userVerification `required`; challenge, origin, rpId hash, UP+UV flags and signature checked on the device) |
| `js/livedata.js` | Live quotes with the user's keys: ICICI Breeze (daily session exchange, checksum signed on the device), NSE via relay, BSE direct-then-relay, custom JSON API; Dropbox transport (PKCE OAuth with the user's own app key or pasted token; upload / list / download in the app folder) |
| `js/sectors.js` | Bundled sector + industry map for ~680 NSE/BSE symbols, company-name aliases (for ISIN / BSE-code holdings) and keyword fallback; mutual-fund category classifier (equity / debt / hybrid / gold / international + sub-category) |
| `relay/worker.js` | Cloudflare Worker relay: origin allow-list (brassberrynine.github.io) + `X-Relay-Token`; Breeze customerdetails + quotes (GET-with-body over a TLS socket, checksum per spec, optional relay-side signing), NSE cookie warm-up, BSE referer, allow-listed `/proxy` |
| `relay/README.md` | Free deploy steps, app setup, Breeze daily session, limits |
| `CHANGELOG.md` | This file |

## Changed files
| File | Changes |
|---|---|
| `js/app.js` | APP_VERSION 2.6.0 · Security sheet: fingerprint / Face ID toggle (PIN required, PIN always works), "Ask when the app opens" lock screen (also after 5 min in background, cannot be dismissed with back), PIN-only confirmation for change/remove · PIN prompt with fingerprint button + auto-try · passphrase prompt · new **API keys & live data** screen (add/edit/delete/enable/order/test keys with provider, label, key, secret, session token, client code, relay URL, relay token, expiry, notes, symbol map, persons it serves) · live refresh with keys runs alongside Yahoo/NAVs, then the public NSE/BSE routes; price tags show "(Breeze)" etc. · Privacy, backup & restore: encrypted `.dpbk` download/share, Dropbox connect/back up/restore/disconnect, restore accepts encrypted files (and an included key vault) · 4 new themes (Neon pulse, Midnight dial, Violet night, Soft indigo); "System" renamed "Classic (as before)" and stays the default · Asset-type filter (All / Stocks / Mutual funds / FDs) in the side menu and header picker, combined with the person/folder filter · per-card class chips on Allocation by folder, Allocation · Sector/Industry/Person/Broker…, Top holdings (top holdings now include funds and FDs) · sector lookup order: your choice > bundled map > Yahoo > name keywords; funds by category, FDs and other assets get their own slices; "✎ Set a stock's sector" (sector + industry) on the dashboard card and in each stock sheet · Delete-all also clears the key vault and biometric record |
| `js/core.js` | `summarize()` accepts `opts.cls` (asset-class view filter) and exports `viewClass`; FD principal written with commas (e.g. "5,00,000") no longer counts as ₹0; FD value NaN-safe |
| `js/charts.js` | Theme-driven ring donut (rounded segments on a track) and glow for donuts and line charts (`--donut`, `--chart-glow`); Classic unchanged |
| `css/app.css` | The 4 designer themes (variables, gradient hero/cards/headers, glow bars, rounded radii, neumorphic Soft indigo); asset-type chips; lock screen; API-key cards; passphrase prompt |
| `index.html` | New menu item "API keys & live data"; loads `js/secure.js`, `js/sectors.js`, `js/livedata.js` |
| `sw.js` | Cache `fp-web-v2.6.0`; new scripts added to the precached app shell |
| `version.json` | 2.6.0 + release notes |

Unchanged: `manifest.webmanifest`, `js/vault.js`, `js/analytics.js`, `js/net.js`, `lib/*`, `icons/*`, `img/*`.
