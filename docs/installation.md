# Installation and runtime prerequisites

## Supported Python environment

The project declares Python 3.10+ and dependencies/extras in `pyproject.toml`. Core packages include DuckDB 1.5.6 (exactly pinned), Polars, GeoPandas, and PyArrow. The README's base DuckDB requirement must match that exact pin. Optional extras:

- `[dev]` — test/lint tooling.
- `[cog]` — Rasterio and rio-cogeo integrations.
- `[spark]` — Spark integration.
- `[all]` — broader/heavier integration set.

Create a project-local environment:

Linux/macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e .
python -m pip install -e ".[dev]"
python -m pytest
```

Windows PowerShell:

```powershell
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -e .
python -m pip install -e ".[dev]"
python -m pytest
```

Install optional integrations only when needed:

```bash
python -m pip install -e ".[cog]"
python -m pip install -e ".[spark]"
java -version
spark-submit --version
```

The project currently uses open-ended lower bounds for several dependencies; a lockfile is needed for byte-for-byte environment reproducibility. Test each optional extra separately and record resolved package versions. The `[all]` extra may be substantially heavier and should not be installed by default.

### COG extra

Install with `python -m pip install -e ".[cog]"`, then run `python examples/01-cog-creation/run.py`. This example uses Rasterio, rio-cogeo, GeoPandas, NumPy, Shapely, and PyArrow from the base/COG dependency sets. The example creates synthetic local files only.

### Spark extra

The Spark example needs a Java runtime in addition to the optional PySpark package. Current Apache Spark 4.x documentation requires Java 17 or later and a correctly configured `JAVA_HOME`; confirm `java -version`, `JAVA_HOME`, and `spark-submit --version` before running. The Spark example is a local PySpark Parquet/Hive-partition test, not a cluster deployment and not a spatial/Sedona test.

### DuckDB extension downloads

The DuckDB integration executes `INSTALL spatial` and `INSTALL h3 FROM community`. Those extensions are fetched at first use, so the first run requires outbound network access to the configured DuckDB extension repositories. This is separate from Python package installation and from dataset downloads. In offline environments, pre-stage and verify the exact extension artifacts in a controlled cache before running; the cookbook does not yet provide an offline extension bundle.

**Status: base/dev/optional-extra installation paths already declared; lockfile and exact optional integration matrix remain improvement items.**
