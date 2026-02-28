# Running the Pipeline

---

## First Run

On first run the pipeline downloads ~170MB of LDraw data and ~50MB of Rebrickable CSVs. Subsequent runs skip downloads if files already exist.

```bash
# 1. Clone
git clone https://github.com/your-username/lego-ai-pipeline.git
cd lego-ai-pipeline

# 2. Create and activate virtual environment
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run full pipeline
python main.py
```

---

## Expected Terminal Output

```
============================================================
Starting Rebrickable ingestion
============================================================
Downloading → parts.csv.gz
Extracting  → parts.csv
Downloading → colors.csv.gz
...
Rebrickable ingestion complete — 4/4 files

============================================================
Starting LDraw ingestion
============================================================
Downloading LDraw complete parts library (~170MB)...
Extracting required parts from zip...
Extracted → 3001.dat
Extracted → 3003.dat
...
Library extracted → 12,400 files
LDraw ingestion complete — 8/8 parts

============================================================
Starting Rebrickable Bronze transformation
============================================================
Processing → parts.csv (8 rows)
Processing → colors.csv (215 rows)
...
Rebrickable Bronze complete — 4/4 files

============================================================
Starting LDraw Bronze transformation
============================================================
Parsing → 3001.dat | coords: 104 rows
Parsing → 3003.dat | coords: 104 rows
...
LDraw Bronze complete — 8/8 parts

============================================================
Starting Rebrickable Silver transformation
============================================================
Merging catalogues...
Merged → 16 rows
Validation passed — no issues found
Rebrickable Silver complete

============================================================
Starting LDraw Silver transformation
============================================================
geometry_description validation passed
geometry_coordinates validation passed
LDraw Silver complete

============================================================
Starting Gold transformation
============================================================
Building Gold JSON → 3001 | valid=True | faces=104
Building Gold JSON → 3003 | valid=True | faces=104
...
Manifest written → manifest.json
Gold transformation complete — 8/8

============================================================
ML READINESS CHECK
============================================================
  3001 → (312, 3) points loaded
  3003 → (312, 3) points loaded
  3005 → (248, 3) points loaded
  3010 → (248, 3) points loaded
  3020 → (268, 3) points loaded
  3070b → (120, 3) points loaded
  3049c → (158, 3) points loaded
  4733 → (408, 3) points loaded
============================================================
Pipeline complete — data is ML ready
```

---

## Re-Running Individual Stages

You can run any stage independently by importing its job function in a temporary script:

```python
# Run only ingestion
from src.ingestion.rebrickable import download_rebrickable_files
from src.ingestion.ldraw import download_ldraw_files

download_rebrickable_files()
download_ldraw_files()
```

```python
# Run only bronze
from src.transformation.bronze.rebrickable.src.DS2B_rebrickable_job import run_rebrickable_bronze
from src.transformation.bronze.ldraw.src.DS2B_ldraw_job import run_ldraw_bronze

run_rebrickable_bronze()
run_ldraw_bronze()
```

```python
# Run only silver
from src.transformation.silver.rebrickable.src.B2S_rebrickable_job import run_rebrickable_silver
from src.transformation.silver.ldraw.src.B2S_ldraw_job import run_ldraw_silver

run_rebrickable_silver()
run_ldraw_silver()
```

```python
# Run only gold
from src.transformation.gold.src.S2G_gold_job import run_gold

run_gold()
```

---

## Adding New Parts

1. Open `config.py`
2. Add part IDs to `PARTS_TO_PROCESS`:

```python
PARTS_TO_PROCESS = [
    "3001",   # Brick 2x4
    "3003",   # Brick 2x2
    "3622",   # Brick 1x3  ← new
]
```

3. Delete `data/raw/ldraw/*.dat` files (keep `library/`)
4. Re-run `python main.py`

The pipeline will download only the new `.dat` files and reprocess all layers.

---

## Resetting the Pipeline

To do a full clean reset:

```bash
# Delete all data (raw and processed)
rm -rf data/

# Delete logs
rm -rf logs/

# Re-run
python main.py
```

---

## What Gets Created

After a successful run your `data/` folder contains:

```
data/
├── raw/
│   ├── ldraw/
│   │   ├── 3001.dat              ← 8 target parts
│   │   ├── 3003.dat
│   │   └── library/              ← full LDraw library (~400MB)
│   └── rebrickable/
│       ├── parts.csv
│       ├── colors.csv
│       ├── part_categories.csv
│       └── inventory_parts.csv
└── processed/
    ├── bronze/
    │   ├── geometry/
    │   │   ├── geometry_description.csv   (8 rows)
    │   │   └── geometry_coordinates.csv   (800-1000 rows)
    │   └── catalogue/
    │       ├── parts.csv                  (8 rows)
    │       ├── colors.csv                 (215 rows)
    │       ├── part_categories.csv        (67 rows)
    │       └── inventory_parts.csv        (varies)
    ├── silver/
    │   ├── ldraw/
    │   │   ├── geometry_description.csv   (8 rows + is_valid/issues)
    │   │   └── geometry_coordinates.csv   (rows + is_valid/issues)
    │   └── rebrickable/
    │       └── rebrickable_catalogue.csv  (enriched, single table)
    └── gold/
        ├── parts/
        │   ├── 3001.json
        │   ├── 3003.json
        │   └── ... (8 JSON files)
        └── manifest.json
```