*Last updated: March 2026*

# Changelog

## v1.2.0 — March 2026 (System Refactoring & Optimization)

### Added
- **Factory Reset / Data Wipe** — double-confirmation reset clearing `localStorage` and the IndexedDB shadow store
- **Preset Amount Pills** — quick increment buttons (`+100`, `+500`, `+1,000`, `+5,000`) for fast amount entry in Quick Log
- **Goal Pace Calculation** — monthly required savings rate (`Pace: Rs X/mo`) badge on active goal cards
- **SVG Sparkline Area Fill** — gradient fill and end-point dot for the 30-day velocity trend
- **Tactile Touch Micro-Interactions** — press-scale transforms across cards and buttons
- **Copywriting & Branding Master Guide** — see [[Financial-Calculations]] for the current vocabulary matrix

### Fixed & Refactored
- **GitHub Pages PWA 404** — fixed `start_url` and `scope` relative-path resolution for repo subpaths
- **Portfolio Tab Routing Bug** — fixed sub-tab switching between Assets and Goals
- **Undefined Controller Reference** — resolved `ReferenceError: assetsPage is not defined` on page refresh
- **Zakat & Islamic Finance Feature Removal** — fully removed Zakat, Nisab, Hawl, Sadaqah, and Gold/Silver pricing tools, streamlining to a 4-store Personal Finance Command Center

## v1.0.0 — March 2026 (Initial Release)

### Added
- 4-store MVC architecture — `assetsStore`, `transactionsStore`, `goalsStore`, `settingsStore` (see [[Architecture]])
- AES-GCM 256-bit encryption, PBKDF2-SHA256 (100,000 iterations) PIN-based key derivation (see [[Security]])
- Auto-lock — `visibilitychange` + 5-minute inactivity timer
- PIN cooldown — 30 seconds after 3 failed attempts
- IndexedDB shadow — iOS WebKit localStorage eviction protection
- Capital Velocity — 30-day net worth delta / 30, shown as `Rs X/day`
- SVG sparkline — 30-day net worth trend on the dashboard
- SVG progress rings — goal completion rings on the dashboard
- Canvas bar chart — monthly spending breakdown by category, DPR-corrected
- Quick Log (FAB) — expense, income, adjustment in under 10 seconds
- Capital Allocation — allocate income/adjustments to goals, reserve, or reinvest
- Auto-Sweep — allocate X% of income above a threshold to a linked goal automatically
- Asset tracking — cash accounts, physical items, investments (stocks/crypto/funds), liabilities
- P&L indicators on physical items and investments
- Goal tracker — short/long-term goals, red/amber/green progress bars, days remaining
- Full JSON export/import — PIN-gated, dated filename, schema validation on import
- Daily reflection — 25 rotating prompts, rotating by day of year
- Dark mode first — deep navy + gold palette, light mode via CSS variable override
- Toast notifications — success/error/warning/info, auto-dismiss
- Save indicator — "Saved just now" in the navbar after every persist
- Service Worker — cache-first offline strategy
- PWA manifest — installable on Android (Chrome) and iOS (Safari)

### v1.0 build phases

The initial release was built in four phases: (1) project structure, CSS design system, PWA shell/manifest/service worker; (2) core JS — `utils.js`, `state.js`, `data.js`, `router.js`, and the four stores; (3) `render.js` and the three page controllers (dashboard, portfolio, expenses); (4) security and quality — AES-GCM PIN lock, GitHub Pages offline-cache fixes, Factory Reset, and the automated test suite (`netWorthCalc.test.js`, `currencyConverter.test.js`).

---
**Related:** [[Roadmap]] · [[Product-Vision]] · [[Architecture]]