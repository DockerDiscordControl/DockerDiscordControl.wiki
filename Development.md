# Development Guide

How to set up a local development environment, run tests, and contribute to DDC.

## Prerequisites

- **Python 3.14** (the Python the Docker image ships; every CI workflow uses it)
- **Docker** (for building/running the container)
- **Node.js** (optional; the web panel's JavaScript tests in `tests/js/` skip without it)
- **Git**

## Repository Setup

```bash
git clone <repo-url>
cd DockerDiscordControl

python -m venv venv
source venv/bin/activate                 # Linux / macOS
pip install -r requirements.prod.txt     # What the image installs
pip install -r requirements-test.txt     # pytest + plugins, linters, coverage
```

This is the combination CI installs. `requirements.txt` also exists (runtime packages plus pytest, pytest-flask and pytest-asyncio), but it has no upper bounds and still lists packages the image no longer ships (APScheduler, PyYAML, python-json-logger, flask-limiter, limits), so a green run with it does not prove the image.

There is no `.env.example`. Create a `.env` manually if needed:

```bash
FLASK_SECRET_KEY=$(openssl rand -hex 32)
```

> **Note:** There is no `requirements-dev.txt`, no `docker-compose.dev.yml` or dedicated dev Docker setup, and no pre-commit hooks (no `.pre-commit-config.yaml`).

## Project Layout

```
DockerDiscordControl/
  app/                  # Application layer
    blueprints/         # Flask route blueprints (incl. backup_routes)
    bootstrap/          # App initialization, runtime tweaks, web port
    bot/                # Bot application layer + startup_steps/
    web/                # Flask factory, config, security, tls.py, two_factor.py
    static/ templates/  # Panel assets
  cogs/                 # Discord slash commands, views and loops
  services/             # Business logic (service-first architecture)
    admin/              # Admin users
    automation/         # Auto-actions, container watchdog, maintenance, alarm webhook, image updates
    config/             # Configuration management, backup/restore
    docker_proxy/       # The Docker allowlist proxy (runs as its own user)
    docker_service/     # Docker operations
    docker_status/      # Status fetching, caching, performance profiles
    donation/           # Donation system + unified/
    infrastructure/     # Event manager, spam protection, action log, container status
    mech/               # Mech evolution system + progress/ + defaults/
    member_count/       # Status-channel member counting
    scheduling/         # Task scheduler runtime
    status/ discord/ translation/ web/
  utils/                # Shared utilities
  locales/              # Translations (40 languages)
  config/               # Runtime JSON configuration (mounted volume)
  templates/            # Jinja2 templates
  tests/                # Test suite (see Testing below)
  scripts/              # Ops and test scripts, incl. entrypoint.sh
  tools/                # Dev tools (circular import checker, dep graph generator)
  assets/               # Source assets (not copied into the image)
  cached_animations/    # Pre-generated mech animations (shipped in the image)
  cached_displays/      # Pre-rendered mech displays (shipped in the image)
  bot.py                # Discord bot entry point
  wsgi.py               # WSGI app (imports create_app)
  run.py                # Production entry point (web UI thread + bot in one process)
  Dockerfile            # Alpine 3.24 multi-stage build
  docker-compose.yml    # Production compose config
  requirements.txt      # Runtime + basic test deps (no upper bounds)
  requirements.prod.txt # Installed in the Docker image
  requirements-test.txt # Test/quality deps
  pytest.ini            # Pytest configuration
  .flake8               # Flake8 configuration
  .pylintrc             # Pylint configuration
```

Files that do **not** exist: `gunicorn_config.py`, `supervisord.conf`, `.pre-commit-config.yaml`, `mypy.ini`, `.env.example`, `docker-compose.dev.yml`, `requirements-dev.txt`, a `docker/` directory, `encrypted_assets/`, and a root `CONTRIBUTING.md` (an archived copy is under `docs/archive/`).

## Running Locally

```bash
# Web UI only (Flask's built-in server, port 5001)
python wsgi.py

# Discord bot only
python bot.py

# Both together, as in production (port from DDC_WEB_PORT, default 9374)
python run.py
```

`run.py` serves the web UI with **waitress** (plain HTTP, or behind a TLS proxy with `DDC_TLS_MODE=proxy`). With `DDC_TLS_MODE=self-signed` it serves HTTPS with werkzeug's threaded TLS server instead, because waitress cannot terminate TLS. `gunicorn` is listed only in `requirements.txt`, not in the image.

In the container, `scripts/entrypoint.sh` also starts the Docker allowlist proxy as the user `ddcproxy`. Locally, without it, DDC uses whatever `DOCKER_HOST` points to.

## Branch Strategy and Commit Style

Branches: `main` (stable releases only; a push there builds and publishes the image) and `develop` (the working branch since 2026-09-28). CI runs the tests on every push to `main` and `develop` (and to `v2.0` and `roadmap-v3-*`, both from earlier work).

Commits use **emoji prefixes**, not Conventional Commits. Common ones in the history:

| Emoji | Meaning |
|-------|---------|
| `🔖` | Release |
| `✨` | Feature |
| `🐛` | Bug fix |
| `🔒` | Security |
| `📝` | Docs |
| `🧪` | Tests |
| `🔇` | Log volume (lines moved to DEBUG) |
| `💄` | UI/style |
| `🔥` | Removal |
| `🌐` | Translations |
| `⚡` | Performance |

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

**Mypy** runs in CI (`code-quality.yml`), but there is no mypy config file in the repo.

## Testing

### Framework

**pytest** with these plugins (from `requirements-test.txt`):
- `pytest-asyncio`: async test support (`asyncio_mode = auto`)
- `pytest-cov`: coverage of `services/`, `app/`, `utils/` (from `pytest.ini`; there is **no** fail-under gate there)
- `pytest-flask`, `flask-testing`: Flask test client helpers
- `pytest-mock`, `responses`, `factory-boy`, `faker`
- `pytest-xdist`: parallel execution
- `pytest-benchmark`: performance benchmarks
- `pytest-html` / `pytest-json-report`: report generation

### Test Directory Structure

```
tests/
  GROUPS.txt                      # THE list of test groups (one pytest run each)
  conftest.py                     # Shared fixtures
  spec/                           # Specification tests (the bulk of the suite)
  js/                             # Panel JavaScript tests (node), run via tests/spec wrappers
  unit/
    services/                     # automation, configuration, discord_admin, docker_service,
                                  # donation, infrastructure, mech, scheduler, translation, web
    cogs/ blueprints/ utils/ security/ storage/ i18n/ infrastructure/
    performance/ app_modules/ extended/ audit_2026_09/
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

There is no `tests/fixtures/` and no `tests/e2e/` directory.

### Running Tests

The suite has about 8,400 tests in 43 groups (measured on `develop`, 2026-10-05).

**Run one group per pytest call.** `tests/unit/services`, `tests/unit/cogs` and `tests/unit/utils` have no `__init__.py` but are named like the real packages. In one shared run they shadow those, and collection aborts (`pytest tests/` gives 18 collection errors and `pytest tests/unit/` gives 79, measured 2026-09-17). The groups are listed in `tests/GROUPS.txt`; a spec test makes sure every test file is in exactly one group.

```bash
# One group
python -m pytest tests/unit/services/mech

# Every group, like CI does
grep -v '^#' tests/GROUPS.txt | while read -r group; do
  [ -n "$group" ] && python -m pytest "$group" -q
done
```

**In the real runtime** (the production image, on a Docker host reached over ssh):

```bash
DDC_TEST_HOST=<ssh host> scripts/ddc_test.sh tests/unit/cogs     # one group
DDC_TEST_HOST=<ssh host> scripts/ddc_test.sh --all               # every group of GROUPS.txt
DDC_TEST_HOST=<ssh host> scripts/ddc_test.sh --each tests        # every file on its own
```

`ddc_test.sh` needs `DDC_TEST_HOST` (there is no default) and a pytest bundle on the host (`DDC_TEST_PYTESTLIB`, default `/tmp/pytestlib`). Each run is a throwaway container with memory, PID, CPU and time limits, and with empty `config/` and `logs/`. A lock on the host allows only one run at a time. Other settings: `DDC_TEST_REPO`, `DDC_TEST_IMAGE`, `DDC_TEST_MEMORY`, `DDC_TEST_CPUS`, `DDC_TEST_PIDS`, `DDC_TEST_TIMEOUT`, `DDC_TEST_PER_FILE_TIMEOUT`, `DDC_TEST_LOCK_WAIT`, `DDC_TEST_ADDOPTS`, `DDC_TEST_SSH_OPTS`.

The JavaScript tests in `tests/js/` need `node`; without it their wrappers skip.

The older `scripts/run_tests.sh` (and `run_tests_docker.sh`, `run_tests_simple.sh`, `run_tests_unraid.sh`) still exist. Its default builds a single `pytest tests/unit/` call, which runs into the collection problem above.

## CI/CD (GitHub Actions)

Six workflows in `.github/workflows/`, all on Python 3.14:

| Workflow | Trigger | What it does |
|----------|---------|--------------|
| `tests.yml` | Push to main/v2.0/develop/`roadmap-v3-*`, PRs to main/v2.0 (py, tests, locales, panel static/templates) | Every group of `GROUPS.txt` one by one with coverage (Node 20 set up for the JS tests), then the integration tests |
| `code-quality.yml` | Push/PR on .py and lint config changes | radon complexity and maintainability, xenon, pylint, flake8, mypy, SonarCloud |
| `performance-tests.yml` | Push/PR on .py and perf changes | Performance benchmarks, comparison, memory profiling |
| `dependency-checks.yml` | Push/PR on .py/tools changes | Circular import detection, dependency graphs |
| `docker-publish.yml` | Push to main, `v*` tags, PRs to main, manual | Test gate (all groups), then multi-arch (amd64, arm64) Docker Hub build via Buildx, pushed under `dockerdiscordcontrol/dockerdiscordcontrol` and the three legacy names `-linux`, `-mac`, `-windows` |
| `dockerhub-readme-sync.yml` | Push to main touching README.md | Syncs README to Docker Hub |

## Building the Docker Image

```bash
# Via docker-compose
docker-compose build

# Via the rebuild script (stops and removes the old container, builds with --no-cache,
# starts the new one). Intended for Unraid.
scripts/rebuild.sh
```

There is only one `docker-compose.yml` (production). No separate dev compose file exists.

## Contributing

There is no root-level `CONTRIBUTING.md` (an archived version exists at `docs/archive/CONTRIBUTING.md`). In practice:

1. Create a feature branch
2. Follow the emoji commit conventions (see above)
3. Make sure every test group passes (see Running Tests)
4. Open a PR against `main`
