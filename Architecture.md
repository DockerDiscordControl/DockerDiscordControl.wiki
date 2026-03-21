# System Architecture

DockerDiscordControl follows a clean, service-oriented architecture designed for reliability, performance, and ease of maintenance. The architecture adheres to **Service-First** principles, ensuring that all business logic resides in reusable service layers.

## High-Level Overview

DDC runs as a **single process** using **Waitress** (production WSGI server) for the web UI and the Discord bot in the same process via **gevent** for async lifecycle management.

The application consists of two main frontends sharing a common backend service layer:

1.  **Discord Bot**: Built with `py-cord` 2.6.1, providing the chat interface and interaction handling
2.  **Web UI**: Built with `Flask` 3.1.3 + `Waitress` 3.0.2, providing the dashboard and configuration interface

Both frontends communicate with the underlying system through a set of specialized **Services**, ensuring consistent behavior and preventing code duplication.

```mermaid
graph TD
    User[User] -->|Interacts| Discord[Discord Bot]
    User -->|Browses| WebUI[Web Dashboard]
    
    Discord --> Services
    WebUI --> Services
    
    subgraph Services [Shared Service Layer]
        Config[Config Service]
        Docker[Docker Service]
        Mech[Mech Service]
        Spam[Spam Protection Service]
    end
    
    Services -->|Reads/Writes| ConfigFiles[(JSON Configs)]
    Services -->|Controls| DockerEngine[Docker Engine]
    Services -->|Caches| RAM[In-Memory Cache]
```

## Core Design Principles

### 1. Service-First Architecture
The **Service-First** pattern is the foundation of DDC. All business logic resides in the `services/` directory, organized by domain:

*   **No logic duplication**: Bot and Web UI call the same service methods
*   **Consistent behavior**: Same operations produce identical results regardless of entry point
*   **Testable**: Services are independently testable with comprehensive unit tests
*   **Reusable**: Services can be used by any frontend (Discord, Web, CLI, API)

**Example**: Container start operation
```python
# Both frontends use the same service
from services.docker_service import get_docker_service

# In Discord bot (cogs/docker_control.py)
result = await docker_service.start_container(container_name)

# In Web UI (app/blueprints/main_routes.py)
result = docker_service.start_container(container_name)
```

### 2. Event-Driven Communication
Services communicate through the `EventManager` to maintain decoupling:

*   **No direct service-to-service calls**: Services emit events instead
*   **Loose coupling**: Services don't need to know about each other
*   **Extensible**: New services can listen to existing events without code changes

**Example**: Donation event flow
```python
# MechService emits donation event
event_manager.emit_event('mech.donation_received', 'MechService', {
    'amount': 10.0,
    'total_donated': 125.0
})

# Multiple services can react
# - AnimationService invalidates cache
# - NotificationService sends Discord message
# - LogService records the event
```

### 3. Single Source of Truth

*   **Configuration**: `ConfigService` (services/config/) is the sole authority for all settings
*   **Docker Status**: `DockerStatusService` (services/docker_status/) manages container state
*   **Mech State**: `MechService` (services/mech/) handles evolution and power levels
*   **Task Scheduling**: `SchedulerService` (services/scheduling/) manages all automated tasks

### 4. Multi-Layer Caching Strategy
DDC employs intelligent caching at multiple levels:

*   **L1 - Configuration Cache**: Permanent cache invalidated only on config changes (99% hit rate)
*   **L2 - Docker Status Cache**: Time-based cache with adaptive timeouts (95% hit rate)
    *   Default: 30 seconds for status queries
    *   Adaptive timeouts based on container performance profiles (5s-45s range)
*   **L3 - Performance Profiles**: Container-specific performance tracking
    *   Learns response times per container
    *   Adjusts timeouts dynamically (5s-45s range)
*   **L4 - Mech Animation Cache**:
    *   Static displays pre-rendered to disk (cached_displays/)
    *   Dynamic animations cached in RAM with LRU eviction using `cachetools`

## Directory Structure

The codebase follows a clean separation of concerns:

```
dockerdiscordcontrol/
├── app/                           # Flask web application
│   ├── blueprints/               # Web route blueprints
│   │   ├── main_routes.py       # Main configuration routes
│   │   ├── log_routes.py        # Log viewing routes
│   │   ├── tasks_bp.py          # Task management routes
│   │   ├── action_log_routes.py # Action logging routes
│   │   └── security_routes.py   # Authentication routes
│   ├── bootstrap/                # Application initialization
│   ├── bot/                      # Bot-specific application layer
│   │   ├── factory.py           # Bot factory and initialization
│   │   ├── commands.py          # Command registration
│   │   ├── events.py            # Event handlers
│   │   └── startup_steps/       # Modular startup sequence
│   └── web/                      # Web-specific utilities
│       ├── app_factory.py       # Flask app factory
│       ├── blueprints.py        # Blueprint registration
│       └── extensions.py        # Flask extensions
├── cogs/                          # Discord bot command modules
│   ├── docker_control.py        # Main container control commands
│   ├── control_ui.py            # Discord UI components
│   ├── status_handlers.py       # Status display handlers
│   ├── scheduler_commands.py    # Task scheduling commands
│   └── translation_manager.py   # Multi-language support
├── services/                      # Core business logic (Service-First)
│   ├── config/                  # Configuration management
│   │   ├── config_service.py   # Unified configuration service
│   │   ├── config_cache_service.py # Configuration caching
│   │   └── config_validation_service.py # Config validation
│   ├── docker_service/          # Docker operations
│   │   └── status_cache_runtime.py # Docker status caching
│   ├── docker_status/           # Docker status management
│   │   ├── fetch_service.py    # Status fetching
│   │   ├── performance_service.py # Performance profiling
│   │   └── models.py           # Status data models
│   ├── donation/                # Donation system
│   │   └── unified/            # Unified donation service
│   ├── mech/                    # Mech evolution system
│   │   ├── mech_service.py     # Mech state management
│   │   └── progress/           # Progress tracking
│   ├── infrastructure/          # Infrastructure services
│   │   ├── event_manager.py    # Event-driven communication
│   │   ├── spam_protection_service.py # Spam protection
│   │   ├── container_info_service.py # Container information
│   │   └── action_log_service.py # Action logging
│   ├── scheduling/              # Task scheduling
│   │   └── runtime.py          # Scheduler runtime
│   └── admin/                   # Admin utilities
├── utils/                         # Shared utilities
├── config/                        # JSON configuration files (persistent)
├── cached_animations/             # Generated WebP animations (v2.0: cached only)
├── cached_displays/               # Pre-rendered mech displays
└── tests/                         # Comprehensive test suite
    ├── unit/                    # Unit tests
    └── integration/             # Integration tests
```

## Technical Implementation Details

### Service Layer Patterns

**Singleton Pattern**: All services use the singleton pattern for resource efficiency
```python
# Example from services/config/config_service.py
_config_service_instance = None

def get_config_service() -> ConfigService:
    global _config_service_instance
    if _config_service_instance is None:
        _config_service_instance = ConfigService()
    return _config_service_instance
```

**Immutable Data Models**: Services use dataclasses for type safety
```python
from dataclasses import dataclass
from typing import Optional

@dataclass(frozen=True)
class ContainerStatus:
    name: str
    status: str
    state: str
    created: datetime
    image: str
```

**ServiceResult Pattern**: Consistent error handling across services
```python
@dataclass
class ServiceResult:
    success: bool
    data: Optional[Any]
    error: Optional[str]
    error_code: Optional[str]
```

### Docker Integration

DDC uses the **Docker Python SDK** (docker-py 7.1.0) for direct socket communication:

*   **No CLI overhead**: Direct API calls via `/var/run/docker.sock`
*   **Connection pooling**: Efficient resource management
*   **Async support**: Non-blocking operations for better performance
*   **Security**: Read-only socket mount in production

**Example from services/docker_status/fetch_service.py:**
```python
import docker

client = docker.from_env(timeout=45)  # Configurable timeout
container = client.containers.get(container_name)
status = container.status  # Direct API access
```

### Multi-Language Support

The translation system (cogs/translation_manager.py) provides comprehensive i18n:

*   **Supported languages**: German (de), French (fr), English (en)
*   **Dynamic switching**: Language changes apply immediately
*   **100% coverage**: All user-facing strings are translatable
*   **Fallback mechanism**: Falls back to English if translation missing

**Usage:**
```python
from cogs.translation_manager import _

# In Discord commands
await ctx.respond(_("Container '{name}' started successfully").format(name=container_name))

# In web templates (Jinja2)
{{ _("Save Configuration") }}
```

### Performance Monitoring

The **PerformanceProfileService** tracks container performance:

*   Measures response times per container
*   Calculates adaptive timeouts (5s-45s range)
*   Classifies containers as fast/slow
*   Provides performance statistics

**Benefits:**
*   Faster operations for responsive containers
*   Prevents timeouts on slow containers
*   Optimizes batch processing order
*   Enables performance-based scheduling

## Data Flow Examples

### Example 1: Container Start Operation

1.  **User Action**: User clicks "Start" button in Discord or Web UI
2.  **Frontend Layer**: Bot/Web UI calls `docker_service.start_container(name)`
3.  **Service Layer**: DockerService executes Docker API call
4.  **Cache Invalidation**: Docker status cache is invalidated
5.  **Event Emission**: `container.started` event emitted via EventManager
6.  **Listeners React**:
    *   ActionLogService records the action
    *   NotificationService sends Discord message (if configured)
    *   StatusService updates UI
7.  **Response**: Result returned to user with success/failure message

### Example 2: Mech Donation Flow

1.  **Event Trigger**: Donation event occurs (Ko-fi webhook or manual)
2.  **State Update**: `UnifiedDonationService` validates and processes donation
3.  **Calculation**: `MechService` recalculates Power level with decay
4.  **Evolution Check**: Checks if evolution threshold reached
5.  **Event Emission**: `mech.donation_received` event via EventManager
6.  **Reactions**:
    *   Animation cache invalidated for new level
    *   Discord notification sent to configured channel
    *   Web UI updates in real-time
    *   Action logged for audit trail
7.  **Persistence**: State saved to `config/mech_state.json`

### Example 3: Scheduled Task Execution

1.  **Trigger**: APScheduler triggers task at scheduled time
2.  **Task Lookup**: SchedulerService loads task configuration
3.  **Validation**: Checks if task is still valid and enabled
4.  **Execution**: Calls appropriate service method (e.g., container start)
5.  **Logging**: Task execution logged with result
6.  **Notification**: Discord notification sent if configured
7.  **Cleanup**: Failed tasks retried or marked as failed
