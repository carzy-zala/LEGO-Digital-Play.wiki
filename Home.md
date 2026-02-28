<html>
<body>
<!--StartFragment--><html><head></head><body><h1>LEGO 3D Asset Data Pipeline</h1>
<p>Welcome to the official wiki for the <strong>LEGO 3D Asset Data Pipeline</strong> — a production-grade, end-to-end AI data pipeline built to ingest, clean, validate, and enrich LEGO 3D geometry and catalogue data into ML-ready datasets.</p>
<hr>
<h2>What This Project Does</h2>
<p>This pipeline takes raw LEGO 3D assets from two public sources and delivers structured, validated, enriched JSON files per brick — directly consumable for AI and machine learning model training.</p>
<pre><code>LDraw (.dat files)  +  Rebrickable (.csv files)
              ↓
     Medallion Architecture
     Bronze → Silver → Gold
              ↓
     ML-Ready JSON per brick
     numpy point clouds (N, 3)
</code></pre>
<hr>
<h2>Wiki Pages</h2>

Page | What It Covers
-- | --
[[Architecture]] | System design, data flow, layer responsibilities
[[Data-Sources]] | LDraw and Rebrickable explained in detail
[[Pipeline-Layers]] | What each layer does — Bronze, Silver, Gold, ML Ready
[[Configuration]] | config.py and all JSON config files explained
[[Running-the-Pipeline]] | Setup, run, re-run individual stages
[[Testing]] | pytest setup, test structure, writing new tests
[[Known-Limitations]] | Current scope decisions and production extension points

</body></html><!--EndFragment-->
</body>
</html>