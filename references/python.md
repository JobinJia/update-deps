# Python Ecosystem Reference

Concrete commands for updating a Python project to the latest dependency
versions (including major bumps), then testing and building.

## Detect

Inspect the project metadata files, in this order:

```bash
if [ -f pyproject.toml ]; then
  if grep -q '\[tool.poetry\]' pyproject.toml; then
    TOOL=poetry
  elif grep -q '\[tool.uv\]' pyproject.toml || [ -f uv.lock ]; then
    TOOL=uv
  else
    TOOL=pip   # PEP 621 pyproject managed via pip
  fi
elif [ -f requirements.txt ]; then
  TOOL=pip
fi
echo "tool: $TOOL"
```

- `pyproject.toml` with `[tool.poetry]` → poetry
- `pyproject.toml` with `[tool.uv]` or a `uv.lock` → uv
- otherwise `requirements.txt` (or PEP 621 pyproject) → pip

## Update

Update to the latest versions including major releases. Detection order is
poetry → uv → requirements.txt/pip.

poetry (the `up` command comes from the `poetry-plugin-up` plugin):

```bash
poetry up --latest
# Per-package fallback when the plugin is unavailable:
poetry add <pkg>@latest
```

uv:

```bash
uv lock --upgrade
uv sync
```

requirements.txt / pip:

```bash
pip install -U -r requirements.txt
pip freeze > requirements.txt
```

## Test

```bash
# Run pytest if it is installed/configured for the project
if python -m pytest --version >/dev/null 2>&1; then
  pytest
else
  echo "no test runner detected"
fi
```

## Build

```bash
# Build a distribution if pyproject.toml declares a [build-system] backend
if [ -f pyproject.toml ] && grep -q '\[build-system\]' pyproject.toml; then
  python -m build
else
  echo "library import smoke check"
  # e.g.: python -c "import <package>"
fi
```
