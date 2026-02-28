<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Configuration</h1>
<p>All pipeline behaviour is controlled from two places — <code>config.py</code> for paths and constants, and <code>*_config.json</code> files for layer-specific logic.</p>
<hr>
<h2>config.py</h2>
<p>Central configuration file. Every path and constant used across the pipeline is defined here. No other file should hardcode paths or URLs.</p>
<pre><code class="language-python">from pathlib import Path

# ── Base Paths ─────────────────────────────────────────────
BASE_DIR                = Path(__file__).parent
DATA_DIR                = BASE_DIR / "data"

# ── Raw ────────────────────────────────────────────────────
RAW_DIR                 = DATA_DIR / "raw"
RAW_REBRICKABLE_DIR     = RAW_DIR / "rebrickable"
RAW_LDRAW_DIR           = RAW_DIR / "ldraw"

# ── Processed ──────────────────────────────────────────────
PROCESSED_DIR           = DATA_DIR / "processed"
BRONZE_DIR              = PROCESSED_DIR / "bronze"
BRONZE_GEOMETRY_DIR     = BRONZE_DIR / "geometry"
BRONZE_CATALOGUE_DIR    = BRONZE_DIR / "catalogue"
SILVER_DIR              = PROCESSED_DIR / "silver"
GOLD_DIR                = PROCESSED_DIR / "gold"

# ── Pipeline Settings ──────────────────────────────────────
PIPELINE_VERSION        = "1.0.0"

PARTS_TO_PROCESS = [
    "3001",   # Brick 2x4
    "3003",   # Brick 2x2
    "3005",   # Brick 1x1
    "3010",   # Brick 1x4
    "3020",   # Plate 2x4
    "3070b",  # Tile 1x1
    "3049c",  # Slope
    "4733",   # Brick with Studs
]

# ── Rebrickable ────────────────────────────────────────────
REBRICKABLE_BASE_URL    = "https://cdn.rebrickable.com"

REBRICKABLE_FILES = [
    ("/media/downloads/parts.csv.gz",            "parts.csv.gz"),
    ("/media/downloads/colors.csv.gz",           "colors.csv.gz"),
    ("/media/downloads/part_categories.csv.gz",  "part_categories.csv.gz"),
    ("/media/downloads/inventory_parts.csv.gz",  "inventory_parts.csv.gz"),
]

# ── LDraw ──────────────────────────────────────────────────
LDRAW_COMPLETE_ZIP_URL  = "https://library.ldraw.org/library/updates/complete.zip"
LDRAW_ZIP_LOCAL         = RAW_LDRAW_DIR / "complete.zip"
LDRAW_PARTS_ZIP_PREFIX  = "ldraw/parts/"

# ── LDraw Library ──────────────────────────────────────────
LDRAW_LIBRARY_DIR       = RAW_LDRAW_DIR / "library"
LDRAW_LIBRARY_PARTS_DIR = LDRAW_LIBRARY_DIR / "parts"
LDRAW_LIBRARY_P_DIR     = LDRAW_LIBRARY_DIR / "p"
</code></pre>
<h3>How To Add More Parts</h3>
<p>Add part IDs to <code>PARTS_TO_PROCESS</code>:</p>
<pre><code class="language-python">PARTS_TO_PROCESS = [
    "3001",   # Brick 2x4
    "3003",   # Brick 2x2
    "3622",   # Brick 1x3  ← add new parts here
    "3009",   # Brick 1x6
]
</code></pre>
<p>Delete <code>data/raw/ldraw/</code> and re-run <code>main.py</code>. The pipeline will download and process the new parts automatically.</p>
<hr>
<h2>DS2B_ldraw_config.json</h2>
<p>Controls what the LDraw bronze parser extracts.</p>
<pre><code class="language-json">{
  "output": {
    "description_file": "geometry_description.csv",
    "coordinates_file": "geometry_coordinates.csv"
  },
  "description_columns": [
    "part_id", "part_name", "author", "license"
  ],
  "coordinates_columns": [
    "part_id", "line_type", "colour",
    "x1","y1","z1", "x2","y2","z2",
    "x3","y3","z3", "x4","y4","z4"
  ],
  "geometry_line_types": [2, 3, 4],
  "metadata_line_type": 0
}
</code></pre>

Key | Purpose
-- | --
geometry_line_types | Which LDraw line types to extract as geometry
description_columns | Column names for the description output CSV
coordinates_columns | Column names for the coordinates output CSV


<hr>
<h2>B2S_ldraw_config.json</h2>
<p>Defines validation rules for LDraw silver layer.</p>
<pre><code class="language-json">{
  "input": {
    "description_file": "geometry_description.csv",
    "coordinates_file": "geometry_coordinates.csv"
  },
  "output": {
    "description_file": "geometry_description.csv",
    "coordinates_file": "geometry_coordinates.csv"
  },
  "description_validation": {
    "not_null_columns": ["part_id", "part_name"]
  },
  "coordinates_validation": {
    "valid_line_types": [2, 3, 4],
    "vertex_requirements": {
      "2": ["x1","y1","z1","x2","y2","z2"],
      "3": ["x1","y1","z1","x2","y2","z2","x3","y3","z3"],
      "4": ["x1","y1","z1","x2","y2","z2","x3","y3","z3","x4","y4","z4"]
    },
    "numeric_columns": ["x1","y1","z1","x2","y2","z2","x3","y3","z3","x4","y4","z4"]
  }
}
</code></pre>
<hr>
<h2>B2S_rebrickable_config.json</h2>
<p>Defines the join sequence and validation rules for Rebrickable silver layer.</p>
<pre><code class="language-json">{
  "input": {
    "parts_file"           : "parts.csv",
    "colors_file"          : "colors.csv",
    "part_categories_file" : "part_categories.csv",
    "inventory_parts_file" : "inventory_parts.csv"
  },
  "output_file": "rebrickable_catalogue.csv",
  "joins": [...],
  "validation_rules": {
    "required_columns": ["part_num", "part_name", "category_name", "material", "color_name", "rgb"],
    "not_null_columns": ["part_num", "part_name"],
    "allowed_materials": ["Plastic", "Rubber", "Metal", "Foam", "Fabric", "Paper", "Cork"]
  },
  "output_columns": [
    "part_num", "part_name", "category_name", "part_material",
    "color_id", "color_name", "rgb", "is_trans", "quantity"
  ]
}
</code></pre>
<hr>
<h2>S2G_gold_config.json</h2>
<p>Defines gold layer inputs, join key, and output structure.</p>
<pre><code class="language-json">{
  "input": {
    "ldraw_description_file": "geometry_description.csv",
    "ldraw_coordinates_file": "geometry_coordinates.csv",
    "rebrickable_file"       : "rebrickable_catalogue.csv"
  },
  "join_key": {
    "ldraw"       : "part_id",
    "rebrickable" : "part_num"
  },
  "output": {
    "parts_dir"    : "parts",
    "manifest_file": "manifest.json"
  },
  "coordinate_fields": [
    "line_type", "colour",
    "x1","y1","z1", "x2","y2","z2",
    "x3","y3","z3", "x4","y4","z4"
  ]
}
</code></pre></body></html><!--EndFragment-->
</body>
</html>