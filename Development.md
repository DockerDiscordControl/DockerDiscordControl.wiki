# Development Guide

How to set up a local development environment, run tests, and contribute to DDC.

## Prerequisites

- **Python 3.10 - 3.12** (CI tests against all three)
- **Docker** (for building/running the container)
- **Git**

## Repository Setup

```bash
git clone <repo-url>
cd DockerDiscordControl

python -m venv venv
source venv/bin/activate        # Linux / macOS
pip install -r requirements.txt # Core + basic dev/test deps
```

`requirements.txt` bundles both runtime and lightweight test dependencies (pytest, pytest-flask, pytest-asyncio). A separate `requirements-test.txt` exists with heavier tooling (coverage, bandit, radon, pylint, mypy, pytest-benchmark, factory-boy, etc.) -- install it if you need the full suite:

```bash
pip install -r requirements-test.txt
```

There is no `.env.example`. Create a `.env` manually if needed:

```bash
FLASK_SECRET_KEY=$(openssl rand -hex 32)
```

> **Note:** There is no `requirements-dev.txt`. There is no `docker-compose.dev.yml` or dedicated dev Docker setup. There are no pre-commit hooks configured (no `.pre-commit-config.yaml`).

## Project Layout

```
DockerDiscordControl/
  app/                  # Application layer
    blueprints/         # Flask route blueprints
    bootstrap/          # App initialization
    bot/                # Bot application layer + startup_steps/
    web/                # Flask factory, config, security
  cogs/                 # Discord slash-command modules
  services/             # Business logic (service-first architecture)
    config/             # Configuration management
    docker_service/     # Docker operations
    docker_status/      # Status fetching, caching, models
    donation/           # Donation system + unified/
    mech/               # Mech evolution system + progress/
    infrastructure/     # Event manager, spam protection, action logging
    discord/            # Embed helpers, UI caching
    scheduling/         # Task scheduler runtime
  utils/                # Shared utilities
  config/               # Runtime JSON configuration (mounted volume)
  templates/            # Jinja2 templates
  tests/                # Test suite (see Testing below)
  scripts/              # Utility & ops scripts
  docker/               # Contains entrypoint.sh
  tools/                # Dev tools (circular import checker, dep graph generator)
  assets/               # Static assets
  cached_animations/    # WebP animation caches
  cached_displays/      # Pre-rendered mech displays
  encrypted_assets/     # Encrypted mech images
  bot.py                # Discord bot entry point
  wsgi.py               # Web UI entry point (imports create_app)
  run.py                # Combined entry point (Waitress + bot in one process)
  Dockerfile            # Alpine multi-stage build
  docker-compose.yml    # Production compose config
  requirements.txt      # Core + basic test deps
  requirements.prod.txt # Production-only deps (installed in Docker image)
  requirements-test.txt # Extended test/quality deps
  pytest.ini            # Pytest configuration
  .flake8               # Flake8 configuration
  .pylintrc             # Pylint configuration
```

Files the old wiki listed that do **not** exist: `gunicorn_config.py`, `supervisord.conf`, `.pre-commit-config.yaml`, `mypy.ini`, `.env.example`, `docker-compose.dev.yml`, `requirements-dev.txt`, `CONTRIBUTING.md` (at root -- an archived copy exists under `docs/archive/`).

## Running Locally

```bash
# Web UI only (Flask dev server)
python wsgi.py

# Discord bot only
python bot.py

# Both together (Waitress + bot, same as production)
python run.py
```

Production uses **waitress** (via `run.py`), not gunicorn. The `gunicorn` package in `requirements.txt` is available for local development use only.

## Branch Strategy and Commit Style

Active branches: `main` (stable releases) and `develop` (integration).

Commits use **emoji prefixes**, not Conventional Commits:

| Emoji | Meaning |
|-------|---------|
| `🔖` | Release |
| `✨` | Feature |
| `🐛` | Bug fix |
| `🔒` | Security |
| `📝` | Docs |
| `🔧` | Config/CI tweak |

## Code Quality Tools

All configs live in the repo root:

**Flake8** (`.flake8`):
- `max-line-length = 100`
- Ignores E203, W503
- Checks: E (pycodestyle errors), F (pyflakes), W (warnings), C90 (mccabe complexity)

**Pylint** (`.pylintrc`):
- `max-line-length = 100`
- Snake_case enforced for functions/variables, PascalCase for classes
- Complexity limits: max-args=10, max-locals=20, max-branches=15

**No mypy config** exists in the repo, though mypy is listed in `requirements-test.txt`.

## Testing

### Framework

**pytest** with these plugins (from `requirements-test.txt`):
- `pytest-asyncio` -- async test support (`asyncio_mode = auto`)
- `pytest-cov` -- coverage (configured for `services/`, `app/`, `utils/`; `--cov-fail-under=80`)
- `pytest-flask` -- Flask test client helpers
- `pytest-xdist` -- parallel execution
- `pytest-benchmark` -- performance benchmarks
- `pytest-html` / `pytest-json-report` -- report generation

### Test Directory Structure

```
tests/
  conftest.py                     # Shared fixtures
  unit/
    cogs/                         # Cog unit tests
    services/                     # Service unit tests
      config/ docker/ donation/ mech/ scheduler/
  integration/
    test_donation_flow.py
  performance/
    test_config_service_performance.py
  security/
    test_security_sast.py         # Bandit SAST checks
  load/
    locustfile.py                 # Locust load test (requires separate locust install)
  test_*.py                       # Additional test modules at top level
```

There is no `tests/fixtures/` directory and no `tests/e2e/` directory.

### Running Tests

```bash
# Run all tests (uses pytest.ini defaults: verbose, coverage, fail-under=80)
python -m pytest

# Unit tests only
python -m pytest tests/unit/ -m unit

# Comprehensive test runner script with options
scripts/run_tests.sh              # Unit tests (default)
scripts/run_tests.sh -a           # All test types
scripts/run_tests.sh -s           # Security tests
scripts/run_tests.sh -p           # Performance benchmarks
scripts/run_tests.sh -j           # Parallel execution
```

Additional test runner scripts: `run_tests_docker.sh`, `run_tests_simple.sh`, `run_tests_unraid.sh`.

## CI/CD (GitHub Actions)

Five workflows in `.github/workflows/`:

| Workflow | Trigger | What it does |
|----------|---------|--------------|
| `tests.yml` | Push to main/v2.0/develop, PRs | Unit tests on Python 3.10, 3.11, 3.12 |
| `code-quality.yml` | Push/PR on .py changes | Cyclomatic complexity (radon), pylint, flake8 |
| `performance-tests.yml` | Push/PR | Performance benchmarks |
| `dependency-checks.yml` | Push/PR | Circular import detection, dependency graphs |
| `docker-publish.yml` | Push to main, tags | Multi-arch Docker Hub publish via Buildx |
| `dockerhub-readme-sync.yml` | Push | Syncs README to Docker Hub |

## Building the Docker Image

```bash
# Via docker-compose
docker-compose build

# Via the rebuild script (stops old container, builds, starts new one)
# Intended for Unraid -- runs docker build + docker run directly
scripts/rebuild.sh
```

There is only one `docker-compose.yml` (production). No separate dev compose file exists.

## Contributing

There is no root-level `CONTRIBUTING.md` (an archived version exists at `docs/archive/CONTRIBUTING.md`). In practice:

1. Create a feature branch from `develop`
2. Follow emoji commit conventions (see above)
3. Ensure tests pass (`python -m pytest`)
4. Open a PR against `main` or `develop`
