# template__pylib

A [Copier](https://copier.readthedocs.io/) template for **uv-native Python libraries** with hatchling, ruff, mypy, Typer CLI, and IPython integration.

Designed for the common workflow: scaffold a library **inside an existing repo** and install it as an editable dependency.

## What you get

| Feature | Detail |
|---|---|
| Package manager | **uv** (lockfile, dependency groups) |
| Build backend | **hatchling** (src-layout) |
| Linting / formatting | **ruff** (strict rule set) |
| Type checking | **mypy** (strict mode) |
| CLI | **Typer** skeleton with example command |
| IPython | `%load_ext` extension with TODO scaffolding |
| Docker | Multi-stage Dockerfile optimised for uv (optional) |
| Tests | **pytest** smoke tests that pass immediately |

## Quick Start

### 1. Install Copier

```bash
# With uv (recommended)
uv tool install copier

# Or with pipx
pipx install copier
```

### 2. Scaffold the library inside your repo

```bash
cd my-repo                    # your existing project
copier copy gh:YOUR_USER/template__pylib my-lib
```

This creates a `my-lib/` subdirectory with a full Python package ready to go.

### 3. Install it as an editable dependency

```bash
# From the repo root
uv add --editable ./my-lib
```

This adds `my-lib` to your repo's `pyproject.toml`:

```toml
dependencies = [
    "my-lib",
]

[tool.uv.sources]
my-lib = { path = "my-lib", editable = true }
```

Changes to `my-lib/src/my_lib/` are reflected immediately — no reinstall needed.

### 4. Use it

```python
from my_lib import __version__
from my_lib.cli import app
```

## Alternative: uv workspace

For monorepo setups, add the library as a workspace member instead:

```toml
# In your repo's pyproject.toml
[tool.uv.workspace]
members = ["my-lib"]
```

Then `uv sync` from the repo root automatically resolves and installs the library as editable.

## Standalone use

The generated library also works as a standalone project:

```bash
copier copy gh:YOUR_USER/template__pylib my-awesome-lib
cd my-awesome-lib
uv sync
uv run my-awesome-lib          # test the CLI
uv run pytest                   # run tests
```

## Copier prompts

| Question | Default | Description |
|---|---|---|
| `project_name` | — | Kebab-case name (e.g. `awesome-lib`) |
| `package_name` | auto-derived | Snake-case Python package (e.g. `awesome_lib`) |
| `version` | `0.1.0` | Initial version |
| `description` | `A Python library.` | Short description |
| `author_name` | `Your Name` | Author name |
| `author_email` | `you@example.com` | Author email |
| `include_docker` | `false` | Generate a Dockerfile? |

## Updating

If the template has been updated since you generated your library:

```bash
cd my-lib
copier update
```

Copier diffs the template changes and merges them, skipping files you've customized.

## Template structure

```
template__pylib/
├── copier.yml                              # Template questions & config
├── README.md                               # This file (template docs)
└── project/                                # Template source
    ├── pyproject.toml.jinja
    ├── .gitignore
    ├── README.md.jinja
    ├── Dockerfile.jinja                    # Conditional on include_docker
    ├── src/
    │   └── {{package_name}}/
    │       ├── __init__.py.jinja
    │       ├── cli.py.jinja
    │       └── ipython_ext.py.jinja
    └── tests/
        ├── conftest.py.jinja
        └── test_core.py.jinja
```

## License

MIT
