# Installation and runtime prerequisites

## Supported Python environment

The project declares Python 3.10+ and dependencies/extras in `pyproject.toml`. Core packages include DuckDB, Polars, GeoPandas, and PyArrow. Optional extras:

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
```

The project currently uses open-ended lower bounds for several dependencies; a lockfile is needed for byte-for-byte environment reproducibility. Test each optional extra separately and record resolved package versions. The `[all]` extra may be substantially heavier and should not be installed by default.

**Status: base/dev/optional-extra installation paths already declared; lockfile and exact optional integration matrix remain improvement items.**
