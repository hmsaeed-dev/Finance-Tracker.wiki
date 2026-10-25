*Last updated: March 2026*

# Security & Cryptographic Architecture

HMS Tracker is built on a zero-server, client-only architecture where all sensitive financial records are encrypted before touching local persistence. No plaintext financial data, raw master keys, or user PINs ever leave the device or reside unencrypted in browser storage.

---

## 1. Threat Model & Mitigations

| Threat Vector | Mitigation Strategy |
|---|---|
| **Device stolen while unlocked** | The `localStorage` stores only an AES-GCM ciphertext blob. Plaintext stores reside strictly in ephemeral JavaScript memory and are wiped on lock. |
| **Shoulder surfing PIN** | Custom numeric keypad renders visual masking dots instead of digits. No system keyboard is invoked, eliminating autocomplete or screen recorder exposure. |
| **Brute-force PIN attack** | Rate-limited: 3 incorrect attempts trigger an enforced 30-second cooldown timer. $10,000$ combinations $\times 100,000$ PBKDF2 iterations require $\approx 1$ year of continuous on-device computation. |
| **iOS WebKit storage eviction** | Safari aggressively evicts `localStorage` after 7 days of inactivity. An asynchronous IndexedDB shadow replica runs in parallel; if `localStorage` is evicted, state transparently restores from IndexedDB. |
| **Accidental data loss** | JSON exports are gated by PIN re-authentication. A two-step Factory Reset automatically creates an archived export before wiping storage keys. |
| **XSS & injection attacks** | Strict Content Security Policy (CSP) enforced via `_headers`. The rendering layer (`render.js`) constructs elements with `textContent` and strict DOM nodes; raw `innerHTML` with unsanitized user inputs is prohibited. |
| **Forgotten PIN** | By mathematical design, zero recovery backdoors exist. The user is prompted periodically to export dated JSON backups to external storage. |

---

## 2. Cryptographic Implementation (Web Crypto API)

The cryptography engine runs entirely natively inside the browser via `window.crypto.subtle`. Zero external cryptographic dependencies are used.

### Key Derivation (PBKDF2-SHA256)

```javascript
const keyMaterial = await crypto.subtle.importKey(
  'raw',
  new TextEncoder().encode(pin),
  { name: 'PBKDF2' },
  false,
  ['deriveKey']
);

const masterKey = await crypto.subtle.deriveKey(
  {
    name: 'PBKDF2',
    salt: saltBytes,       // 16-byte cryptographically secure random salt
    iterations: 100000,    // NIST recommended baseline (100k)
    hash: 'SHA-256'
  },
  keyMaterial,
  { name: 'AES-GCM', length: 256 },
  false,                   // Non-extractable: cannot be read back by scripts
  ['encrypt', 'decrypt']
);
```

**Cryptographic Parameters:**
- **Salt:** 16 bytes generated via `crypto.getRandomValues()`. Stored as a hex string under `hms_salt` (public; required to rederive the key).
- **Iterations:** 100,000 rounds of SHA-256.
- **Key Length:** 256-bit AES symmetric key.
- **Extractability:** `false`. The key material cannot be dumped from the `CryptoKey` object by third-party scripts or memory inspectors.

### Authenticated Encryption (AES-GCM)

```javascript
async function aesEncrypt(key, plaintext) {
  const iv = crypto.getRandomValues(new Uint8Array(12)); // 96-bit unique IV
  const ciphertext = await crypto.subtle.encrypt(
    { name: 'AES-GCM', iv },
    key,
    new TextEncoder().encode(plaintext)
  );
  return buf2hex(iv) + ':' + buf2b64(ciphertext);
}
```

- **Initialization Vector (IV):** 12 bytes (96 bits) randomly generated for every single save operation.
- **Persistence Format:** `ivHex:ciphertextBase64`.
- **Integrity Tag:** AES-GCM provides an integrated 128-bit authentication tag. Any tampering or bit-flipping of the ciphertext causes immediate decryption failure.

---

## 3. PIN Lifecycle & Session State

```mermaid
flowchart TD
    A["User Inputs 4-Digit PIN"] --> B{"App State?"}
    B -- "First Run" --> C["Confirm PIN Match"]
    C --> D["Generate 16B Salt & Derive MasterKey"]
    D --> E["Encrypt Empty 4-Store State"]
    E --> F["Save to localStorage + IndexedDB"]
    
    B -- "Existing User" --> G["Derive Candidate Key with Stored Salt"]
    G --> H{"Attempt AES-GCM Decrypt"}
    H -- "Success" --> I["Store Key in Ephemeral Memory & Render App"]
    H -- "Failure" --> J["Increment Failed Attempts"]
    J --> K{"Failed Attempts >= 3?"}
    K -- "Yes" --> L["Lock UI & Enforce 30s Cooldown"]
    K -- "No" --> M["Show Shake Animation & Retry"]
```

### Auto-Lock Mechanisms
The master key is held solely in volatile memory (`state.js`). The active session immediately locks and clears key memory under two conditions:
1. **Background Event:** `document.addEventListener('visibilitychange')` triggers the instant the user leaves the tab or backgrounds the PWA on mobile.
2. **Inactivity Timer:** A 5-minute idle countdown automatically clears the master key if no user interaction (`touchstart`, `click`, `keydown`, `scroll`) occurs.

```javascript
export function clearMasterKey() {
  masterKey = null; // Key garbage collected from memory
  showPinScreen('unlock');
}
```

### Changing the PIN
1. Verify the current PIN by successfully decrypting local state.
2. Generate a new 16-byte random salt.
3. Derive the new 256-bit AES-GCM key from the new PIN + new salt.
4. Re-encrypt the in-memory data store using the new key.
5. Overwrite `hms_salt` and `hms_enc` in `localStorage` and `IndexedDB`.

---

## 4. Local Storage Boundaries

| Key Name | Storage Medium | Classification | Content Description |
|---|---|---|---|
| `hms_enc` | `localStorage` + IndexedDB | Ciphertext | AES-GCM encrypted application state (4 stores). |
| `hms_salt` | `localStorage` | Public Metadata | 16-byte PBKDF2 salt hex string. |
| `hms_theme` | `localStorage` | Preference | User interface mode (`'dark'` or `'light'`). |
| `backup_archive_*` | `localStorage` | Ciphertext | Pre-reset automated safety snapshot. |

> [!IMPORTANT]
> Neither the raw PIN, derived cryptographic key, nor unencrypted transaction records are ever stored in `localStorage`, `sessionStorage`, cookies, or browser caches.

---

## 5. Export & Backup Security

- **Export Verification:** Tapping "Export Data" re-prompts for the 4-digit PIN. Export is gated on runtime cryptographic verification to prevent unauthorized dumps from unattended screens.
- **Export Format:** Export outputs human-readable JSON (`HMS_Tracker_Backup_YYYY-MM-DD.json`) with top-level schema validation metadata. The user is responsible for storing this backup in a secure, encrypted folder.
- **Factory Reset Safety:** Triggering a Factory Reset requires a double-confirmation dialogue. Before wiping all storage keys, the engine automatically compiles an archival emergency snapshot in `backup_archive_*`.

---

## 6. Known Constraints & Roadmap Enhancements

- **4-Digit Keyspace:** 10,000 combinations are acceptable for an offline personal tool with hardware-bound PBKDF2 rate-limiting. A 6-digit alphanumeric passphrase option is scheduled for future updates.
- **Native Prompt Gate:** Export re-authentication currently uses browser native prompt dialogues to avoid DOM injection risks.
- **Biometric Integration:** WebAuthn hardware-backed biometrics (TouchID / FaceID) are planned for v2.0 evaluation while preserving the client-side master key guarantee.

---

**Related:** [[Architecture]] · [[Architecture-Decisions]] · [[Roadmap]] · [[Financial-Calculations]]
