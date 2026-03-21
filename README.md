# 🐍 Python Project Template

> A batteries-included Python project template with modern tooling, DevContainer support, and CI/CD.

[![CI](https://github.com/dineshkrishna9999/python-template/actions/workflows/ci.yml/badge.svg)](https://github.com/dineshkrishna9999/python-template/actions/workflows/ci.yml)
[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![Ruff](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/ruff/main/assets/badge/v2.json)](https://github.com/astral-sh/ruff)
[![uv](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/uv/main/assets/badge/v0.json)](https://github.com/astral-sh/uv)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Features

- **[uv](https://github.com/astral-sh/uv)** — Lightning-fast Python package manager
- **[Hatchling](https://hatch.pypa.io/)** — Modern build backend with `src` layout
- **[Ruff](https://github.com/astral-sh/ruff)** — Blazing-fast linter & formatter (replaces Black, isort, flake8)
- **[mypy](https://mypy-lang.org/) + [Pyright](https://github.com/microsoft/pyright)** — Dual static type checking (strict mode)
- **[pytest](https://pytest.org/)** — Testing framework with async, parallel, mock, and coverage support
- **[Poe the Poet](https://poethepoet.natn.io/)** — Task runner for common dev workflows
- **[pre-commit](https://pre-commit.com/)** — Git hooks for quality gates
- **[DevContainer](https://containers.dev/)** — One-click reproducible dev environment
- **[GitHub Actions](https://github.com/features/actions)** — CI pipeline with Python version matrix
- **[Dependabot](https://docs.github.com/en/code-security/dependabot)** — Automated dependency updates
- **PEP 561** — `py.typed` marker for typed package support

## Quick Start

### Option 1: Use as GitHub Template

1. Click **"Use this template"** → **"Create a new repository"** on GitHub
2. Clone your new repo
3. Run the setup:

```bash
# Rename the package (replace my_package / my-package with your name)
mv src/my_package src/your_package_name

# Update pyproject.toml:
#   - name, description, authors, urls
#   - [tool.ruff.lint.isort] known-first-party
#   - [tool.hatch.build.targets.wheel] packages

# Install dependencies
uv sync

# Verify everything works
uv run poe check
```

### Option 2: DevContainer (Recommended)

1. Open in VS Code with the [Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)
2. Click **"Reopen in Container"**
3. Everything is automatically set up!

## Development

### Common Tasks

All tasks are run via [Poe the Poet](https://poethepoet.natn.io/):

```bash
uv run poe fmt          # Format code with Ruff
uv run poe lint         # Lint code with Ruff
uv run poe typecheck    # Run mypy + Pyright
uv run poe test         # Run tests with pytest
uv run poe test-cov     # Run tests with coverage report
uv run poe test-fast    # Run tests, stop on first failure
uv run poe check        # Run ALL checks (format, lint, typecheck, test)
uv run poe clean        # Remove build/cache artifacts
```

### Adding Dependencies

```bash
# Runtime dependency
uv add requests

# Dev dependency
uv add --group dev httpx
```

### Project Structure

```
.
├── .devcontainer/       # DevContainer configuration
├── .github/
│   ├── workflows/       # CI/CD pipelines
│   ├── ISSUE_TEMPLATE/  # Issue templates
│   └── dependabot.yml   # Dependency update config
├── scripts/             # Dev scripts
├── src/
│   └── my_package/      # Your package (rename this!)
│       ├── __init__.py
│       └── py.typed     # PEP 561 typed marker
├── tests/               # Test suite
│   ├── conftest.py      # Shared fixtures
│   └── test_*.py        # Test files
├── .editorconfig        # Editor settings
├── .pre-commit-config.yaml
├── poe.toml             # Task runner config
├── pyproject.toml       # Project config (single source of truth)
└── README.md
```

## After Creating From Template

1. **Rename the package**: `mv src/my_package src/your_name`
2. **Update `pyproject.toml`**: name, description, authors, URLs, isort config
3. **Update `README.md`**: Replace this content with your project's docs
4. **Update CI badge URLs** in README to point to your repo
5. **Delete placeholder tests** and write your own
6. **Start coding!** 🎉

## License

[MIT](LICENSE)
