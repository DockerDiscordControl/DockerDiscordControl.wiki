# Development Guide

This guide covers contributing to DockerDiscordControl v2.0, development setup, and coding standards.

## Getting Started

### Prerequisites

**Required Software:**
- **Python 3.12**: Core runtime environment (3.9+ supported)
- **Docker 20.10+**: For containerization and testing
- **Git 2.30+**: Version control
- **Code Editor**: VS Code (recommended), PyCharm, or similar

**Recommended Tools:**
- **pytest 8.3.4**: For running tests
- **flake8**: For code linting
- **pylint**: For code quality checks
- **Docker Compose**: For integrated testing

**Development Environment:**
- **Linux/macOS**: Recommended for development (native Docker support)
- **Windows**: WSL2 + Docker Desktop required for best compatibility
- **Unraid**: Can be used for testing but not recommended for development

### Repository Setup

**1. Fork and Clone**
```bash
# Fork the repository on GitHub first
git clone https://github.com/your-username/DockerDiscordControl.git
cd DockerDiscordControl

# Add upstream remote
git remote add upstream https://github.com/DockerDiscordControl/DockerDiscordControl.git
```

**2. Development Environment**
```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # Linux/macOS
# or
venv\Scripts\activate     # Windows

# Install dependencies
pip install -r requirements.txt

# Install development dependencies
pip install -r requirements-dev.txt  # if exists
```

**3. Environment Configuration**
```bash
# Create development .env file
cp .env.example .env

# Edit .env with your settings
FLASK_SECRET_KEY=$(openssl rand -hex 32)
DDC_ADMIN_PASSWORD=dev_password
```

## Project Structure (v2.0)

```
DockerDiscordControl/
├── app/                          # Application layer
│   ├── blueprints/              # Flask web blueprints
│   │   ├── main_routes.py       # Main configuration routes
│   │   ├── log_routes.py        # Log viewing routes
│   │   ├── tasks_bp.py          # Task management routes
│   │   ├── action_log_routes.py # Action logging routes
│   │   └── security_routes.py   # Authentication routes
│   ├── bootstrap/                # Application initialization
│   │   ├── performance.py       # Performance bootstrap
│   │   └── runtime.py           # Runtime initialization
│   ├── bot/                      # Bot application layer
│   │   ├── factory.py           # Bot factory pattern
│   │   ├── commands.py          # Command registration
│   │   ├── events.py            # Event handler registration
│   │   ├── runtime.py           # Bot runtime management
│   │   └── startup_steps/       # Modular startup system
│   │       ├── sequence.py      # Startup sequence coordinator
│   │       ├── commands.py      # Command registration step
│   │       ├── cooldowns.py     # Cooldown system initialization
│   │       ├── diagnostics.py   # Health check step
│   │       ├── member_count.py  # Member count initialization
│   │       ├── notifications.py # Notification setup
│   │       ├── power.py         # Power system initialization
│   │       └── scheduler.py     # Scheduler startup
│   └── web/                      # Web application layer
│       ├── app_factory.py       # Flask factory pattern
│       ├── blueprints.py        # Blueprint registration
│       ├── config.py            # Web configuration
│       ├── extensions.py        # Flask extension setup
│       ├── logging.py           # Web logging setup
│       └── security.py          # Security middleware
├── cogs/                         # Discord bot command modules
│   ├── docker_control.py        # Main container control (240KB)
│   ├── control_ui.py            # Discord UI components (157KB)
│   ├── status_handlers.py       # Status display logic
│   ├── status_info_integration.py # Status + info integration
│   ├── scheduler_commands.py    # Task scheduling commands
│   ├── translation_manager.py   # i18n system (219KB)
│   ├── autocomplete_handlers.py # Command autocomplete
│   ├── enhanced_info_modal_simple.py # Info modals
│   ├── control_helpers.py       # Helper functions
│   └── admin_overview.py        # Admin commands
├── services/                     # SERVICE-FIRST business logic
│   ├── config/                  # Configuration management
│   │   ├── config_service.py   # Unified configuration service
│   │   ├── config_cache_service.py # Config caching
│   │   ├── config_validation_service.py # Validation
│   │   └── config_migration_service.py # Config migration
│   ├── docker_service/          # Docker operations
│   │   └── status_cache_runtime.py # Status caching
│   ├── docker_status/           # Docker status management
│   │   ├── fetch_service.py    # Status fetching
│   │   ├── performance_service.py # Performance profiling
│   │   └── models.py           # Status data models
│   ├── donation/                # Donation system
│   │   ├── unified_donation_service.py # Main donation service
│   │   └── unified/            # Unified donation components
│   │       ├── service.py      # Core donation logic
│   │       ├── events.py       # Event handling
│   │       ├── member_count.py # Member-based donations
│   │       ├── models.py       # Data models
│   │       ├── processors.py   # Donation processing
│   │       ├── reset.py        # Reset functionality
│   │       └── validation.py   # Donation validation
│   ├── mech/                    # Mech evolution system
│   │   ├── mech_service.py     # Main mech service
│   │   ├── mech_service_adapter.py # Backward compatibility
│   │   ├── mech_levels.py      # Evolution levels
│   │   ├── progress_paths.py   # Display paths
│   │   └── progress/           # Progress tracking
│   │       └── runtime.py      # Progress runtime
│   ├── infrastructure/          # Infrastructure services
│   │   ├── event_manager.py    # Event-driven communication
│   │   ├── spam_protection_service.py # Spam protection
│   │   ├── container_info_service.py # Container info
│   │   ├── container_status_service.py # Status tracking
│   │   ├── action_log_service.py # Action logging
│   │   ├── action_logger.py    # Action logger
│   │   ├── docker_connectivity_service.py # Docker health
│   │   ├── dynamic_cooldown_manager.py # Cooldowns
│   │   └── update_notifier.py  # Update notifications
│   ├── discord/                 # Discord-specific services
│   │   ├── conditional_update_cache_service.py # UI caching
│   │   └── embed_helper_service.py # Embed generation
│   ├── scheduling/              # Task scheduling
│   │   └── runtime.py          # Scheduler runtime
│   ├── admin/                   # Admin utilities
│   ├── status/                  # Status services
│   └── exceptions.py           # Service exceptions
├── utils/                        # Shared utilities
│   ├── observability.py        # Logging and monitoring
│   └── (legacy utilities)      # Being migrated to services/
├── config/                       # Configuration files (JSON)
│   ├── config.json             # Main configuration (consolidated v2.0)
│   ├── admins.json             # Admin user management
│   ├── mech_state.json         # Mech evolution state
│   ├── server_order.json       # Container display order
│   ├── tasks.json              # Scheduled tasks
│   ├── update_status.json      # Update notification status
│   ├── containers/             # Container-specific configurations
│   │   └── {container_name}.json
│   ├── channels/               # Channel-specific permissions
│   ├── info/                   # Container info cache
│   ├── progress/               # Mech evolution progress data
│   └── tasks/                  # Scheduled task definitions
├── tests/                        # Comprehensive test suite
│   ├── unit/                   # Unit tests
│   │   ├── cogs/               # Cog tests
│   │   └── services/           # Service tests
│   │       ├── config/
│   │       ├── docker/
│   │       ├── donation/
│   │       ├── mech/
│   │       └── scheduler/
│   ├── integration/            # Integration tests
│   ├── test_*.py               # Various test modules
│   └── pytest.ini              # Test configuration
├── scripts/                      # Utility scripts
│   ├── entrypoint.sh           # Docker entrypoint
│   ├── fix_permissions.sh      # Permission fixer
│   ├── migrate_from_v1.sh      # V1 migration
│   ├── reset_mech.sh           # Mech reset
│   └── run_tests*.sh           # Test runners
├── cached_animations/            # WebP animations (v2.0: cached only)
├── cached_displays/              # Pre-rendered mech displays
├── templates/                    # Jinja2 templates (shared)
├── logs/                         # Application logs
├── bot.py                        # Discord bot entry point
├── wsgi.py                       # Web UI entry point
├── gunicorn_config.py           # Gunicorn configuration
├── supervisord.conf             # Process manager config
├── Dockerfile                    # Alpine-based container
├── docker-compose.yml           # Compose configuration
├── requirements.txt             # Python dependencies
├── requirements.prod.txt        # Production dependencies
├── requirements-test.txt        # Test dependencies
├── pytest.ini                    # Pytest configuration
├── .flake8                       # Flake8 configuration
├── .pylintrc                     # Pylint configuration
└── README.md                     # Project documentation
```

## Development Workflow

### Branch Strategy

**Main Branches:**
- `main`: Stable release code
- `develop`: Development integration branch (if used)

**Feature Branches:**
```bash
# Create feature branch
git checkout -b feature/your-feature-name

# Work on your feature
git add .
git commit -m "feat: add new feature"

# Push to your fork
git push origin feature/your-feature-name

# Create pull request on GitHub
```

### Commit Standards

**Use Conventional Commits:**
```bash
# Format: type(scope): description
feat(bot): add new Discord command
fix(web): resolve configuration saving issue
docs(wiki): update installation guide
style(app): format code according to standards
refactor(utils): improve logging utilities
test(scheduler): add task validation tests
```

**Commit Types:**
- `feat`: New features
- `fix`: Bug fixes
- `docs`: Documentation changes
- `style`: Code formatting (no logic changes)
- `refactor`: Code restructuring
- `test`: Adding or modifying tests
- `chore`: Maintenance tasks

### Pull Request Process

**Before Submitting:**
1. Ensure code follows style guidelines
2. Add/update tests if applicable
3. Update documentation
4. Test your changes thoroughly
5. Rebase on latest main branch

**Pull Request Template:**
```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature  
- [ ] Documentation update
- [ ] Code refactoring

## Testing
- [ ] Tested locally
- [ ] Added/updated tests
- [ ] Tested in Docker environment

## Checklist
- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Documentation updated
- [ ] No breaking changes (or documented)
```

## Coding Standards

### Python Style Guide

**Follow PEP 8 with modifications:**

**Imports:**
```python
# Standard library imports
import os
import logging
from typing import Dict, List, Optional

# Third-party imports
import discord
from flask import Flask, request

# Local imports
from utils.logging_utils import setup_logger
from cogs.translation_manager import _
```

**Function Documentation:**
```python
def process_container_action(container_name: str, action: str) -> bool:
    """
    Process a container action with proper error handling.
    
    Args:
        container_name: Name of the Docker container
        action: Action to perform (start, stop, restart)
        
    Returns:
        bool: True if action succeeded, False otherwise
        
    Raises:
        ValueError: If action is invalid
        DockerException: If Docker operation fails
    """
    pass
```

**Error Handling:**
```python
# Use specific exception types
try:
    result = docker_operation()
except DockerException as e:
    logger.error(f"Docker operation failed: {e}")
    return False
except Exception as e:
    logger.exception(f"Unexpected error: {e}")
    raise
```

### Code Organization

**Logging Standards:**
```python
# Use centralized logging
from utils.logging_utils import setup_logger

logger = setup_logger('ddc.module_name', level=logging.DEBUG)

# Consistent log levels
logger.debug("Detailed debugging information")
logger.info("General information")
logger.warning("Warning conditions")
logger.error("Error conditions")
logger.critical("Critical errors")
```

**Configuration Handling:**
```python
# Use config cache for performance
from utils.config_cache import get_cached_config

def my_function():
    config = get_cached_config()  # Don't call load_config() repeatedly
    return config.get('setting', default_value)
```

**Translation Support:**
```python
# Use translation system for user-facing messages
from cogs.translation_manager import _

# In Discord commands
await ctx.respond(_("Container '{name}' started successfully").format(name=container_name))

# In web UI (templates)
{{ _("Save Configuration") }}
```

## Testing

### Test Structure

```
tests/
├── unit/                    # Unit tests
│   ├── test_config_loader.py
│   ├── test_docker_utils.py
│   └── test_scheduler.py
├── integration/             # Integration tests  
│   ├── test_discord_bot.py
│   └── test_web_ui.py
└── fixtures/               # Test data
    ├── config_samples.json
    └── docker_responses.json
```

### Writing Tests

**Unit Test Example:**
```python
import unittest
from unittest.mock import patch, MagicMock
from services.docker_service.docker_utils import docker_action

class TestDockerUtils(unittest.TestCase):

    @patch('services.docker_service.docker_utils.docker.from_env')
    def test_docker_action(self, mock_docker):
        # Setup mock
        mock_client = MagicMock()
        mock_docker.return_value = mock_client
        mock_container = MagicMock()
        mock_container.status = 'running'
        mock_client.containers.get.return_value = mock_container

        # Test
        result = docker_action('test_container', 'start')

        # Assert
        self.assertTrue(result)
        mock_container.start.assert_called_once()
```

**Running Tests:**
```bash
# Run all tests
python -m pytest

# Run specific test file
python -m pytest tests/unit/test_config_loader.py

# Run with coverage
python -m pytest --cov=utils --cov-report=html
```

## Debugging

### Local Development

**Run Components Separately:**
```bash
# Run web UI only
python wsgi.py

# Run Discord bot only
python bot.py

# Run with debug mode
FLASK_DEBUG=1 python wsgi.py
```

**Debug Configuration:**
```python
# In development settings
DEBUG = True
SCHEDULER_DEBUG_MODE = True
LOGGING_LEVEL = 'DEBUG'
```

### Docker Development

**Development Docker Setup:**
```yaml
# docker-compose.dev.yml
services:
  ddc-dev:
    build: .
    volumes:
      - .:/app  # Mount source code for live editing
      - /var/run/docker.sock:/var/run/docker.sock
    environment:
      - FLASK_DEBUG=1
      - FLASK_ENV=development
    ports:
      - "9374:9374"
```

**Debug Commands:**
```bash
# Build development image
docker-compose -f docker-compose.dev.yml build

# Run with live code mounting
docker-compose -f docker-compose.dev.yml up

# Execute commands in development container
docker-compose -f docker-compose.dev.yml exec ddc-dev bash
```

## Performance Guidelines

### Optimization Principles

**Cache Efficiently:**
```python
# Good: Use cached configuration
from utils.config_cache import get_cached_config

def frequent_operation():
    config = get_cached_config()  # Fast cached access
    return config.get('setting')

# Bad: Repeated file I/O
def frequent_operation():
    config = load_config()  # Slow file system access
    return config.get('setting')
```

**Batch Operations:**
```python
# Good: Batch Docker operations
containers_to_process = ['container1', 'container2', 'container3']
for batch in chunked(containers_to_process, batch_size=3):
    process_container_batch(batch)
    await asyncio.sleep(0.1)  # Rate limiting

# Bad: Individual operations without batching
for container in containers:
    process_container(container)  # No rate limiting
```

**Async Best Practices:**
```python
# Use async for I/O-bound operations
async def update_discord_messages(messages: List[discord.Message]):
    tasks = []
    for message in messages:
        tasks.append(update_message(message))
    
    # Process in batches to avoid rate limits
    for batch in chunked(tasks, 5):
        await asyncio.gather(*batch)
        await asyncio.sleep(1)  # Discord rate limiting
```

## Contributing Guidelines

### Issue Types

**Bug Reports:**
- Use bug report template
- Include reproduction steps
- Provide system information
- Include relevant logs

**Feature Requests:**
- Describe the problem/need
- Propose solution approach
- Consider backward compatibility
- Discuss implementation complexity

**Documentation:**
- Identify gaps or inaccuracies
- Propose improvements
- Consider user experience
- Update related sections

### Code Review Process

**As a Contributor:**
- Request review from maintainers
- Respond to feedback promptly
- Make requested changes
- Keep discussions constructive

**Review Checklist:**
- [ ] Code follows style guidelines
- [ ] Functionality works as intended
- [ ] Edge cases are handled
- [ ] Performance impact considered
- [ ] Security implications reviewed
- [ ] Documentation updated
- [ ] Tests included/updated

### Release Process

**Version Management:**
- Use semantic versioning (MAJOR.MINOR.PATCH)
- Document breaking changes
- Update changelog
- Tag releases properly

**Pre-release Testing:**
- Test all major workflows
- Verify Docker builds
- Check documentation accuracy
- Validate upgrade path

## Development Tools

### Recommended VS Code Extensions

```json
{
  "recommendations": [
    "ms-python.python",
    "ms-python.flake8",
    "ms-python.black-formatter",
    "ms-vscode.vscode-json",
    "redhat.vscode-yaml",
    "ms-azuretools.vscode-docker"
  ]
}
```

### Pre-commit Hooks

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/psf/black
    rev: 23.1.0
    hooks:
      - id: black
        language_version: python3.9
  
  - repo: https://github.com/pycqa/flake8
    rev: 6.0.0
    hooks:
      - id: flake8
        args: [--max-line-length=88]
```

### Development Scripts

```bash
# scripts/dev-setup.sh
#!/bin/bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
echo "Development environment ready!"
```

## Architecture Overview (v2.0)

### Service-First Architecture

DDC v2.0 follows strict **Service-First** principles:

1. **All business logic lives in services/** directory
2. **No logic duplication** between Bot and Web UI
3. **Event-driven communication** via EventManager
4. **Singleton pattern** for resource efficiency
5. **Immutable dataclasses** for type safety
6. **ServiceResult pattern** for consistent error handling

**Key Architectural Decisions:**

**Services Layer Organization:**
```
services/
├── config/         # Configuration management (single source of truth)
├── docker_status/  # Docker operations and caching
├── mech/           # Mech evolution system
├── donation/       # Donation processing
├── infrastructure/ # Cross-cutting concerns (events, logging, spam)
├── scheduling/     # Task scheduling
└── discord/        # Discord-specific helpers
```

**Frontend Layer Organization:**
```
app/
├── bot/           # Discord bot layer (presentation only)
│   ├── commands.py    # Command registration
│   ├── events.py      # Event handling
│   └── startup_steps/ # Modular initialization
└── web/           # Flask web layer (presentation only)
    ├── app_factory.py # Flask factory
    └── blueprints.py  # Route registration

cogs/              # Discord command implementations
├── docker_control.py  # Calls services.docker_status
├── control_ui.py      # UI generation (uses services.discord)
└── status_handlers.py # Status display (uses services.docker_status)
```

### Component Interaction (Service-First)

```
┌─────────────────────────────────────────────────────────┐
│                     Presentation Layer                   │
│  ┌────────────────┐          ┌────────────────┐        │
│  │  Discord Bot   │          │   Web UI       │        │
│  │  (bot.py)      │          │   (wsgi.py)    │        │
│  └────────┬───────┘          └────────┬───────┘        │
└───────────┼──────────────────────────┼─────────────────┘
            │                          │
            │    ┌─────────────────┐   │
            └────►  EventManager   ◄───┘
                 │  (decoupling)   │
                 └────────┬────────┘
                          │
┌─────────────────────────┼─────────────────────────────┐
│                    Service Layer                       │
│  ┌──────────────┐  ┌──────────────┐  ┌─────────────┐ │
│  │ ConfigService│  │DockerService │  │ MechService │ │
│  └──────┬───────┘  └──────┬───────┘  └──────┬──────┘ │
│  ┌──────────────┐  ┌──────────────┐  ┌─────────────┐ │
│  │Infrastructure│  │ Scheduling   │  │  Discord    │ │
│  │   Services   │  │   Service    │  │  Services   │ │
│  └──────┬───────┘  └──────┬───────┘  └──────┬──────┘ │
└─────────┼──────────────────┼─────────────────┼────────┘
          │                  │                 │
┌─────────┼──────────────────┼─────────────────┼────────┐
│         ▼                  ▼                 ▼        │
│  ┌──────────────┐  ┌──────────────┐  ┌─────────────┐ │
│  │Docker Engine │  │ File System  │  │Discord API  │ │
│  │  (Socket)    │  │ (JSON Files) │  │ (REST/WS)   │ │
│  └──────────────┘  └──────────────┘  └─────────────┘ │
└──────────────────────────────────────────────────────┘
```

### Data Flow Examples

**Container Start Command:**
1. User clicks "Start" in Discord → `cogs/control_ui.py`
2. Cog calls → `services/docker_status/fetch_service.py`
3. Service executes Docker API call
4. Service emits event → `event_manager.emit('container.started')`
5. Listeners react:
   - `action_log_service` logs the action
   - `status_cache` invalidates cache
   - Discord UI updates via callback
6. Result returned to user

**Configuration Update (Web UI):**
1. User saves config → `app/blueprints/main_routes.py`
2. Blueprint calls → `services/config/config_service.py`
3. Service validates and saves config
4. Cache invalidated → `config_cache_service.invalidate_cache()`
5. Event emitted → `event_manager.emit('config.updated')`
6. Bot receives event and reloads config
7. Web UI confirms success

## Troubleshooting Development Issues

### Common Problems

**Import Errors:**
```bash
# Fix Python path issues
export PYTHONPATH="${PYTHONPATH}:$(pwd)"
```

**Permission Issues:**
```bash
# Fix config file permissions
chmod 644 config/*.json
```

**Docker Connection:**
```bash
# Test Docker access
docker ps
# Ensure socket is accessible
ls -la /var/run/docker.sock
```

### Getting Help

**Development Support:**
- GitHub Discussions for questions
- Code review feedback
- Architecture discussions
- Performance optimization help

**Documentation:**
- API documentation (if available)
- Architecture decision records
- Development blog posts
- Community knowledge base

## Future Development

### Roadmap Considerations

**Potential Features:**
- Plugin system for extensibility
- REST API for external integrations
- Advanced container orchestration
- Multi-server support
- Enhanced security features

**Architecture Evolution:**
- Microservices architecture
- Event-driven design
- Enhanced caching layers
- Improved testing coverage
- Documentation automation

Contributing to DDC is a great way to learn about Discord bots, Docker, and Python web development. We welcome contributions of all sizes and experience levels! 