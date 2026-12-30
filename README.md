# GeoParquet Cookbook

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg) ![GitHub](https://img.shields.io/github/stars/ZQM-Computing/geoparquet-cookbook?style=social)
![CI](https://github.com/ZQM-Computing/geoparquet-cookbook/actions/workflows/ci.yml/badge.svg)

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Computing — Geospatial Engineering & Scientific Computing</strong><br>
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a> •
  <a href="https://github.com/ZQM-Labs">ZQM Labs</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

## Purpose and scope

A **GeoParquet cookbook for columnar geospatial data engineering and analytics**. Examples cover partitioning, predicate pushdown, geometry and CRS metadata, and interoperability with DuckDB, Apache Spark, Polars, and GeoPandas. The current Spark example validates Parquet reads and Hive partition handling; it does not execute spatial operations with Apache Sedona. Designed for data engineers and GIS developers building portable analytical pipelines; validate schema/version compatibility, metadata preservation, and performance on your own data because benchmark results depend on the environment and workload.

Data engineers, data scientists, and analytics engineers who work with large-scale geospatial data in columnar formats.

A practical guide and reference implementation for working with [GeoParquet](https://geoparquet.org/) — an open, columnar format for geospatial data built on Apache Parquet.

Built for **data engineers** and **data scientists** who need interoperable geospatial analytics. Actual storage savings and query speed depend on geometry complexity, column selection, partition layout, compression, engine versions, and workload; benchmark representative data before choosing a format or layout.

- **Columnar storage** — Read only the columns you need; skip geometry when you only need attributes.
- **Compression** — Parquet's encoding + snappy/zstd dramatically reduces file sizes vs. GeoJSON/Shapefile.
- **Interoperability** — Works natively with DuckDB, Polars, Spark, GeoPandas, and dask-geopandas.
- **Cloud-native** — S3 / GCS / Azure Blob with partition pruning and predicate pushdown.
- **Standardized metadata** — GeoParquet 1.1 metadata embeds CRS, geometry types, and encoding.

## Status

**Status:** Active, public.

**What this repository is:** GeoParquet patterns — a practical guide and reference implementation for the open columnar geospatial format: partitioning, predicate pushdown, standardized metadata, and interoperability with DuckDB, Spark, Polars, and GeoPandas.

**What it contributes:** Part of the ZQM Computing public geospatial portfolio — reference repositories that document geospatial engineering methods across the stack. This repository provides reusable GeoParquet examples and operational notes for adapting to a team's own data, schemas, dependency versions, and deployment constraints. Treat the examples as starting points to review and test, not as drop-in production components. The umbrella index for the series is [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks).

**Standing:** This repository is maintained independently. Automated checks cover only the paths and environments configured in its workflows; they do not establish production readiness or operational certification. No production deployment is declared to depend on it. The ZQM Observatory consumes a pinned synthetic GeoParquet/DuckDB handoff in CI; that test integration is not a production runtime dependency.

## Installation

See [docs/installation.md](docs/installation.md) for software setup, platform prerequisites, and verification boundaries.

## Prerequisites

- Python >= 3.10
- `duckdb` == 1.5.6 (pinned in `pyproject.toml`)
- `polars` >= 1.0
- `geopandas` >= 1.0
- `pyarrow` >= 15.0
- `rasterio` and `rio-cogeo` (optional; required only for the COG example and installed by the `[cog]` extra)

Run these commands from a local clone, preferably inside a virtual environment:

```bash
python -m venv .venv
# Linux/macOS:
source .venv/bin/activate
# Windows PowerShell:
# .venv\\Scripts\\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -e .
```

For the repository's default automated tests and lint tooling, install the development extra instead of the base package:

```bash
python -m pip install -e ".[dev]"
python -m pytest
```

The `[cog]` and `[spark]` extras are optional and are described below. The `[all]` extra installs a broader set of integrations and may be substantially heavier.

## Quickstart

```python
from pathlib import Path

import duckdb
import geopandas as gpd
import polars as pl

output = Path("data/buildings.parquet")
output.parent.mkdir(parents=True, exist_ok=True)

# Create a tiny deterministic fixture; no external dataset is downloaded.
gdf = gpd.GeoDataFrame(
    {"building_id": [1, 2], "kind": ["inside", "outside"]},
    geometry=gpd.points_from_xy([-122.45, -121.0], [37.75, 38.0]),
    crs="EPSG:4326",
).rename_geometry("geom")
gdf.to_parquet(output, index=False)

# Inspect the Parquet schema with Polars.
df = pl.scan_parquet(output)
print(df.collect_schema())

# Query the WKB geometry with DuckDB Spatial.
con = duckdb.connect()
try:
    # DuckDB may download its Spatial extension on first use; network access
    # may be required even though this example does not download a dataset.
    con.execute("INSTALL spatial; LOAD spatial;")
    result = con.execute(
        """
        SELECT building_id, kind
        FROM read_parquet(?)
        WHERE ST_Intersects(
            ST_GeomFromWKB(geom),
            ST_MakeEnvelope(-122.5, 37.7, -122.4, 37.8)
        )
        ORDER BY building_id
        """,
        [output.as_posix()],
    ).fetchall()
    assert result == [(1, "inside")]
    print(result)
finally:
    con.close()
```

## Examples / Patterns

### Measured format-performance stories

The [evidence-first format guide](docs/measured-format-stories.md) explains how to publish GeoParquet/GeoJSON file-size and query comparisons with measured bytes, versioned synthetic fixtures, round-trip validation and clear uncertainty. Run `python examples/06-performance/run.py` to generate `output/format-story.metrics.json`. This example does **not** benchmark Shapefile or GeoPolars, nor establish universal speedups.

### Repository Structure

```text
geoparquet-cookbook/
├── examples/
│   ├── 01-creation/              # Basic GeoParquet write/read and metadata inspection
│   ├── 01-cog-creation/          # Optional COG creation and GeoParquet footprint index
│   ├── 02-partitioning/          # Hive partitioning strategies for spatial data
│   ├── 03-predicate-pushdown/    # Row-group and page-level filtering
│   ├── 04-duckdb-integration/    # DuckDB for local & serverless analytics
│   ├── 05-spark-integration/     # PySpark + Sedona/GeoMesa at scale
│   └── 06-performance/           # Benchmarks: Parquet vs GeoParquet vs GeoPackage
├── tests/
│   └── test_patterns.py          # Core pattern validation tests
├── pyproject.toml
├── README.md
├── LICENSE
└── CONTRIBUTING.md
```

### Usage

After [Installation](#installation), run the [Quick Start](#quickstart), then
review the [Examples](#examples). Examples differ in their runtime needs and
maturity: some require optional extras, Java/Spark, or a spatial extension, and
some are demonstrations rather than production-ready pipeline components.
Adapt them to your schema, CRS, data volume, security requirements, and target
runtime; validate results and performance on representative data before use.

```bash
python examples/01-creation/run.py

# Optional: create a COG (requires the `[cog]` extra; see below)
python -m pip install -e ".[cog]"
python examples/01-cog-creation/run.py
```

### Examples

| # | Topic | Engine | Key Concepts |
|---|-------|--------|--------------|
| 01 | GeoParquet Creation | GeoPandas / PyArrow | Write/read round trip, schema and metadata inspection |
| 01b | COG Creation | Rasterio / rio-cogeo | Cloud-Optimized GeoTIFF, validation, footprint index (optional `cog` extra) |
| 02 | Partitioning | GeoPandas / Polars | Hive partitioning, spatial index |
| 03 | Predicate Pushdown | DuckDB / Polars | Row-group filtering, bloom filters |
| 04 | DuckDB Integration | DuckDB + geoparquet extension | In-process analytics, httpfs, spatial index |
| 05 | Spark Integration | PySpark | Parquet reads, Hive partition values, row-count conservation |
| 06 | Performance | Polars / DuckDB / GeoPandas | Benchmarks, file size, query latency |

### Optional integrations

### COG creation and footprint indexing

The COG example generates a deterministic sample GeoTIFF, translates it to a
Cloud-Optimized GeoTIFF, validates the COG layout, and writes the raster
footprint and asset name to GeoParquet. It does not require external data.

```bash
python -m pip install -e ".[cog]"
python examples/01-cog-creation/run.py
```

The `cog` extra supplies Rasterio and rio-cogeo. The script exits with an
installation hint when these optional packages are unavailable.

### PySpark

The Spark example is an executable Parquet/Hive-partitioning integration check.
It validates that all 1,000 fixture rows are accounted for and reports the
residential partition summary. The example reads and retains the `geom` column as stored Parquet data but
does not decode it into a spatial type or run spatial predicates/joins.
Apache Sedona or another compatible spatial engine would be an additional
integration, not a dependency or demonstrated capability in this example.

Run the producer before the Spark consumer:

```bash
python -m pip install -e ".[spark]"
python examples/02-partitioning/run.py
spark-submit examples/05-spark-integration/run.py
```

The example requires Java 17 or later, a working `JAVA_HOME`, and the `spark-submit` executable installed by the optional PySpark extra. Verify them with `java -version`, `echo "$JAVA_HOME"` (PowerShell: `$env:JAVA_HOME`), and `spark-submit --version`. On Windows, use a supported terminal with Java on `PATH`; the repository does not supply a separate Spark cluster. It is not part of the default dependency set.

## Validation

For setup instructions, reproducible examples, data provenance, CRS/SRID assumptions, security guidance, and dependency labels, follow the [ZQM geospatial repository documentation standard](https://github.com/ZQM-Computing/geospatial-cookbooks/blob/main/docs/repository-documentation-standard.md).

The configured CI workflow is the source of truth for automated checks. A passing workflow establishes only that its checks passed for that commit; it does not certify production deployment or prove that every dependency and operating environment was covered.

## Coordinate reference systems and spatial semantics

GeoParquet stores geospatial metadata alongside Parquet data, including geometry encoding and CRS metadata where supplied. The examples demonstrate WKB geometry and metadata interoperability; they do not make every dataset's CRS valid or consistent automatically. Inspect the `geo` metadata and coordinate units after conversion, and explicitly transform data when a workflow requires a particular CRS. A successful Parquet read or predicate pushdown does not establish spatial accuracy.

## Data provenance and licensing

The tiny deterministic fixtures are synthetic and are used to validate schema, metadata, partitioning, and query patterns. They are not real property, infrastructure, or environmental observations. The real-data comparisons and performance examples must retain source, retrieval date, license, CRS, and transformation context when adapted. Repository code is MIT-licensed; Apache Parquet, DuckDB, Polars, GeoPandas, PyArrow, optional Spark/COG dependencies, and external datasets retain their own licenses and terms.

## Performance and operational limits

The measured format-performance stories are workload-specific observations, not universal savings or query-speed guarantees. Geometry complexity, selected columns, partition strategy, compression, metadata layout, engine versions, cache state, and storage medium affect results. The Spark example validates Parquet reads and Hive partition handling; it does not run spatial operations with Apache Sedona. Benchmark representative data before choosing a format or deployment layout.

## Security

Treat Parquet files, metadata, and source paths as untrusted inputs. Review remote asset URLs and file paths before running optional integrations; keep credentials and private datasets out of source control and generated artifacts. Do not assume columnar storage or geometry aggregation anonymizes sensitive location data. Report vulnerabilities through the repository's private reporting channel if configured; otherwise use GitHub's private vulnerability reporting.

## Relationships

- **Embedded spatial analytics:** [duckdb-spatial-cookbook](https://github.com/ZQM-Computing/duckdb-spatial-cookbook) demonstrates DuckDB Spatial query patterns.
- **Server-side storage:** [postgis-cookbook](https://github.com/ZQM-Computing/postgis-cookbook) covers PostgreSQL/PostGIS patterns.
- **Raster assets:** [cog-cookbook](https://github.com/ZQM-Computing/cog-cookbook) covers Cloud Optimized GeoTIFF workflows.
- **Index:** [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) is a documentation index; links do not imply shared runtime dependencies.

### More from this series

- [postgis-cookbook](https://github.com/ZQM-Computing/postgis-cookbook) — PostGIS SQL examples: spatial indexing, joins & KNN, SRID management, vector tiles, data quality, partitioning
- [duckdb-spatial-cookbook](https://github.com/ZQM-Computing/duckdb-spatial-cookbook) — DuckDB Spatial patterns for analytical geospatial SQL: GeoParquet, spatial joins, KNN, H3 aggregation — no server required
- [pgrouting-cookbook](https://github.com/ZQM-Computing/pgrouting-cookbook) — pgRouting network analysis on PostGIS: shortest path, driving distance, isochrones, turn restrictions, traffic-aware routing
- [geopandas-cookbook](https://github.com/ZQM-Computing/geopandas-cookbook) — GeoPandas/Shapely patterns for Python geospatial workflows: spatial joins, CRS handling, overlays, interpolation, performance
- [gdal-cookbook](https://github.com/ZQM-Computing/gdal-cookbook) — GDAL/OGR command-line patterns: conversion, reprojection, clipping, mosaicking — runnable examples; validate against your GDAL version and target data
- [stac-cookbook](https://github.com/ZQM-Computing/stac-cookbook) — STAC patterns for geospatial data discovery: catalogs, item validation, search API, bulk operations, cloud deployment
- [maplibre-cookbook](https://github.com/ZQM-Computing/maplibre-cookbook) — MapLibre GL JS patterns for frontend vector tile rendering: custom layers, 3D terrain, performance tuning, interactive maps
- [cog-cookbook](https://github.com/ZQM-Computing/cog-cookbook) — Cloud Optimized GeoTIFF patterns: creation, validation, TiTiler serving, xarray integration, performance benchmarking
- [h3-cookbook](https://github.com/ZQM-Computing/h3-cookbook) — H3 hexagonal grid patterns: indexing, aggregation, visualization, grid comparisons, performance benchmarks
- [qgis-resources](https://github.com/ZQM-Computing/qgis-resources) — QGIS expressions, PyQGIS snippets, Processing scripts, styles, and QField field-collection guides
- [geospatial-api-reference](https://github.com/ZQM-Computing/geospatial-api-reference) — OGC API – Features reference implementation with FastAPI and PostGIS backends
- [ollama-fleet-cookbook](https://github.com/ZQM-Computing/ollama-fleet-cookbook) — Ollama fleet operations: model management, health checks, load-spreading, VRAM budgeting, dependency-light RAG
- [proxmox-ceph-operations](https://github.com/ZQM-Computing/proxmox-ceph-operations) — Proxmox VE + Ceph operations runbooks: health checks, backup discipline, OSD replacement, upgrade checklists
- [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) — Umbrella index for all ZQM geospatial pattern repos

## Maintenance

Maintained independently by ZQM Computing. The package metadata currently allows Python 3.10+; CI installs Python 3.12 on its configured self-hosted Linux runner. Current CI checks and dated benchmark artifacts apply only to the tested commit and environment. Markdown-only changes are excluded by workflow path filters, so a README update may not trigger the CI workflow.

## Contributing

See [CONTRIBUTING.md](https://github.com/ZQM-Computing/geoparquet-cookbook/blob/main/CONTRIBUTING.md).

*Part of [ZQM Computing](https://github.com/ZQM-Computing) — geospatial engineering, scientific computing, and infrastructure patterns; the geospatial arm of [ZQM Labs](https://zqmlabs.com), makers of Z's Quests & Mischief location games.*

<!-- ZQM-FOOTER-START -->
<!-- markdownlint-disable MD033 -->
---

<p align="center">
  <em>Geospatial engineering · Scientific computing · Reproducible patterns</em><br>
  <a href="https://github.com/ZQM-Labs">ZQM Labs</a> •
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-FOOTER-END -->

## License

MIT — see [LICENSE](https://github.com/ZQM-Computing/geoparquet-cookbook/blob/main/LICENSE).
