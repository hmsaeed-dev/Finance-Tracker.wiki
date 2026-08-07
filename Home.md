# Finance Tracker Wiki
 
**Finance Tracker** is a fully offline, encrypted, single-user personal finance PWA — vanilla JavaScript, no framework, no build step. Built by Saeed (CS Student, UET Taxila).
 
This wiki documents the product thinking, architecture, security model, and design decisions behind it.
 
## Where do I want to go?
 
| I want to... | Go to |
|---|---|
| Understand what this app is and who it's for | [[Product-Vision]] |
| See the current feature set | [[Product-Vision]] |
| Understand how the code is structured (layers, state, module map) | [[Architecture]] |
| Understand *why* a technical choice was made | [[Architecture-Decisions]] |
| Understand the encryption and PIN security model | [[Security]] |
| Understand net worth / velocity / P&L formulas or brand terminology | [[Financial-Calculations]] |
| See the colour palette, type scale, and UI components | [[Design-System]] |
| See what shipped in each version | [[Changelog]] |
| See what's planned next | [[Roadmap]] |
 
## At a glance
 
- **Stack:** Vanilla JS (ES Modules), no bundler, no runtime dependencies
- **Storage:** localStorage + IndexedDB shadow, AES-GCM 256-bit encrypted
- **Hosting:** GitHub Pages, installable as a PWA on Android and iOS
- **Architecture:** 4-store MVC — see [[Architecture]]
---
*Personal Finance Command Center — v1.2.0*
 
