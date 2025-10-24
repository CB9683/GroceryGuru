# GroceryGuru Development Environment

This project uses a dedicated Conda environment to keep the Python-based tooling (data utilities, code generation helpers, formatting, and tests) isolated from the system installation.

## Create or Update the Environment

```
conda env create -f environment.yml
```

If the environment already exists, update it instead of recreating:

```
conda env update -f environment.yml --prune
```

## Activate the Environment

```
conda activate groceryguru-dev
```

## Deactivate When Finished

```
conda deactivate
```

The toolchain includes `typer`, `jinja2`, `rich`, `httpx`, `pydantic`, and QA utilities (`pytest`, `pytest-asyncio`, `black`, `ruff`, `mypy`, `pre-commit`) to support scaffolding scripts, data preparation, and test automation.

## Enable Git Hooks (once a repo exists)

With the environment active, install the pre-commit hooks defined in `.pre-commit-config.yaml` after initialising git:

```
pre-commit install
pre-commit run --all-files
```
