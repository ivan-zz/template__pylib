# template__pylib

A [Copier](https://copier.readthedocs.io/) template for **uv-native Python libraries** with hatchling, ruff, mypy, Typer CLI, and IPython integration.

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

### 2. Generate a new project

```bash
copier copy gh:YOUR_USER/template__pylib my-awesome-lib
```

Copier will prompt you for:

| Question | Default | Description |
|---|---|---|
| `project_name` | — | Kebab-case name (e.g. `awesome-lib`) |
| `package_name` | auto-derived | Snake-case Python package (e.g. `awesome_lib`) |
| `version` | `0.1.0` | Initial version |
| `description` | `A Python library.` | Short description |
| `author_name` | `Your Name` | Author name |
| `author_email` | `you@example.com` | Author email |
| `include_docker` | `true` | Generate a Dockerfile? |

### 3. Start developing

```bash
cd my-awesome-lib
uv sync
uv run awesome-lib hello        # test the CLI
uv run pytest                    # run tests
```

## Updating an existing project

If you generated a project from this template earlier and the template has been updated since:

```bash
cd my-awesome-lib
copier update
```

Copier will diff the template changes and merge them, skipping files you've customized.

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
