*Last updated: March 2026*
 
# Architecture
 
HMS Tracker is a 6-layer MVC application built entirely in vanilla JavaScript ES Modules — no framework, no build step, no runtime dependencies. The reasoning behind this choice is covered in [[Architecture-Decisions]] (ADR-001, ADR-008).
 
## Layers
 
```
┌─────────────────────────────────────────────────────┐
│  Layer 1 — index.html   (single entry point)        │
├─────────────────────────────────────────────────────┤
│  Layer 2 — main.js      (init, router, PIN, events) │
├─────────────────────────────────────────────────────┤
│  Layer 3 — pages/*.js   (MVC controllers)           │
├─────────────────────────────────────────────────────┤
│  Layer 4 — render.js    (DOM — no logic)            │
├─────────────────────────────────────────────────────┤
│  Layer 5 — stores/*.js  (MVC model, in-memory)      │
├─────────────────────────────────────────────────────┤
│  Layer 6 — data.js      (encrypt/decrypt/persist)   │
└─────────────────────────────────────────────────────┘
```
 
`utils.js` sits outside the stack — pure functions, no DOM, no store access. `state.js` holds the single shared in-memory store object (see [[Architecture-Decisions]] ADR-004 for why this replaced per-store loading).
 
## Module map
 
```
main.js
  ├── data.js ──────────── state.js
  ├── state.js
  ├── render.js ─────────── utils.js
  ├── router.js
  ├── stores/
  │   ├── assetsStore.js ── data.js, state.js, utils.js
  │   ├── transactionsStore.js
  │   ├── goalsStore.js
  │   └── settingsStore.js
  └── pages/
      ├── dashboard.js ──── stores/*, render.js, utils.js
      ├── portfolio.js
      └── expenses.js
```
 
**Rule:** stores never import other stores (see [[Architecture-Decisions]] ADR-006). Page controllers pass plain data objects to `render.js`.
 
## State & save flow
 
All four stores share one in-memory object via `state.js`:
 
```javascript
// state.js — the one source of truth
const _state = { stores: null, saveCallback: null };
 
export function getStores()    { return _state.stores; }
export function setStores(s)   { _state.stores = s; }
export function onSaveHook(fn) { _state.saveCallback = fn; }
export function fireSaveHook() { if (_state.saveCallback) _state.saveCallback(); }
```
 
Each store mutates its slice of `_state.stores` directly, then calls the debounced `persistStores()` from `data.js` (debounce reasoning: [[Architecture-Decisions]] ADR-010).
 
```
store.addCash()
  → mutates getStores().assets.cash
  → debouncedSave() after 600ms
  → persistStores()
      → aesEncrypt(masterKey, JSON.stringify(getStores()))
      → localStorage.setItem(STORAGE_KEY, blob)
      → idbPut(blob)  ← IndexedDB shadow
  → fireSaveHook()
      → render.saveStatus()
```
 
The full encryption pipeline (PBKDF2 → AES-GCM) is documented in [[Security]] rather than repeated here.
 
## Store contracts
 
| Store | Key methods |
|---|---|
| `assetsStore` | `addCash`, `addPhysicalItem`, `addInvestment`, `addLiability`, `remove`, `update`, `snapshotNetWorth` |
| `transactionsStore` | `addExpense`, `addIncome`, `addAdjustment`, `getAll(month?)`, `getMonthlyTotals` |
| `goalsStore` | `add`, `allocate`, `setAutoSweep`, `complete`, `update`, `remove`, `processAutoSweep` |
| `settingsStore` | `getRates`, `setRates`, `getTheme`, `setTheme`, `addSnapshot`, `getSnapshots` |
 
## Data schema
 
Every save is an AES-GCM encrypted blob. Decrypted, it has this envelope:
 
```json
{
  "version": "1.0",
  "lastUpdated": "2026-03-14T10:30:00.000Z",
  "stores": { ... }
}
```
 
`version` is checked on load; a mismatch triggers `migrateData()` plus a non-intrusive toast.
 
### `stores.assets`
 
```json
{
  "cash": [
    { "id": "abc123", "label": "HBL Savings", "amountPKR": 45000, "createdAt": "2026-03-01" }
  ],
  "physical": [
    { "id": "def456", "name": "Laptop", "purchasePKR": 120000, "currentPKR": 95000, "createdAt": "2025-12-01" }
  ],
  "investments": [
    { "id": "ghi789", "name": "BTC", "type": "crypto", "amountPKR": 85000, "amountUSD": 300, "purchasePKR": 70000, "createdAt": "2026-01-15" }
  ],
  "liabilities": [
    { "id": "jkl012", "label": "Loan from Uncle", "amountPKR": 20000, "createdAt": "2025-11-01" }
  ]
}
```
 
Investment types: `stock | crypto | fund | other`
 
### `stores.transactions`
 
```json
[
  { "id": "tx001", "type": "expense", "amount": 500, "category": "Food & Chai", "note": "Dinner", "date": "2026-03-14", "createdAt": "2026-03-14T18:30:00.000Z" },
  { "id": "tx002", "type": "income", "amount": 15000, "source": "Freelance", "note": "Logo design", "date": "2026-03-10", "allocation": { "type": "goal", "goalId": "goal001" }, "createdAt": "2026-03-10T09:00:00.000Z" },
  { "id": "tx003", "type": "adjustment", "amount": -5000, "note": "Correction", "date": "2026-03-12", "allocation": null, "createdAt": "2026-03-12T11:00:00.000Z" }
]
```
 
Expense categories: `Myself | Food & Chai | Education | Unexpected`
Income sources: `Pocket money | Freelance | Gift | Other`
 
### `stores.goals`
 
```json
[
  {
    "id": "goal001", "title": "MacBook Fund", "targetPKR": 350000, "savedPKR": 147000,
    "deadline": "2026-12-31", "type": "long",
    "autoSweep": { "percent": 20, "thresholdPKR": 5000 },
    "completed": false, "completedAt": null, "createdAt": "2026-01-01"
  }
]
```
 
Goal types: `short | long`
 
### `stores.settings`
 
```json
{
  "rates": { "usdPKR": 278.5, "lastUpdated": "2026-03-14" },
  "theme": "dark",
  "lastExportDate": "2026-03-10",
  "snapshots": [
    { "date": "2026-03-01", "valuePKR": 230000 },
    { "date": "2026-03-14", "valuePKR": 248500 }
  ]
}
```
 
`theme`: `dark | light`. `snapshots` holds the last 90 days (one per day, same-day overwrites) — this is what drives Capital Velocity and the sparkline; formulas are in [[Financial-Calculations]].
 
### Migration
 
```javascript
function migrateData(data) {
  const empty  = buildEmptyStores();
  const stores = data.stores || {};
  return {
    assets:       { ...empty.assets,    ...(stores.assets    || {}) },
    transactions: stores.transactions   || [],
    goals:        stores.goals          || [],
    settings:     { ...empty.settings,  ...(stores.settings  || {}) },
  };
}
```
 
## Routing
 
Hash-based routing (`/#dashboard`, `/#goals`) — chosen so the app deploys to GitHub Pages with zero server config. See [[Architecture-Decisions]] ADR-007.
 
---
**Related:** [[Architecture-Decisions]] · [[Security]] · [[Financial-Calculations]] · [[Product-Vision]]
 