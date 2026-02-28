
Data sources · MD
Copy

# Data Sources

This pipeline uses two publicly available, free datasets. Both are downloaded automatically on first run.

---

## Source 1 — LDraw

**URL:** https://library.ldraw.org
**Download:** https://library.ldraw.org/library/updates/complete.zip
**Size:** ~170MB (zip), ~400MB extracted
**License:** CC BY 4.0

### What It Is

LDraw is a community-maintained open standard for LEGO CAD programs. It contains 3D geometry files for every official LEGO part ever produced — over 10,000 parts in total.

### File Format — `.dat`

Every LEGO part is a plain text `.dat` file. Each line is a command:

| Line Type | What It Is | Example |
|-----------|-----------|---------|
| `0` | Comment / metadata | `0 Brick 2 x 4` |
| `1` | Sub-part reference | `1 16 0 0 0 1 0 0 0 1 0 0 0 1 stud.dat` |
| `2` | Line (2 vertices) | `2 24 -40 24 -20 40 24 -20` |
| `3` | Triangle (3 vertices) | `3 16 -20 24 -40 -20 0 -40 20 0 -40` |
| `4` | Quad face (4 vertices) | `4 16 -40 0 -20 -40 24 -20 40 24 -20 40 0 -20` |
| `5` | Optional line | `5 24 -40 24 -20 40 24 -20 ...` |

### Example — 3001.dat (Brick 2x4)

```
0 Brick  2 x  4
0 Name: 3001.dat
0 Author: James Jessiman
0 !LDRAW_ORG Part UPDATE 2004-03
0 !LICENSE Licensed under CC BY 4.0 : see CAreadme.txt

1 16 0 0 0 1 0 0 0 1 0 0 0 1 s\3001s01.dat   ← sub-part reference
4 16 -40 0 -20 -40 24 -20 40 24 -20 40 0 -20  ← direct quad face
4 16 40 0 20 40 24 20 -40 24 20 -40 0 20       ← direct quad face
```

### Sub-Part System

LDraw uses a modular system where geometry is split across multiple files:

```
3001.dat
├── references s\3001s01.dat   ← main body + studs
│   ├── references stud.dat    ← individual stud primitive
│   └── references box5.dat    ← box primitive
```

This pipeline resolves sub-part references **recursively** — following every line type `1` reference until all geometry is extracted. Sub-part files live in:
- `library/parts/s/` — sub-parts
- `library/p/` — primitives (studs, cylinders, etc.)

### What This Pipeline Extracts From LDraw

**geometry_description.csv** — one row per part:
```
part_id | part_name   | author          | license
3001    | Brick 2x4   | James Jessiman  | CC BY 4.0
3003    | Brick 2x2   | James Jessiman  | CC BY 4.0
```

**geometry_coordinates.csv** — one row per geometry line:
```
part_id | line_type | colour | x1  | y1 | z1  | x2  | y2  | z2  | x3 | y3  | z3  | x4  | y4 | z4
3001    | 4         | 16     | -40 | 0  | -20 | -40 | 24  | -20 | 40 | 24  | -20 | 40  | 0  | -20
3001    | 3         | 16     | -20 | 24 | -40 | -20 | 0   | -40 | 20 | 0   | -40 | NULL| NULL| NULL
```

NULL values appear where a line type has fewer than 4 vertices — triangle (type 3) leaves x4/y4/z4 as NULL, line (type 2) leaves x3-z4 as NULL.

---

## Source 2 — Rebrickable

**URL:** https://rebrickable.com/downloads
**License:** Free to use for any purpose
**Update frequency:** Daily

### What It Is

Rebrickable maintains the most comprehensive LEGO catalogue database available publicly. It tracks every official LEGO set, part, colour, and inventory ever produced. The pipeline downloads 4 CSV files from Rebrickable and uses them together to enrich the 3D geometry data with human-readable metadata.

### CSV Files Downloaded

| File | Rows (approx) | Key Columns | Used For |
|------|--------------|-------------|---------|
| `parts.csv` | 60,000+ | part_num, name, part_cat_id, part_material | Part names and material type |
| `colors.csv` | 200+ | id, name, rgb, is_trans | Colour name and hex RGB lookup |
| `part_categories.csv` | 70+ | id, name | Category name lookup (Brick, Plate, Tile etc.) |
| `inventory_parts.csv` | 1M+ | part_num, color_id, quantity | Which colour each part appears in |

### How Files Are Downloaded

Files are served as `.gz` compressed archives. The pipeline:
1. Downloads each `.gz` file from `cdn.rebrickable.com`
2. Extracts to `.csv`
3. Deletes the `.gz` to save disk space
4. Skips download if the `.csv` already exists

### How the 4 Files Join Together

```
parts.csv
  part_num | name        | part_cat_id | part_material
  3001     | Brick 2x4   | 5           | Plastic
       │
       │ JOIN part_cat_id = id
       ▼
part_categories.csv
  id | name
  5  | Brick
       │
       │ JOIN part_num = part_num
       ▼
inventory_parts.csv
  part_num | color_id | quantity
  3001     | 4        | 2
       │
       │ JOIN color_id = id
       ▼
colors.csv
  id | name | rgb    | is_trans
  4  | Red  | B40000 | f
```

**Final silver output — single enriched row:**
```
part_num | part_name | category_name | part_material | color_id | color_name | rgb    | is_trans | quantity
3001     | Brick 2x4 | Brick         | Plastic       | 4        | Red        | B40000 | f        | 2
```

### Join Key — `part_num`

The critical link between LDraw and Rebrickable is the part number. LDraw filenames match Rebrickable `part_num` values exactly:

```
LDraw file  →  3001.dat
Rebrickable →  part_num = "3001"
```

This allows the pipeline to join 3D geometry with catalogue metadata at the Gold layer.

---

## Parts Processed in This Demo

| Part ID | Name | Category |
|---------|------|---------|
| 3001 | Brick 2x4 | Brick |
| 3003 | Brick 2x2 | Brick |
| 3005 | Brick 1x1 | Brick |
| 3010 | Brick 1x4 | Brick |
| 3020 | Plate 2x4 | Plate |
| 3070b | Tile 1x1 | Tile |
| 3049c | Slope | Slope |
| 4733 | Brick with Studs | Brick |

To add more parts, update `PARTS_TO_PROCESS` in `config.py`. The pipeline will automatically download and process them on the next run.