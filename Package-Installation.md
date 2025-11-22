For simplicity's sake the TOML with [Poetry](https://python-poetry.org/) handles all of this.

:information_source: Poetry can be installed system wide or just within a venv itself. This is for the venv version

For individual packages:
```
uv pip install
```

For all packages with the same versions as the stable version:
```
uv pip install poetry
poetry config virtualenvs.in-project true
poetry install
```

Alternative with no dev packages use:
```
poetry install --no-dev
```

