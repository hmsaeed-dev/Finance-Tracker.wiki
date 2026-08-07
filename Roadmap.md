<html>
<body>
<!--StartFragment--><html><head></head><body><p><em>Last updated: March 2026</em></p>
<h1>Roadmap</h1>
<p>Forward-looking scope only — for what's already shipped, see [[Changelog]].</p>
<h2>Version roadmap</h2>

Version | Scope
-- | --
v1.2 (current) | Core features: net worth, quick log, goals, PIN encryption, GitHub Pages deploy — see [[Product-Vision]]
v1.3 | Advanced spending insights, category analytics, Web Worker encryption offloading
v2.0 | Multi-device sync via Firebase/Supabase, encrypted cloud backup to Google Drive


<h2>Notes</h2>
<p>v2.0's multi-device sync is the first point at which the "zero server, zero sync" architecture (see [[Architecture-Decisions]] ADR-001, ADR-008) would meaningfully change — any sync work should revisit those ADRs rather than silently erode the offline-first guarantee.</p>
<hr>
<p><strong>Related:</strong> [[Changelog]] · [[Security]] · [[Architecture-Decisions]]</p></body></html><!--EndFragment-->
</body>
</html>