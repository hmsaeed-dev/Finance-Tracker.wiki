<html>
<body>
<!--StartFragment--><html><head></head><body><p><em>Last updated: March 2026</em></p>
<h1>Financial Calculations &amp; Brand Terminology</h1>
<p>The formulas behind HMS Tracker's core numbers, and the vocabulary layer that turns them into on-screen copy.</p>
<h2>Derived values</h2>
<p>These are computed on the fly from stored data (never stored themselves) by <code>utils.js</code>:</p>

Derived value | Formula | Location
-- | -- | --
Net Worth | sum(cash) + sum(physical.current) + sum(investments) − sum(liabilities) | calcNetWorth()
Capital Velocity | (latestSnapshot − 30dAgoSnapshot) / 30 | calcVelocity()
P&L % | (current − purchase) / purchase × 100 | render.assetsList()


<p>This matrix is the single source of truth for copy — screen strings, toasts, and buttons should all map back to it. If you're editing UI copy: screen labels live in <code>index.html</code>, dynamic text and toasts live in <code>render.js</code> / <code>main.js</code>, and daily reflection prompts live in <code>prompts.json</code>.</p>
<p>Progress bar and deadline colour conventions (which reinforce this language visually) are documented in [[Design-System]].</p>
<hr>
<p><strong>Related:</strong> [[Product-Vision]] · [[Architecture]] · [[Design-System]]</p></body></html><!--EndFragment-->
</body>
</html>