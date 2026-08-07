*Last updated: March 2026*
 
# Product Vision
 
## What it is
 
HMS Tracker is a personal finance OS built for disciplined capital management and net worth tracking. It's offline-first, encrypted on-device, and requires no cloud account. It tracks cash, bank balances, physical items, stock and crypto investments, and financial goals in a single interface — no spreadsheets, no third-party tracking.
 
**Target user:** one person — the app is built for speed, security, and long-term durability rather than multi-user scale.
 
## Design philosophy
 
Most finance apps treat money as a passive ledger. HMS Tracker treats it as active capital — every rupee is a resource to be deployed intentionally. The product's brand axiom:
 
> *"Money is not merely spent; it is capital deployed with clear intention. Wealth is built through disciplined asset allocation and daily execution."*
 
This shows up directly in the interface language: *Capital Deployed* instead of *Expense*, *Your Capital Today* instead of *Balance*, *Capital Velocity* instead of *Daily Change*. The full mapping between standard finance terms and brand copy lives in [[Financial-Calculations]].
 
## Feature set (v1.2)
 
| Area | Feature |
|---|---|
| Net worth | Live calculation — assets minus liabilities, see [[Financial-Calculations]] |
| Momentum | Capital Velocity — `+Rs X/day`, 30-day snapshot delta |
| Logging | Quick Log (FAB) — expense, income, or adjustment in under 10 seconds |
| Allocation | Capital Allocation modal — route income/adjustments to goals, reserve, or reinvest |
| Goals | Short/long-term targets, progress bars, Auto-Sweep allocation rules, pace calculation |
| Assets | Cash, physical items, investments (stocks/crypto/funds), liabilities — with P&L on physical/investment items |
| Security | AES-GCM 256-bit encryption, PIN lock, auto-lock — see [[Security]] |
| Data | Full JSON export/import, schema versioning, Factory Reset |
| Offline | Service Worker caching, installable PWA (Android + iOS) |
| Visuals | SVG sparkline (net worth trend), SVG progress rings (goals), Canvas bar chart (spending by category) |
| Reflection | 25 rotating daily prompts |
 
For the reasoning behind specific technical choices (e.g. why vanilla JS, why a 4-digit PIN), see [[Architecture-Decisions]].
 
## Why these choices
 
- **Offline-first, zero server:** no sync, no telemetry, no account — all computation and storage happens on-device.
- **No framework, no build step:** the app should load instantly, have zero dependency risk, and remain fully readable as plain source. See [[Architecture]] for how this plays out structurally.
- **Encrypted by default:** personal financial data warrants real cryptography (PBKDF2 + AES-GCM), not an obfuscated app lock. See [[Security]].
---
**Related:** [[Architecture]] · [[Architecture-Decisions]] · [[Financial-Calculations]] · [[Roadmap]]