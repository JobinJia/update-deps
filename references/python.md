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

> **Run inside the project's virtualenv.** `pip` and `pip freeze` act on the
> currently active environment. Outside a venv this upgrades the wrong
> packages and, worse, pollutes `requirements.txt` with every unrelated/global
> package. Activate the project venv first (e.g. `. .venv/bin/activate`).

> **`pip install -U -r requirements.txt` does NOT reach new majors.** A pinned
> (`pkg==1.2.3`) or capped (`pkg<2`) line constrains pip, so `-U` stays within
> that constraint. To take a major you must drop the constraint first.

If the project uses **pip-tools** (a `requirements.in` of direct deps), upgrade
through it — it resolves and re-pins transitive deps correctly:

```bash
pip install -U pip-tools
pip-compile --upgrade -o requirements.txt requirements.in
pip-sync requirements.txt
```

Otherwise, for a flat `requirements.txt`, upgrade only the **direct** deps to
latest, then re-pin only those (never `pip freeze` the whole environment back
into the file):

```bash
cp requirements.txt requirements.txt.bak

# Direct requirements only: drop comments, blank lines, and -r/-e/-c include
# and option lines (which start with '-'); strip inline comments.
grep -vE '^\s*(#|-|$)' requirements.txt | sed -E 's/[[:space:]]*#.*$//' > .direct-reqs

# Names to upgrade: strip the version constraint and any env marker (';'),
# keep extras like pkg[extra] so optional deps still install.
sed -E 's/[[:space:]]*;.*$//; s/[<>=!~].*$//; s/[[:space:]]+//g' .direct-reqs > .upgrade-list
pip install -U $(tr '\n' ' ' < .upgrade-list)

# Re-pin ONLY the direct deps to their resolved versions. Query pip per
# package (by bare name, extras stripped) instead of freezing everything.
: > requirements.txt
sed -E 's/\[[^]]*\].*$//; s/[<>=!~;].*$//; s/[[:space:]]+//g' .direct-reqs \
  | while read -r name; do
      [ -z "$name" ] && continue
      ver=$(pip show "$name" 2>/dev/null | awk '/^Version:/{print $2}')
      [ -n "$ver" ] && echo "${name}==${ver}" >> requirements.txt
    done
rm -f .direct-reqs .upgrade-list
```

Edge cases the script does not cover — adapt by hand: VCS/URL requirements
(`pkg @ git+https://…`), environment markers you want to preserve, and extras
in the re-pinned output (the loop re-pins by bare name). Delete
`requirements.txt.bak` before committing.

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
