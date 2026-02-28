<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Known Limitations</h1>
<p>This page documents current scope decisions, known constraints, and how each would be addressed in a production-scale pipeline.</p>
<hr>
<h2>1. Sub-Part Resolution Depth</h2>
<p><strong>Current behaviour:</strong>
The parser resolves LDraw sub-part references recursively via line type <code>1</code>. For most parts this fully captures all geometry. However, primitives nested more than 3-4 levels deep in complex parts may not be fully resolved in edge cases.</p>
<p><strong>Why:</strong>
LDraw's modular system can have deeply nested hierarchies. For example:</p>
<pre><code>3001.dat
  → s/3001s01.dat
      → stud.dat
          → 4-4cyli.dat   ← primitive cylinder
              → ...
</code></pre>
<p><strong>Production extension:</strong>
Implement a full recursive resolver with depth tracking and a visited-set guard to prevent infinite loops on circular references. Apply transformation matrices at each level to correctly position sub-part geometry in world space.</p>
<hr>
<h2>2. Transformation Matrix Not Applied to Sub-Parts</h2>
<p><strong>Current behaviour:</strong>
When a line type <code>1</code> sub-part reference is resolved, the geometry is extracted but the transformation matrix (position + rotation) from the reference line is not applied. Sub-part vertices are in their local coordinate space, not the parent part's space.</p>
<p><strong>Line type 1 format:</strong></p>
<pre><code>1  colour  x y z  a b c  d e f  g h i  filename
                  └──────────────────┘
                  3x3 rotation matrix + translation
</code></pre>
<p><strong>Why it matters:</strong>
Studs on a Brick 2x4 should appear at their correct positions on top of the brick. Without matrix application they all appear at origin.</p>
<p><strong>Production extension:</strong>
Apply the transformation matrix to every vertex extracted from a sub-part:</p>
<pre><code class="language-python">import numpy as np

def apply_transform(vertices, matrix_tokens):
    x, y, z = float(matrix_tokens[0]), float(matrix_tokens[1]), float(matrix_tokens[2])
    rotation = np.array([
        [matrix_tokens[3], matrix_tokens[4], matrix_tokens[5]],
        [matrix_tokens[6], matrix_tokens[7], matrix_tokens[8]],
        [matrix_tokens[9], matrix_tokens[10], matrix_tokens[11]]
    ], dtype=float)
    translation = np.array([x, y, z])
    return [rotation @ np.array(v) + translation for v in vertices]
</code></pre>
<hr>
<h2>3. Demo Processes 8 Parts Only</h2>
<p><strong>Current behaviour:</strong>
<code>PARTS_TO_PROCESS</code> in <code>config.py</code> contains 8 parts. The pipeline is intentionally scoped to these 8 parts as a proof of concept.</p>
<p><strong>Production extension:</strong>
The LDraw library contains 10,000+ parts. Scaling to the full library requires:</p>
<ul>
<li>Chunked processing — process parts in batches to manage memory</li>
<li>Parallel execution — use <code>multiprocessing</code> or <code>concurrent.futures</code></li>
<li>Cloud storage — S3 buckets instead of local <code>data/</code> folders</li>
<li>Workflow orchestration — Apache Airflow DAGs for scheduling and retry logic</li>
</ul>
<p>To add more parts immediately, simply update <code>PARTS_TO_PROCESS</code> in <code>config.py</code> and re-run.</p>
<hr>
<h2>4. Local File Storage Only</h2>
<p><strong>Current behaviour:</strong>
All data is stored on the local filesystem under <code>data/</code>. This is suitable for development and demo purposes.</p>
<p><strong>Production extension:</strong>
Replace local paths with cloud storage:</p>

Current | Production
-- | --
data/raw/ | AWS S3 raw bucket
data/processed/bronze/ | S3 bronze bucket
data/processed/silver/ | S3 silver bucket
data/processed/gold/ | S3 gold bucket
Local Pandas CSV reads | AWS Glue / PySpark DataFrames
Manual script execution | Apache Airflow DAG orchestration


<p>The pipeline architecture is designed with this transition in mind — all paths are centralised in <code>config.py</code> making cloud migration a configuration change rather than a code rewrite.</p>
<hr>
<h2>5. No Dataset Versioning</h2>
<p><strong>Current behaviour:</strong>
Gold output files are overwritten on each run. There is no history of previous pipeline runs.</p>
<p><strong>Production extension:</strong>
Integrate DVC (Data Version Control) to version datasets:</p>
<pre><code class="language-bash">dvc init
dvc add data/processed/gold/
git add data/processed/gold.dvc
git commit -m "data: gold dataset v1.0.0"
</code></pre>
<p>Each gold output would be versioned and reproducible using the <code>pipeline_version</code> and <code>processed_date</code> fields already present in every JSON file.</p>
<hr>
<h2>6. No Active Learning Loop</h2>
<p><strong>Current behaviour:</strong>
The pipeline runs once and produces a static dataset. There is no feedback loop from model training back into the data pipeline.</p>
<p><strong>Production extension:</strong>
Implement an active learning loop where:</p>
<ol>
<li>ML model identifies parts where it has low confidence</li>
<li>Those parts are flagged for additional data collection or annotation</li>
<li>Pipeline re-runs with enhanced data for those specific parts</li>
<li>Model is retrained on the improved dataset</li>
</ol>
<p>This would significantly improve model quality over time with targeted data improvements rather than wholesale dataset regeneration.</p></body></html><!--EndFragment-->
</body>
</html>