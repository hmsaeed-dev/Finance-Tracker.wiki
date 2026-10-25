*Last updated: March 2026*

# Product & Engineering Roadmap

This document outlines the forward-looking milestone scope for HMS Tracker. For completed features and historical version milestones, refer to the [[Changelog]].

---

## 1. Version Milestones

| Milestone | Target Status | Engineering Scope & Deliverables |
|---|---|---|
| **v1.2 (Current)** | **Production** | Core 4-store MVC architecture, AES-GCM 256-bit encryption with PBKDF2 PIN derivation, 100% offline PWA caching, live GitHub Pages deployment, net worth calculations, goal tracking with Auto-Sweep, and SVG visual sparklines. |
| **v1.3 (Upcoming)** | **Planned** | **Web Worker Cryptography:** Offload PBKDF2 key derivation and bulk JSON re-encryption to a background Web Worker to eliminate UI thread micro-stutters during heavy saves.<br>**Category Analytics:** Monthly spending breakdown bar charts with trend comparisons.<br>**6-Digit Passphrase Option:** Extend key derivation beyond 4-digit numeric PINs for users requiring hardened security. |
| **v2.0 (Long-Term)** | **Evaluated** | **Encrypted Cloud Vault Backup:** Gated export to Google Drive / WebDAV with client-side zero-knowledge encryption.<br>**Multi-Device Peer Sync:** Peer-to-peer or zero-knowledge relay synchronization without relying on unencrypted third-party servers.<br>**Biometric WebAuthn:** Platform authenticator integration (TouchID / FaceID / Windows Hello) as a secondary unlock factor. |

---

## 2. Architectural Boundaries & Non-Negotiables

> [!IMPORTANT]
> The introduction of multi-device synchronization in future milestones must never compromise the client-first security model:
> 1. **Zero-Knowledge Guarantee:** The remote relay or cloud storage provider must never receive plaintext records, encryption keys, or unhashed salts.
> 2. **Offline-First Resilience:** The application must remain 100% functional without an active network connection. Sync operations must be strictly asynchronous.
> 3. **Architecture Review Required:** Any changes impacting data flow must revisit [[Architecture-Decisions]] ADR-001 (Zero-Server PWA) and ADR-008 (No Bundler) before implementation.

---

**Related:** [[Changelog]] · [[Security]] · [[Architecture-Decisions]] · [[Product-Vision]]
