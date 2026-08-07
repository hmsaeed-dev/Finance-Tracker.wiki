<html>
<body>
<!--StartFragment--><html><head></head><body><p><em>Last updated: March 2026</em></p>
<h1>Security</h1>
<h2>Threat model</h2>

Threat | Mitigation
-- | --
Device stolen, unlocked | AES-GCM blob is unreadable without the PIN. localStorage stores only ciphertext.
Shoulder surfing PIN | 4-digit keypad, dots not digits. Auto-lock on background.
Brute-force PIN | 3 attempts → 30s cooldown. 10,000 combinations × 100k PBKDF2 ≈ ~1 year per device.
iOS WebKit localStorage eviction | IndexedDB shadow copy; restores from IDB if the localStorage blob is missing.
Accidental data loss | PIN-gated JSON export. Double-confirmation Factory Reset archives before clearing.
XSS injection | CSP header via _headers. No innerHTML with unescaped user data.
Forgotten PIN | Data is unrecoverable by design. Export prompts nudge regular backups.


<p>Planned improvements to these limitations are tracked in [[Roadmap]].</p>
<hr>
<p><strong>Related:</strong> [[Architecture-Decisions]] · [[Architecture]] · [[Roadmap]]</p></body></html><!--EndFragment-->
</body>
</html>