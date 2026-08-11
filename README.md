# svc-binding-jupyter

Jupyter notebook to bulk-enable [HTTPS Service Binding](https://techdocs.akamai.com/property-mgr/docs/https-service-binding) on Akamai Edge Hostnames via the [HAPI API](https://techdocs.akamai.com/edge-hostnames/reference/api), instead of clicking through Control Center one edge hostname at a time.

## Prerequisites

- An Akamai API client with [Edge Hostnames API (HAPI) permissions](https://techdocs.akamai.com/edge-hostnames/reference/api-get-started), configured in `~/.edgerc`.
- Python 3.14 (see `.python-version`).

## Install uv

[uv](https://docs.astral.sh/uv/) is used to manage the Python environment and dependencies.

macOS / Linux:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Windows (PowerShell):

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

See the [uv installation docs](https://docs.astral.sh/uv/getting-started/installation/) for other options.

## Start the notebook

From the project directory, `uv run` will create the virtualenv, install dependencies from `pyproject.toml`, and launch Jupyter:

```bash
uv run jupyter notebook enable-svc-binding.ipynb
```

Then open `enable-svc-binding.ipynb` in the browser tab that opens, and run the cells from top to bottom.

## Usage

Edit the `edge_hostnames` list in the notebook with the full edge hostnames you want to update, e.g.:

```python
edge_hostnames = [
    "api.grinwis.com.edgekey.net",
    "acc.grinwis.com.edgesuite.net",
]
```

The notebook splits each entry into its DNS zone (last two labels, e.g. `edgekey.net`) and edge hostname (everything before it), so you can mix `edgekey.net` and `edgesuite.net` hostnames in one run. Invalid or unavailable edge hostnames are silently skipped.
