<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Architecture</h1>
<h2>Overview</h2>
<p>This pipeline follows the <strong>Medallion Architecture</strong> pattern — a standard approach in modern data engineering where data flows through progressively cleaner layers: Raw → Bronze → Silver → Gold.</p>
<hr>
<h2>Full Data Flow</h2>
<pre><code>SOURCE 1                         SOURCE 2
────────                         ────────
LDraw.org                        Rebrickable
.dat files                       .csv.gz files
3D geometry                      Catalogue metadata
    │                                  │
    └──────────── INGESTION ───────────┘
                      │
              data/raw/ldraw/           data/raw/rebrickable/
              3001.dat                  parts.csv
              3003.dat                  colors.csv
              library/parts/            part_categories.csv
              library/p/                inventory_parts.csv
                      │
         ─────────────────────────────────
         BRONZE LAYER — DS2B
         ─────────────────────────────────
         LDraw                    Rebrickable
         Parse .dat files         Filter columns
         Extract geometry         Filter rows to
         Resolve sub-parts        8 target parts
              │                        │
         geometry_description.csv      parts.csv
         geometry_coordinates.csv      colors.csv
                                       part_categories.csv
                                       inventory_parts.csv
                      │
         ─────────────────────────────────
         SILVER LAYER — B2S
         ─────────────────────────────────
         LDraw                    Rebrickable
         Validate coordinates     Join 4 CSVs
         Check vertex counts      Validate columns
         Flag is_valid + issues   Validate materials
              │                        │
         geometry_description.csv      rebrickable_catalogue.csv
         geometry_coordinates.csv      (single enriched table)
         (with validation columns)
                      │
         ─────────────────────────────────
         GOLD LAYER — S2G
         ─────────────────────────────────
         JOIN on part_num
         Build nested JSON per part
         Compute geometry stats
         Write manifest.json
                      │
              data/processed/gold/
              ├── parts/
              │   ├── 3001.json
              │   ├── 3003.json
              │   └── ...
              └── manifest.json
                      │
         ─────────────────────────────────
         ML READY
         ─────────────────────────────────
         Load gold JSON
         Extract vertices
         Return numpy array (N, 3)
         Ready for AI model training
</code></pre>
<hr>
<h2>Layer Responsibilities</h2>
<h3>Ingestion</h3>
<ul>
<li>Download raw files from public sources</li>
<li>Extract compressed archives</li>
<li>Store in <code>data/raw/</code> without modification</li>
<li>Keep full LDraw library for sub-part resolution</li>
</ul>
<h3>Bronze — DS2B (Data Source to Bronze)</h3>
<ul>
<li>Parse raw formats into structured tables</li>
<li>No validation, no filtering beyond column selection</li>
<li>Preserve all data including potential issues</li>
<li>Output: CSVs ready for validation</li>
</ul>
<h3>Silver — B2S (Bronze to Silver)</h3>
<ul>
<li>Validate every row against defined rules</li>
<li>Flag invalid rows with <code>is_valid</code> and <code>issues</code> columns</li>
<li>Never drop data — flag and preserve for traceability</li>
<li>Merge related tables into enriched outputs</li>
<li>Output: Clean, validated CSVs ready for joining</li>
</ul>
<h3>Gold — S2G (Silver to Gold)</h3>
<ul>
<li>Join all silver outputs on <code>part_num</code></li>
<li>Build nested, enriched JSON per part</li>
<li>Compute geometry statistics</li>
<li>Add pipeline metadata and version</li>
<li>Output: ML-ready JSON files + manifest</li>
</ul>
<h3>ML Ready</h3>
<ul>
<li>Convert gold JSON to numpy point clouds</li>
<li>Shape <code>(N, 3)</code> — N vertices with x, y, z</li>
<li>Directly consumable by PyTorch or TensorFlow</li>
</ul>
<hr>
<h2>Naming Convention</h2>

Prefix | Meaning | Example
-- | -- | --
DS2B | Data Source to Bronze | DS2B_ldraw.py
B2S | Bronze to Silver | B2S_rebrickable.py
S2G | Silver to Gold | S2G_gold.py


<p>Each stage follows the same pattern:</p>
<ul>
<li><code>*.py</code> — pure logic functions, no I/O</li>
<li><code>*_job.py</code> — orchestration, reads config, calls logic, writes output</li>
<li><code>*_config.json</code> — all behaviour defined in config, not hardcoded</li>
</ul>
<hr>
<h2>Design Principles</h2>
<p><strong>Config-driven</strong> — all column definitions, validation rules, and join logic live in JSON config files. Changing pipeline behaviour never requires touching logic code.</p>
<p><strong>Separation of concerns</strong> — logic files contain pure functions. Job files handle I/O and orchestration. This makes testing straightforward and logic reusable.</p>
<p><strong>Non-destructive validation</strong> — invalid data is flagged with <code>is_valid=False</code> and an <code>issues</code> column but never dropped. Full lineage is preserved at every layer.</p>
<p><strong>Reproducibility</strong> — every gold output includes <code>pipeline_version</code> and <code>processed_date</code> so any dataset can be traced back to the exact pipeline run that produced it.</p></body></html><!--EndFragment-->
</body>
</html>