# Testing

The project uses `pytest` for unit testing. Tests are organised to mirror the source structure — each pipeline layer and utility has its own test folder.

---

## Test Structure

```
tests/
├── src/
│   ├── ingestion/               ← ingestion tests
│   └── transformation/
│       ├── bronze/              ← bronze layer tests
│       ├── silver/              ← silver layer tests
│       └── gold/                ← gold layer tests
└── utils/
    ├── logger/                  ← logger tests
    └── http_client/             ← http client tests
```

---

## Running Tests

```bash
# Run all tests
pytest tests/

# Run specific layer
pytest tests/src/transformation/bronze/
pytest tests/src/transformation/silver/
pytest tests/src/transformation/gold/

# Run ingestion tests
pytest tests/src/ingestion/

# Run utility tests
pytest tests/utils/

# Verbose output — shows each test name
pytest tests/ -v

# With coverage report
pytest tests/ --cov=src --cov=utils

# Stop on first failure
pytest tests/ -x
```

---

## What Each Layer Tests

### Bronze Tests — `tests/src/transformation/bronze/`

Tests for `DS2B_ldraw.py`:
- Valid `.dat` file is parsed correctly
- Description extracts part name, author, license
- Line type 4 (quad) produces 4 vertices
- Line type 3 (triangle) produces 3 vertices with x4/y4/z4 as None
- Line type 2 (line) produces 2 vertices
- Malformed lines return None without crashing
- Sub-part references are resolved when library path provided

Tests for `DS2B_rebrickable.py`:
- Required columns are kept
- Columns not in `keep_columns` are dropped
- `filter_by_parts=True` filters rows correctly
- `filter_by_parts=False` keeps all rows
- Missing column raises `ValueError`
- Whitespace is stripped from string values

### Silver Tests — `tests/src/transformation/silver/`

Tests for `B2S_ldraw.py`:
- Valid description row returns `is_valid=True`
- Row with null `part_name` returns `is_valid=False` and `issues="missing_part_name"`
- Valid quad coordinates return `is_valid=True`
- Invalid line type returns `is_valid=False`
- Triangle missing x3 returns `is_valid=False` and flags `missing_vertex_x3`
- Non-numeric coordinate value is flagged

Tests for `B2S_rebrickable.py`:
- All 4 CSVs merge into single output correctly
- Part name from `parts.csv` appears in output
- Category name from `part_categories.csv` appears in output
- Colour name and RGB from `colors.csv` appear in output
- Quantity from `inventory_parts.csv` appears in output
- Missing required column is flagged in issues

### Gold Tests — `tests/src/transformation/gold/`

Tests for `S2G_gold.py`:
- Valid part produces non-empty JSON
- Geometry stats are computed correctly
- Quad face produces 4 vertices in output
- Triangle face produces 3 vertices with no NULL vertices in output
- Missing rebrickable data produces `None` for colour fields
- `is_valid=True` when no issues found
- `quality_issues` list is populated when issues exist

### Utility Tests — `tests/utils/`

Tests for `logger/`:
- `get_logger()` returns a logger instance
- Logger creates `info.log` and `error.log` files
- Error messages appear only in `error.log`
- Info messages appear in `info.log`
- Same logger name returns same instance (no duplicate handlers)

Tests for `http_client/`:
- `download_file()` creates destination file
- Missing destination folder is created automatically
- HTTP 404 raises `HTTPError`
- Returns `True` on success, `False` on failure

---

## Writing New Tests

Follow this pattern for any new test:

```python
# tests/src/transformation/bronze/test_DS2B_ldraw.py

import pytest
from pathlib import Path
from src.transformation.bronze.ldraw.src.DS2B_ldraw import parse_dat_file


def test_parse_quad_line():
    """Line type 4 should produce 4 vertices."""
    # Arrange — create a minimal .dat file
    dat_content = "4 16 -40 0 -20 -40 24 -20 40 24 -20 40 0 -20\n"
    tmp_path = Path("tests/fixtures/test_part.dat")
    tmp_path.parent.mkdir(parents=True, exist_ok=True)
    tmp_path.write_text(dat_content)

    # Act
    description, coordinates = parse_dat_file(
        dat_path            = tmp_path,
        geometry_line_types = [2, 3, 4]
    )

    # Assert
    assert len(coordinates) == 1
    assert coordinates[0]["line_type"] == 4
    assert coordinates[0]["x1"] == -40.0
    assert coordinates[0]["x4"] == 40.0
    assert coordinates[0]["z4"] == -20.0

    # Cleanup
    tmp_path.unlink()


def test_parse_triangle_nulls_fourth_vertex():
    """Line type 3 should leave x4/y4/z4 as None."""
    dat_content = "3 16 -20 24 -40 -20 0 -40 20 0 -40\n"
    tmp_path = Path("tests/fixtures/test_triangle.dat")
    tmp_path.parent.mkdir(parents=True, exist_ok=True)
    tmp_path.write_text(dat_content)

    description, coordinates = parse_dat_file(
        dat_path            = tmp_path,
        geometry_line_types = [2, 3, 4]
    )

    assert coordinates[0]["x4"] is None
    assert coordinates[0]["y4"] is None
    assert coordinates[0]["z4"] is None

    tmp_path.unlink()
```

---

## Test Fixtures

Store reusable test data in `tests/fixtures/`:

```
tests/
└── fixtures/
    ├── sample_3001.dat          ← minimal .dat file for testing
    ├── sample_parts.csv         ← small parts CSV for testing
    └── sample_coordinates.csv   ← small coordinates CSV for testing
```

This avoids tests depending on real downloaded data and makes tests fast and reproducible.