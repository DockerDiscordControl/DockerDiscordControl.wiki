# System Architecture

DockerDiscordControl follows a clean, service-oriented architecture designed for reliability, performance, and ease of maintenance. The architecture adheres to **Service-First** principles, ensuring that all business logic resides in reusable service layers.

## High-Level Overview

DDC runs as a **single process** started by `run.py`. The **Waitress** WSGI server serves the Flask web UI in a daemon thread (4 threads), while the **py-cord** Discord bot runs on the main thread. **gevent** monkey-patching is applied at Flask app factory time (`app/web/compat.py`) to provide cooperative concurrency for background web tasks.

The application consists of two main frontends sharing a common backend service layer:

1.  **Discord Bot**: Built with `py-cord` 2.6.1, running on the main thread
2.  **Web UI**: Built with `Flask` 3.1.3 + `Waitress` 3.0.2, running in a daemon thread on port 9374

Both frontends communicate with the underlying system through a set of specialized **Services**, ensuring consistent behavior and preventing code duplication.

```mermaid
graph TD
    User[User] -->|Interacts| Discord[Discord Bot<br/>py-cord 2.6.1]
    User -->|Browses| WebUI[Web Dashboard<br/>Flask 3.1.3 + Waitress 3.0.2]

    Discord --> Services
    WebUI --> Services

    subgraph Services [Shared Service Layer]
        Config[Config Service]
        Docker[Docker Service]
        Mech[Mech Service]
        Infra[Infrastructure Services]
        Scheduling[Scheduler Service]
    end

    Services -->|Reads/Writes| ConfigFiles[(JSON Configs<br/>config/)]
    Services -->|Controls| DockerEngine[Docker Engine<br/>via docker-py 7.1.0]
    Services -->|Caches| RAM[In-Memory Cache]
```

## Core Design Principles

### 1. Service-First Architecture
The **Service-First** pattern is the foundation of DDC. All business logic resides in the `services/` directory, organized by domain:

*   **No logic duplication**: Bot and Web UI call the same service methods
*   **Consistent behavior**: Same operations produce identical results regardless of entry point
*   **Reusable**: Services can be used by any frontend (Discord, Web, API)

### 2. Event-Driven Communication
Services communicate through the `EventManager` (`services/infrastructure/event_manager.py`) to maintain decoupling:

*   **No direct service-to-service calls**: Services emit events instead
*   **Loose coupling**: Services don't need to know about each other
*   **Extensible**: New services can listen to existing events without code changes
*   **Event history**: Last 100 events retained for debugging

```python
# EventManager usage
event_manager.emit_event('mech.donation_received', 'MechService', {
    'amount': 10.0,
    'total_donated': 125.0
})
```

### 3. Single Source of Truth

*   **Configuration**: `ConfigService` (`services/config/`) is the sole authority for all settings
*   **Docker Status**: `DockerStatusFetchService` (`services/docker_status/`) manages container state fetching
*   **Mech State**: `MechService` (`services/mech/`) handles evolution and power levels
*   **Task Scheduling**: `SchedulerService` (`services/scheduling/`) manages all automated tasks

### 4. Singleton Pattern
All core services use the singleton pattern for resource efficiency:

```python
# Example from services/config/config_service.py
_config_service_instance = None

def get_config_service() -> ConfigService:
    global _config_service_instance
    if _config_service_instance is None:
        _config_service_instance = ConfigService()
    return _config_service_instance
```

### 5. Multi-Layer Caching Strategy
DDC employs caching at multiple levels:

*   **Configuration Cache** (`services/config/config_cache_service.py`): Thread-safe cache with file-modification-time-based invalidation. Caches config data and decrypted tokens.
*   **Docker Status Cache** (`services/docker_service/status_cache_runtime.py`): Thread-safe in-memory snapshot of container statuses, published by the Discord cog via `DockerStatusCacheRuntime`. Uses `RLock` for safe cross-thread access.
*   **Performance Profiles** (`services/docker_status/performance_service.py`): Per-container performance tracking with adaptive timeouts (5s-45s range). Classifies containers as fast/slow. Keeps last 20 measurements per container.
*   **Mech Animation Cache** (`cached_animations/`): Pre-rendered WebP animations cached on disk.
*   **Mech Display Cache** (`cached_displays/`): Static mech display images (shadow/unlocked variants) pre-rendered as WebP files.

## Process Model

```mermaid
graph LR
    subgraph "Single Python Process (run.py)"
        Main["Main Thread<br/>Discord Bot (py-cord)"]
        Web["Daemon Thread<br/>Waitress (4 threads)"]
        Gevent["gevent monkey-patching<br/>(web background tasks)"]
    end

    Main -->|"time.sleep(1) then run_bot()"| BotLoop[asyncio event loop]
    Web -->|"serve(app, port=9374)"| FlaskApp[Flask App]
    Gevent -.->|patches| Web
```

**Startup sequence** (in `run.py`):
1. Waitress web server starts in a daemon thread (`Web-UI`)
2. 1-second pause for web server initialization
3. Discord bot starts on the main thread (handles SIGINT/SIGTERM)
4. If the bot exits, the daemon web thread is killed automatically

## Docker Deployment

*   **Base image**: Alpine 3.23.3 (multi-stage build)
*   **Entrypoint**: `scripts/entrypoint.sh` -- handles permission setup, docker socket group access, then drops privileges via `su-exec` before running `python3 run.py`
*   **Docker socket**: Mounted read-only (`/var/run/docker.sock:/var/run/docker.sock:ro`)
*   **Security**: `no-new-privileges:true`, non-root execution via `su-exec`
*   **Port**: 9374
*   **Persistent volumes**: `./config:/app/config`, `./logs:/app/logs`
*   **Resource limits**: Up to 2 CPUs, 512MB memory (configurable in docker-compose.yml)

## Directory Structure

```
dockerdiscordcontrol/
├── run.py                             # Single entry point (starts bot + web)
├── bot.py                             # Discord bot module entry
├── wsgi.py                            # WSGI entry (dev/alternative)
├── Dockerfile                         # Multi-stage Alpine build
├── docker-compose.yml                 # Production compose config
├── requirements.prod.txt              # Pinned production dependencies
├── app/                               # Flask web application
│   ├── web_ui.py                     # create_app entry point
│   ├── auth.py                       # Authentication
│   ├── constants.py                  # App constants
│   ├── blueprints/                   # Web route blueprints
│   │   ├── main_routes.py           # Main configuration routes
│   │   ├── log_routes.py            # Log viewing routes
│   │   ├── tasks_bp.py              # Task management routes
│   │   ├── action_log_routes.py     # Action logging routes
│   │   ├── automation_routes.py     # Automation routes
│   │   └── security_routes.py       # Authentication routes
│   ├── bootstrap/                    # Application initialization
│   │   ├── performance.py           # Startup performance tracking
│   │   └── runtime.py               # Bootstrap runtime
│   ├── bot/                          # Bot-specific application layer
│   │   ├── factory.py               # Bot factory and initialization
│   │   ├── commands.py              # Command registration
│   │   ├── events.py                # Event handlers
│   │   ├── runtime.py               # Bot runtime
│   │   ├── startup.py               # Startup orchestration
│   │   ├── startup_context.py       # Startup context management
│   │   ├── token.py                 # Token handling
│   │   ├── dependencies.py          # Dependency injection
│   │   └── startup_steps/           # Modular startup sequence
│   │       ├── commands.py
│   │       ├── cooldowns.py
│   │       ├── diagnostics.py
│   │       ├── member_count.py
│   │       ├── notifications.py
│   │       ├── power.py
│   │       ├── scheduler.py
│   │       └── sequence.py
│   ├── web/                          # Web-specific utilities
│   │   ├── app_factory.py           # Flask app factory
│   │   ├── blueprints.py            # Blueprint registration
│   │   ├── extensions.py            # Flask extensions
│   │   ├── background.py            # Background task support
│   │   ├── compat.py                # gevent compatibility layer
│   │   ├── config.py                # Web config
│   │   ├── diagnostics.py           # Web diagnostics
│   │   ├── logging.py               # Web logging setup
│   │   ├── routes.py                # Route helpers
│   │   └── security.py              # Web security
│   ├── static/                       # CSS, JS, images
│   ├── templates/                    # Jinja2 templates
│   └── utils/                        # Web-specific utilities
├── cogs/                              # Discord bot command modules
│   ├── docker_control.py            # Main container control commands
│   ├── control_ui.py                # Discord UI components
│   ├── control_helpers.py           # Control helper utilities
│   ├── status_handlers.py           # Status display handlers
│   ├── status_info_integration.py   # Status info integration
│   ├── scheduler_commands.py        # Task scheduling commands
│   ├── translation_manager.py       # Multi-language support (de, fr, en)
│   ├── admin_overview.py            # Admin overview commands
│   ├── auto_action_monitor.py       # Auto-action monitoring
│   ├── autocomplete_handlers.py     # Autocomplete for commands
│   └── enhanced_info_modal_simple.py # Enhanced info modal
├── services/                          # Core business logic (Service-First)
│   ├── config/                       # Configuration management
│   │   ├── config_service.py        # Unified configuration service (singleton)
│   │   ├── config_cache_service.py  # Thread-safe configuration caching
│   │   ├── config_validation_service.py  # Config validation
│   │   ├── config_loader_service.py      # Config file loading
│   │   ├── config_migration_service.py   # Config schema migrations
│   │   ├── config_form_parser_service.py # Web form parsing
│   │   ├── channel_config_service.py     # Channel configuration
│   │   ├── container_config_save_service.py # Container config persistence
│   │   └── server_config_service.py      # Server-level config
│   ├── docker_service/               # Docker operations
│   │   ├── docker_action_service.py  # Container start/stop/restart
│   │   ├── docker_client_pool.py     # Docker client connection pooling
│   │   ├── docker_utils.py           # Docker utility functions
│   │   ├── server_order.py           # Container ordering logic
│   │   └── status_cache_runtime.py   # In-memory status cache snapshot
│   ├── docker_status/                # Docker status management
│   │   ├── fetch_service.py          # Status fetching with retry logic
│   │   ├── performance_service.py    # Adaptive timeout profiling
│   │   └── models.py                 # Status/performance data models
│   ├── donation/                     # Donation system
│   │   ├── unified_donation_service.py  # Unified donation processing
│   │   ├── donation_management_service.py # Donation management
│   │   ├── donation_config.py        # Donation configuration
│   │   ├── donation_utils.py         # Donation utilities
│   │   ├── notification_service.py   # Donation notifications
│   │   └── unified/                  # Unified donation sub-module
│   ├── mech/                         # Mech evolution system
│   │   ├── mech_service.py           # Mech state management
│   │   ├── mech_evolutions.py        # Evolution definitions
│   │   ├── mech_state_manager.py     # State persistence
│   │   ├── mech_data_store.py        # Data storage
│   │   ├── mech_images.py            # Image handling
│   │   ├── mech_display_cache_service.py  # Display caching
│   │   ├── mech_status_cache_service.py   # Status caching
│   │   ├── mech_high_res_service.py       # High-res rendering
│   │   ├── mech_reset_service.py          # Mech reset logic
│   │   ├── mech_story_service.py          # Story/lore content
│   │   ├── mech_service_adapter.py        # Service adapter
│   │   ├── animation_cache_service.py     # Animation caching
│   │   ├── speed_levels.py                # Speed level definitions
│   │   ├── progress_paths.py              # Progress path definitions
│   │   ├── progress_service.py            # Progress tracking
│   │   ├── monthly_member_cache.py        # Monthly member cache
│   │   └── progress/                      # Progress sub-module
│   ├── infrastructure/               # Infrastructure services
│   │   ├── event_manager.py          # Event-driven communication
│   │   ├── spam_protection_service.py     # Spam protection
│   │   ├── container_info_service.py      # Container information (per-container JSON)
│   │   ├── container_status_service.py    # Container status queries
│   │   ├── action_log_service.py          # Action logging
│   │   ├── action_logger.py               # Action logger utility
│   │   ├── docker_connectivity_service.py # Docker connectivity checks
│   │   ├── dynamic_cooldown_manager.py    # Dynamic cooldown management
│   │   └── update_notifier.py             # Update notifications
│   ├── scheduling/                   # Task scheduling (APScheduler 3.11.2)
│   │   ├── scheduler_service.py      # Scheduler service
│   │   ├── scheduler.py              # Scheduler core
│   │   ├── runtime.py                # Scheduler runtime
│   │   ├── schedule_helpers.py       # Schedule helper functions
│   │   └── donation_message_service.py # Scheduled donation messages
│   ├── automation/                   # Auto-action system
│   │   ├── automation_service.py     # Automation orchestration
│   │   ├── auto_action_config_service.py  # Auto-action configuration
│   │   └── auto_action_state_service.py   # Auto-action state tracking
│   ├── discord/                      # Discord-specific services
│   │   ├── channel_cleanup_service.py          # Channel cleanup
│   │   ├── conditional_update_cache_service.py # Conditional update caching
│   │   ├── embed_helper_service.py             # Embed building
│   │   └── status_overview_service.py          # Status overview generation
│   ├── status/                       # Status services
│   │   └── status_cache_service.py   # Status caching
│   ├── member_count/                 # Member count tracking
│   │   └── service.py               # Member count service
│   ├── web/                          # Web-specific services
│   │   ├── configuration_page_service.py   # Config page rendering
│   │   ├── configuration_save_service.py   # Config save handling
│   │   ├── container_log_service.py        # Container log viewing
│   │   ├── container_refresh_service.py    # Container refresh
│   │   ├── diagnostics_service.py          # Diagnostics
│   │   ├── donation_service.py             # Web donation handling
│   │   ├── donation_status_service.py      # Donation status display
│   │   ├── donation_tracking_service.py    # Donation tracking
│   │   ├── mech_music_service.py           # Mech music
│   │   ├── mech_status_details_service.py  # Mech status details
│   │   ├── mech_web_service.py             # Mech web interface
│   │   ├── performance_stats_service.py    # Performance statistics
│   │   ├── security_service.py             # Web security service
│   │   └── task_management_service.py      # Task management
│   ├── admin/                        # Admin utilities
│   │   └── admin_service.py          # Admin service
│   └── exceptions.py                 # Shared service exceptions
├── utils/                             # Shared utilities
│   ├── logging_utils.py              # Logging setup
│   ├── config_cache.py               # Config cache utilities
│   ├── common_helpers.py             # Common helper functions
│   ├── time_utils.py                 # Time utilities
│   ├── key_crypto.py                 # Key/token encryption
│   ├── token_security.py             # Token security
│   ├── performance_metrics.py        # Performance metrics
│   ├── observability.py              # Observability utilities
│   ├── import_utils.py               # Import utilities
│   └── app_commands_helper.py        # App command helpers
├── config/                            # JSON configuration files (persistent, mounted volume)
│   ├── containers/                   # Per-container JSON config files
│   └── channels/                     # Per-channel JSON config files
├── cached_animations/                 # Pre-rendered WebP animations (built into image)
├── cached_displays/                   # Pre-rendered mech display images (built into image)
├── encrypted_assets/                  # Encrypted mech artwork
├── templates/                         # Additional templates
├── scripts/                           # Maintenance and deployment scripts
├── tools/                             # Development analysis tools
├── docs/                              # Documentation
├── tests/                             # Test suite
│   ├── unit/                         # Unit tests
│   ├── integration/                  # Integration tests
│   ├── performance/                  # Performance tests
│   ├── security/                     # Security tests
│   └── load/                         # Load tests
└── logs/                              # Application logs (persistent, mounted volume)
```

## Docker Integration

DDC uses the **Docker Python SDK** (`docker` 7.1.0) with a connection pooling layer (`services/docker_service/docker_client_pool.py`):

*   **Socket communication**: Direct API calls via `/var/run/docker.sock` (mounted read-only)
*   **Connection pooling**: `DockerClientService` manages a pool of `docker.DockerClient` instances
*   **Fallback strategy**: Tries `DockerClient(base_url=...)` first, falls back to `docker.from_env()`
*   **Async support**: Uses `asyncio.to_thread()` for non-blocking Docker API calls
*   **Adaptive timeouts**: Per-container timeouts via `PerformanceProfileService` (5s-45s range)

## Multi-Language Support

The translation system (`cogs/translation_manager.py`) provides i18n via a singleton `TranslationManager`:

*   **Supported languages**: German (`de`), French (`fr`), English (`en` -- default/fallback)
*   **Implementation**: In-memory dictionary lookup with `lru_cache` optimization
*   **Usage in code**: `_(text)` function for both Discord commands and Jinja2 templates

## Key Dependencies (from requirements.prod.txt)

| Package | Version | Purpose |
|---------|---------|---------|
| Flask | 3.1.3 | Web framework |
| py-cord | 2.6.1 | Discord bot framework |
| waitress | 3.0.2 | Production WSGI server |
| docker | 7.1.0 | Docker Python SDK |
| gevent | 25.5.1 | Cooperative concurrency for web background tasks |
| APScheduler | 3.11.2 | Task scheduling |
| cachetools | 5.3.2 | Cache utilities (LRU, TTL) |
| Flask-HTTPAuth | 4.8.0 | Web authentication |
| flask-limiter | 3.5.0 | Rate limiting |
| Pillow | >=12.1.1 | Mech animation image processing |
| cryptography | >=46.0.5 | Token encryption |

## Data Flow Examples

### Container Start Operation

1.  **User Action**: User clicks "Start" in Discord or Web UI
2.  **Frontend Layer**: Bot/Web UI calls the docker action service
3.  **Service Layer**: `DockerActionService` acquires a client from `DockerClientService` pool and executes the Docker API call
4.  **Cache Update**: `DockerStatusCacheRuntime` snapshot is refreshed
5.  **Event Emission**: Event emitted via `EventManager`
6.  **Listeners React**:
    *   `ActionLogService` records the action
    *   Status overview updated in Discord channels
7.  **Response**: Result returned to user with success/failure message

### Mech Donation Flow

1.  **Event Trigger**: Donation event occurs (Ko-fi webhook or manual)
2.  **State Update**: `UnifiedDonationService` validates and processes donation
3.  **Calculation**: `MechService` recalculates power level
4.  **Evolution Check**: Checks if evolution threshold reached
5.  **Event Emission**: `mech.donation_received` event via `EventManager`
6.  **Reactions**:
    *   Animation cache invalidated for new level
    *   Discord notification sent to configured channel
    *   Action logged for audit trail
7.  **Persistence**: State saved to `config/mech_state.json`

### Scheduled Task Execution

1.  **Trigger**: APScheduler triggers task at scheduled time
2.  **Task Lookup**: `SchedulerService` loads task configuration
3.  **Validation**: Checks if task is still valid and enabled
4.  **Execution**: Calls appropriate service method (e.g., container start)
5.  **Logging**: Task execution logged with result
6.  **Notification**: Discord notification sent if configured
