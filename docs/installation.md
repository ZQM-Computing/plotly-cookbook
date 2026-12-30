# Installation and runtime prerequisites

## Documented reference environment

The README records Plotly 7.1.0 and Python 3.12.10 as historical fleet reference versions. GeoJSON dictionaries are sufficient for the documented chart/map concepts; GeoPandas is optional.

Linux/macOS:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -c "import plotly; print(plotly.__version__)"
```

Windows PowerShell:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install "plotly==7.1.0"
python -c "import plotly; print(plotly.__version__)"
```

The four cookbook patterns remain design-only. This verifies package import only, not chart correctness, browser rendering, map tile availability, or export dependencies. Add a lockfile and synthetic HTML/browser assertions before promoting examples.

**Status: isolated Plotly install documented; patterns remain design-only and runtime-unverified.**
