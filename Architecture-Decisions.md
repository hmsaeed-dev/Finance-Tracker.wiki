*Last updated: March 2026*

# Architecture Decisions

Architecture Decision Records (ADRs) for HMS Tracker. Each records a choice, its rationale, and its accepted trade-offs. See [[Architecture]] for how these decisions play out in the actual module structure.

## ADR-001: Vanilla JS over React/Vue

**Status:** Accepted

**Context:** Needed to choose a frontend approach for a single-user offline PWA.

**Decision:** Vanilla JavaScript ES Modules. No framework, no build step.

**Rationale:**
- Zero runtime bundle — loads instantly on 3G
- No dependency vulnerabilities, no npm audit alerts, no breaking upgrades
- ES Modules are natively supported in all modern browsers
- Full control over the DOM — no virtual DOM overhead for a data-heavy app
- Consistent with an existing pattern the author already knew

**Consequences:** More boilerplate for DOM updates, but `render.js` centralizes this cleanly (see [[Architecture]]).

## ADR-002: AES-GCM over simpler encryption

**Status:** Accepted

**Context:** Personal finance data needs strong encryption at rest.

**Decision:** Web Crypto API — PBKDF2-SHA256 (100k iterations) + AES-GCM 256-bit.

**Rationale:**
- AES-GCM is authenticated encryption — detects tampering
- Built into every modern browser, no library needed
- 100k PBKDF2 iterations makes PIN brute-force computationally expensive
- Industry standard — same scheme used by 1Password, Bitwarden

**Consequences:** Async-only API — all crypto calls must be awaited. Forgotten PIN = unrecoverable data, by design. Full implementation: [[Security]].

## ADR-003: localStorage + IndexedDB dual storage

**Status:** Accepted

**Context:** iOS Safari aggressively evicts localStorage after ~7 days of inactivity.

**Decision:** localStorage as primary, IndexedDB as shadow copy. Every save writes to both.

**Rationale:**
- localStorage is well-supported and simple
- IndexedDB is preserved longer on iOS and survives eviction cycles
- Silent fallback: if the localStorage blob is missing on load, try IDB

**Consequences:** Every save has a second async IDB write. Low overhead — the blob stays under 100KB even with years of data. Failures are silent (`catch(() => {})`) so they never block the save flow.

## ADR-004: Shared state.js over per-store localStorage reads

**Status:** Accepted

**Context:** The original design had each store calling `loadStores()` (decrypt) before every save — a full AES-GCM decrypt on every debounced save, even for small changes.

**Decision:** A single shared in-memory object in `state.js`. All stores mutate their slice directly; `persistStores()` encrypts the whole object once.

**Rationale:**
- Eliminates N decryptions per session — only one, on unlock
- Simpler store code — stores just mutate and call `save()`
- Single source of truth makes debugging easier

**Consequences:** All stores must import from `state.js`. The entire stores object is re-encrypted on every save, not just the changed slice — acceptable since the blob is small.

## ADR-005: Canvas for the bar chart (one exception)

**Status:** Accepted

**Context:** The spending breakdown chart needs to render category bars with labels. SVG is used everywhere else in the app.

**Decision:** Canvas 2D for the monthly spending bar chart in `expenses.js`.

**Rationale:**
- Canvas performs better for dense bar charts with frequent redraws
- Wrapped in `requestAnimationFrame` — never blocks the main thread
- DPR-corrected for retina displays
- Cached for the last 6 months to avoid redrawing on navigation

**Consequences:** One non-SVG render path, documented here as a deliberate, justified exception.

## ADR-006: Modular store isolation

**Status:** Accepted

**Context:** The model layer manages several domain entities — assets, transactions, goals, settings.

**Decision:** Four isolated stores (`assetsStore`, `transactionsStore`, `goalsStore`, `settingsStore`) with zero cross-store dependencies.

**Rationale:**
- High cohesion, strict separation of concerns
- Each store is independently testable
- Page controllers handle multi-domain aggregation safely, rather than stores querying each other

**Consequences:** Page controllers aggregate across stores instead of stores querying each other directly.

## ADR-007: Hash routing over the History API

**Status:** Accepted

**Context:** GitHub Pages serves static files; the History API needs server-side redirect rules (all 404s → index.html), which GitHub Pages doesn't offer.

**Decision:** Hash-based routing (`/#dashboard`, `/#goals`, etc.).

**Rationale:**
- Zero server config required
- Works on GitHub Pages out of the box
- Deep links still work (`https://user.github.io/hms-tracker/#portfolio`)

**Consequences:** URLs contain `#` — less clean than `/goals`, but acceptable for a personal app.

## ADR-008: Single index.html, no bundling

**Status:** Accepted

**Context:** Some PWA boilerplates use Vite/Webpack to bundle and tree-shake.

**Decision:** No bundler. A single `index.html` loads all CSS via `<link>` and JS via `<script type="module">`.

**Rationale:**
- No build step means no CI/CD, no `node_modules` in the repo
- Instant deploy: `git push` → live on GitHub Pages in ~60 seconds
- Native ES module imports are fast enough for a single-user app
- Full source transparency — anyone can read the code directly

**Consequences:** No tree-shaking, no minification — acceptable, since total JS is ~50KB unminified.

## ADR-009: 4-digit PIN, not a password

**Status:** Accepted

**Context:** The app needs frictionless unlock on mobile while still protecting sensitive data.

**Decision:** 4-digit numeric PIN with a 3-attempt cooldown.

**Rationale:**
- One-handed unlock on mobile
- Custom keypad avoids keyboard autocomplete/autofill leaking the PIN
- 100k PBKDF2 iterations compensates for the small keyspace
- 30-second cooldown after 3 failures makes automated on-device attacks impractical

**Consequences:** Only 10,000 possible PINs — not sufficient against a determined adversary with physical device access and offline attack capability, but acceptable for a personal app where the attacker would need to extract and crack an AES-256 blob first. Full threat model: [[Security]].

## ADR-010: Debounced saves (600ms) over immediate saves

**Status:** Accepted

**Context:** AES-GCM encryption is async and adds ~10–50ms overhead; saving on every keystroke would be perceptibly slow.

**Decision:** 600ms debounced save after the last mutation in a batch.

**Rationale:**
- 600ms is imperceptible lag after a user taps "Save"
- Multiple rapid mutations (e.g. allocating to several goals) collapse into one save
- The save indicator ("Saved just now") reassures the user the write happened

**Consequences:** A crash within the 600ms window loses the last mutation — an acceptable risk since users aren't typing continuously.

---
**Related:** [[Architecture]] · [[Security]] · [[Product-Vision]]