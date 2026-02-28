# Pipeline Layers

The pipeline has 5 stages. Each stage has a clear input, a defined job, and a predictable output.

---

## Stage 1 — Ingestion

**Files:**
- `src/ingestion/rebrickable.py`
- `src/ingestion/ldraw.py`

### Rebrickable Ingestion

```
cdn.rebrickable.com
        ↓
Download parts.csv.gz
Download colors.csv.gz
Download part_categories.csv.gz
Download inventory_parts.csv.gz
        ↓
Extract each .gz → .csv
Delete .gz files
        ↓
data/raw/rebrickable/
├── parts.csv
├── colors.csv
├── part_categories.csv
└── inventory_parts.csv
```

**Skip logic:** If a CSV already exists it is skipped — safe to re-run without re-downloading.

### LDraw Ingestion

```
library.ldraw.org/library/updates/complete.zip (~170MB)
        ↓
Download complete.zip
        ↓
Extract target .dat files → data/raw/ldraw/
Extract full library     → data/raw/ldraw/library/
        ↓
Delete complete.zip
        ↓
data/raw/ldraw/
├── 3001.dat
├── 3003.dat
├── ... (8 target parts)
└── library/
    ├── parts/      ← all official parts for sub-part resolution
    │   └── s/      ← sub-parts
    └── p/          ← primitives (studs, cylinders, etc.)
```

**Skip logic:** If all target `.dat` files and `library/` already exist, download is skipped entirely.

---

## Stage 2 — Bronze (DS2B)

**Naming:** DS2B = Data Source to Bronze  
**Files:**
- `src/transformation/bronze/ldraw/src/DS2B_ldraw.py`
- `src/transformation/bronze/ldraw/src/DS2B_ldraw_job.py`
- `src/transformation/bronze/rebrickable/src/DS2B_rebrickable.py`
- `src/transformation/bronze/rebrickable/src/DS2B_rebrickable_job.py`

### LDraw Bronze

Parses each `.dat` file and produces two structured CSVs.

**`DS2B_ldraw.py` — logic:**

```python
parse_dat_file(dat_path, geometry_line_types, ldraw_parts_dir)
```

- Reads `.dat` file line by line
- Line type `0` → extracts part name, author, license into description
- Line type `1` → resolves sub-part file recursively, extracts its geometry
- Line types `2`, `3`, `4` → extracts coordinate row
- Returns: `(description_dict, list_of_coordinate_dicts)`

**Output:**

`geometry_description.csv` — one row per part:
```
part_id | part_name   | author          | license
3001    | Brick 2x4   | James Jessiman  | CC BY 4.0
```

`geometry_coordinates.csv` — one row per geometry line:
```
part_id | line_type | colour | x1  | y1 | z1  | ... | x4   | y4   | z4
3001    | 4         | 16     | -40 | 0  | -20 | ... | 40   | 0    | -20
3001    | 3         | 16     | -20 | 24 | -40 | ... | NULL | NULL | NULL
```

NULL values appear where a line type has fewer than 4 vertices. Line type 3 (triangle) leaves x4/y4/z4 as NULL. Line type 2 (line) leaves x3-z4 as NULL.

### Rebrickable Bronze

Reads each raw CSV, keeps only required columns, filters rows to target parts.

**`DS2B_rebrickable.py` — logic:**

```python
filter_csv(source_path, keep_columns, filter_by_parts, parts_to_process)
```

- Reads CSV with all columns as strings
- Validates required columns exist
- Keeps only `keep_columns`
- If `filter_by_parts=true`, filters rows where `part_num` is in `PARTS_TO_PROCESS`
- Strips whitespace from all string columns

**Output:** 4 clean CSVs in `data/processed/bronze/catalogue/`

---

## Stage 3 — Silver (B2S)

**Naming:** B2S = Bronze to Silver  
**Files:**
- `src/transformation/silver/ldraw/src/B2S_ldraw.py`
- `src/transformation/silver/ldraw/src/B2S_ldraw_job.py`
- `src/transformation/silver/rebrickable/src/B2S_rebrickable.py`
- `src/transformation/silver/rebrickable/src/B2S_rebrickable_job.py`

### LDraw Silver

Validates both bronze geometry CSVs and adds quality columns.

**`B2S_ldraw.py` — two validation functions:**

`validate_description(df, rules)`:
- Checks `part_id` and `part_name` are not null
- Adds `is_valid` (True/False) and `issues` (comma-separated list) columns

`validate_coordinates(df, rules)`:
- Checks `line_type` is in `[2, 3, 4]`
- Checks required vertices are present for each line type
  - Type 2 → x1-z2 must not be null
  - Type 3 → x1-z3 must not be null
  - Type 4 → x1-z4 must not be null
- Checks coordinate values are numeric
- Adds `is_valid` and `issues` columns

**Key principle:** Invalid rows are flagged — never dropped. Full data lineage preserved.

**Output:** Two validated CSVs in `data/processed/silver/ldraw/`

### Rebrickable Silver

Merges all 4 bronze CSVs into a single enriched catalogue.

**Join sequence (driven by `B2S_rebrickable_config.json`):**

```
parts
  JOIN part_categories ON part_cat_id = id
  → adds category_name, drops part_cat_id
  JOIN inventory_parts ON part_num = part_num
  → adds color_id, quantity
  JOIN colors ON color_id = id
  → adds color_name, rgb, is_trans
```

**Output:** `rebrickable_catalogue.csv` in `data/processed/silver/rebrickable/`

```
part_num | part_name | category_name | part_material | color_id | color_name | rgb     | is_trans | quantity
3001     | Brick 2x4 | Brick         | Plastic       | 4        | Red        | B40000  | f        | 2
```

---

## Stage 4 — Gold (S2G)

**Naming:** S2G = Silver to Gold  
**Files:**
- `src/transformation/gold/src/S2G_gold.py`
- `src/transformation/gold/src/S2G_gold_job.py`

### What It Does

Joins all silver outputs per part and builds a nested JSON:

```python
build_part_json(part_id, desc_df, coord_df, rebrickable_df, ...)
```

1. Finds description row for this `part_id` in `geometry_description.csv`
2. Finds all coordinate rows for this `part_id` in `geometry_coordinates.csv`
3. Finds rebrickable rows for this `part_id` in `rebrickable_catalogue.csv`
4. Computes geometry stats (total faces, triangles, quads, lines)
5. Builds vertex lists per face — drops NULL columns per line type
6. Assembles final nested JSON with pipeline metadata

### Output Per Part

```json
{
  "part_id": "3001",
  "part_name": "Brick  2 x  4",
  "category": "Brick",
  "material": "Plastic",
  "colour": {
    "color_id": "4",
    "name": "Red",
    "rgb": "B40000",
    "is_transparent": "f"
  },
  "geometry": {
    "description": {
      "author": "James Jessiman",
      "license": "Licensed under CC BY 4.0 : see CAreadme.txt"
    },
    "stats": {
      "total_faces": 104,
      "triangles": 0,
      "quads": 104,
      "lines": 0
    },
    "coordinates": [
      {
        "line_type": 4,
        "colour": "16",
        "vertices": [
          {"x": -40.0, "y": 0.0,  "z": -20.0},
          {"x": -40.0, "y": 24.0, "z": -20.0},
          {"x":  40.0, "y": 24.0, "z": -20.0},
          {"x":  40.0, "y": 0.0,  "z": -20.0}
        ]
      }
    ]
  },
  "pipeline_metadata": {
    "pipeline_version": "1.0.0",
    "processed_date": "2026-02-28",
    "is_valid": true,
    "quality_issues": []
  }
}
```

### manifest.json

Written after all parts are processed:

```json
{
  "pipeline_version": "1.0.0",
  "processed_date": "2026-02-28",
  "total_parts": 8,
  "valid_parts": 8,
  "invalid_parts": 0,
  "failed_parts": [],
  "parts": [
    {
      "part_id": "3001",
      "part_name": "Brick  2 x  4",
      "category": "Brick",
      "is_valid": true,
      "total_faces": 104,
      "issues": [],
      "output_path": "data/processed/gold/parts/3001.json"
    }
  ]
}
```

---

## Stage 5 — ML Ready

**File:** `src/ml_ready/data_loader.py`

### What It Does

Reads any gold JSON and converts geometry coordinates into a numpy array ready for AI model training.

```python
load_part_as_point_cloud(part_id) → np.ndarray shape (N, 3)
```

Each row in the array is one vertex: `[x, y, z]`

### Why This Matters

A PyTorch or TensorFlow dataset class can directly wrap this function:

```python
import torch
from src.ml_ready.data_loader import load_part_as_point_cloud

points = load_part_as_point_cloud("3001")
tensor = torch.tensor(points, dtype=torch.float32)
# tensor.shape → torch.Size([312, 3])
```

This is the exact input format expected by 3D deep learning models such as PointNet, PointNet++, and similar architectures used for 3D shape understanding and generation.