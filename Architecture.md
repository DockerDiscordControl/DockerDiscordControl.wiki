# System Architecture

DockerDiscordControl follows a service-oriented architecture: business logic lives in reusable service modules under `services/`, and the Discord bot and the web UI both call into them.

## High-Level Overview

The DDC container runs two things:

1.  **The DDC application**: one Python process (`run.py`) running as user `ddc`. The **py-cord** Discord bot runs on the main thread. The **Flask** web UI runs in a daemon thread, served by **Waitress** (or by werkzeug's TLS server when `DDC_TLS_MODE=self-signed`).
2.  **The Docker allowlist proxy**: a small stdlib-only Python process running as user `ddcproxy`. It is the only thing that opens the Docker socket. DDC talks to Docker only through the proxy's socket `/run/ddc-proxy/docker.sock`.

```mermaid
graph TD
    User[User] -->|Interacts| Discord[Discord Bot<br/>py-cord 2.6.1]
    User -->|Browses| WebUI[Web Dashboard<br/>Flask 3.1.3 + Waitress 3.0.2]

    Discord --> Services
    WebUI --> Services

    subgraph Services [Shared Service Layer - user ddc]
        Config[Config Service]
        Docker[Docker Service]
        Mech[Mech Service]
        Infra[Infrastructure Services]
        Scheduling[Scheduler Service]
    end

    Services -->|Reads/Writes| ConfigFiles[(JSON Configs<br/>config/)]
    Services -->|docker-py 7.1.0| Proxy[Allowlist proxy<br/>user ddcproxy<br/>/run/ddc-proxy/docker.sock]
    Proxy -->|allowed calls only| DockerEngine[Docker Engine<br/>/var/run/docker.sock]
    Services -->|Caches| RAM[In-Memory Cache]
```

## Core Design Principles

### 1. Service-First Architecture
All business logic resides in `services/`, organized by domain:

*   **No logic duplication**: Bot and Web UI call the same service methods
*   **Consistent behavior**: Same operations produce identical results regardless of entry point
*   **Request/Result objects**: many services take and return (often frozen) dataclasses

### 2. Events for decoupled notifications
`EventManager` (`services/infrastructure/event_manager.py`) carries a small number of events between services. Most service-to-service interaction is still a direct call.

*   Events in use: `donation_completed` and `donation_reset` (from the donation service), `discord_update_needed` (from the mech status cache), and `channel_config_changed` (from the configuration save service)
*   **Event history**: the last 100 events are kept for debugging

```python
# services/donation/unified/events.py
event_manager.emit_event(
    event_type="donation_completed",
    source_service="unified_donations",
    data=event_data,
)
```

### 3. Single Source of Truth

*   **Configuration**: `ConfigService` (`services/config/`) is the authority for all settings
*   **Docker Status**: `DockerStatusFetchService` (`services/docker_status/`) fetches container state; `ContainerStatusService` (`services/infrastructure/`) holds the one status cache
*   **Docker clients**: `build_docker_client` (`services/docker_service/client_factory.py`) is the only place a Docker client is built. It follows `DOCKER_HOST`.
*   **Mech State**: `MechService` (`services/mech/`) handles evolution and power levels
*   **Task Scheduling**: `SchedulerService` (`services/scheduling/`) manages all automated tasks

### 4. Singleton Pattern
Core services are singletons behind `get_*_service()` functions:

```python
# services/config/config_service.py
def get_config_service() -> ConfigService:
    global _config_service_instance
    if _config_service_instance is None:
        _config_service_instance = ConfigService()
    return _config_service_instance
```

### 5. Multi-Layer Caching Strategy

*   **Configuration Cache** (`services/config/config_cache_service.py`): lock-protected cache, invalidated when the newest modification time of the config directory or its subdirectories changes. Also caches decrypted tokens.
*   **Docker Status Cache** (`services/infrastructure/container_status_service.py` + `services/docker_service/status_cache_runtime.py`): one status cache, plus a thread-safe (`RLock`) snapshot that the Discord cog publishes for other modules.
*   **Performance Profiles** (`services/docker_status/performance_service.py`): per-container response-time tracking with adaptive timeouts (10 s-45 s). Keeps the last 20 measurements and classifies containers as fast or slow.
*   **Mech Animation Cache** (`cached_animations/`): pre-rendered WebP animations, built into the image.
*   **Mech Display Cache** (`cached_displays/`): pre-rendered mech display images (WebP), built into the image.

## Process Model

```mermaid
graph LR
    subgraph "Process 1: python3 run.py (user ddc)"
        Main["Main Thread<br/>Discord Bot (py-cord)"]
        Web["Daemon Thread 'Web-UI'<br/>Waitress (4-8 threads)<br/>or werkzeug TLS server"]
        BG["Background threads<br/>Docker cache refresh, mech decay"]
    end
    subgraph "Process 2: allowlist proxy (user ddcproxy)"
        Proxy["python3 -I allowlist_proxy.py<br/>restarted by a shell loop"]
    end

    Main -->|"time.sleep(1) then run_bot()"| BotLoop[asyncio event loop]
    Web -->|"serve(app, port=DDC_WEB_PORT)"| FlaskApp[Flask App]
    BotLoop -->|Docker calls| Proxy
    FlaskApp -->|Docker calls| Proxy
```

**Container start** (`scripts/entrypoint.sh`, as root):
1. Validate `PUID`/`PGID` and (re)create the `ddc` user if they differ from 1000/1000
2. Add `ddcproxy` (not `ddc`) to the Docker socket's group, and warn loudly if `ddc` could still open the socket directly
3. Create and repair ownership of the data directories (`config`, `logs`, `cached_displays`, `cached_animations`, `assets`) without following links
4. Check that `ddc` can write to `config/`
5. Start the allowlist proxy as `ddcproxy` and point `DOCKER_HOST` at it
6. Drop to `ddc` via `su-exec` and run `python3 run.py`

**Application start** (`run.py`):
1. The web server starts in a daemon thread (`Web-UI`). The thread-pool size is `max(4, min(8, CPUs))`, or `DDC_WAITRESS_THREADS`.
2. 1-second pause
3. The Discord bot starts on the main thread
4. If the bot exits, the daemon web thread ends with it. If the web server fails, the **whole process** exits so Docker's restart policy restarts the container.

**gevent** is installed, but monkey-patching is opt-in (`DDC_ENABLE_GEVENT=1`) and off in production.

**Web request pipeline** (`app/web/app_factory.py`): trusted-proxy header handling → TLS mode → rate limiting → blueprints → CSRF → 2FA gate → security headers and idle timeout.

## Docker Deployment

*   **Base image**: Alpine 3.24 (digest-pinned, multi-stage build), with Alpine's own `python3` (3.14)
*   **Version**: `ENV DDC_VERSION` in the Dockerfile is the single source for the panel footer, `/health` (logged-in callers) and the start banner: `3.1.0` in the released image, `3.1.1` on the `develop` branch
*   **Users**: `ddc` (1000:1000) runs the app, `ddcproxy` (2375) runs the proxy. `ddc` is a member of the `ddcproxy` group only, so it can reach the proxy socket but not the Docker socket.
*   **Code ownership**: `/app` and `/opt/ddc-proxy` belong to root and are read-only for others. Only the data directories belong to `ddc`.
*   **Docker socket**: mounted as `/var/run/docker.sock:ro`. `:ro` protects the socket file, not the API. The proxy is what limits DDC.
*   **Security**: `no-new-privileges:true`, non-root execution. See [Security](Security).
*   **Port**: 9374 (`DDC_WEB_PORT`)
*   **Persistent volumes**: `./config:/app/config`, `./logs:/app/logs`
*   **Logs**: the container log is limited by the compose file to 3 files of 10 MB; `logs/discord.log` rotates at 10 MB (6 files), `logs/bot_error.log` at 5 MB (4 files)
*   **Resource limits**: up to 2 CPUs, 512 MB memory, 256 processes (configurable in docker-compose.yml)

## Directory Structure

```
dockerdiscordcontrol/
├── run.py                             # Single app entry point (starts bot + web)
├── bot.py                             # Discord bot module entry
├── wsgi.py                            # WSGI entry (dev/alternative)
├── Dockerfile                         # Multi-stage Alpine build
├── docker-compose.yml                 # Production compose config
├── requirements.prod.txt              # Production dependencies
├── app/                               # Flask web application
│   ├── web_ui.py                     # create_app entry point
│   ├── auth.py                       # Login check, session binding, rate limiters
│   ├── constants.py
│   ├── blueprints/                   # Web route blueprints
│   │   ├── main_routes.py           # Main configuration routes, /setup
│   │   ├── login_routes.py          # /login, /logout
│   │   ├── two_factor_routes.py     # /security/2fa (2FA gate and pages)
│   │   ├── backup_routes.py         # Configuration backup/restore
│   │   ├── security_routes.py
│   │   ├── system_routes.py
│   │   ├── group_routes.py
│   │   ├── translation_routes.py
│   │   ├── log_routes.py            # Log viewing routes
│   │   ├── tasks_bp.py              # Task management routes
│   │   ├── action_log_routes.py     # Action log routes
│   │   └── automation_routes.py     # Automation routes
│   ├── bootstrap/                    # performance.py, runtime.py
│   ├── bot/                          # Bot application layer
│   │   ├── factory.py, commands.py, events.py, runtime.py, startup.py,
│   │   ├── startup_context.py, token.py, dependencies.py
│   │   └── startup_steps/           # commands, cooldowns, diagnostics, donation_panels,
│   │                                #   member_count, notifications, power, private_panels,
│   │                                #   scheduler, sequence
│   ├── web/                          # Web app setup
│   │   ├── app_factory.py           # Flask app factory
│   │   ├── extensions.py            # Trusted-proxy handling, rate limiter setup
│   │   ├── tls.py                   # DDC_TLS_MODE, self-signed certificate, TLS server
│   │   ├── csrf.py                  # Flask-WTF CSRF protection
│   │   ├── security.py              # Security headers, idle timeout, raw-socket notice
│   │   ├── two_factor.py            # Installs the 2FA gate
│   │   ├── compat.py                # Opt-in gevent support
│   │   ├── background.py            # Background threads
│   │   ├── config.py                # Flask config, secret key
│   │   ├── routes.py                # /health, /api/admin-users
│   │   ├── i18n.py, logging.py, diagnostics.py, blueprints.py, action_logger.py, next_url.py
│   ├── static/                       # CSS, JS, images
│   ├── templates/                    # Jinja2 templates
│   └── utils/                        # Web helpers
├── cogs/                              # Discord bot modules
│   ├── docker_control.py            # Main cog
│   ├── background_loops.py          # Periodic loops (mixin); the status loop is the one beat
│   ├── message_updates.py           # Edits the due status messages after each status fetch (mixin)
│   ├── slash_commands.py, control_ui.py, control_helpers.py, status_handlers.py,
│   ├── status_info_integration.py, admin_overview.py, admin_ui.py, auto_action_monitor.py,
│   ├── action_effect.py, channel_lifecycle.py, ddc_ui.py, donation_ui.py, mech_ui.py,
│   ├── enhanced_info_modal_simple.py, group_control.py, help_embed.py, info_extras.py,
│   ├── loop_safety.py, overview_embeds.py, player_joins.py, stack_restart.py,
│   ├── task_ui.py, task_player_options.py,
│   ├── translation_manager.py, translation_monitor.py, watchdog_maintenance.py
├── services/                          # Core business logic (Service-First)
│   ├── docker_proxy/                 # allowlist_proxy.py - the Docker allowlist proxy
│   ├── config/                       # config_service, config_cache_service, loader, validation,
│   │                                 #   migration, form parser, channel/container/server config,
│   │                                 #   backup_service, group_service, channel_roles, group_references
│   ├── docker_service/               # client_factory (the only Docker client builder),
│   │                                 #   docker_client_pool, docker_action_service, docker_utils,
│   │                                 #   group_actions, reachability, self_restart, server_order,
│   │                                 #   status_cache_runtime
│   ├── docker_status/                # fetch_service, performance_service, models
│   ├── automation/                   # auto actions, container_watch, alert_webhook,
│   │                                 #   image_updates, maintenance, own_actions
│   ├── scheduling/                   # scheduler_service (own check loop), scheduler, runtime,
│   │                                 #   cron_check, group_tasks, task_timezone, task_writeback,
│   │                                 #   player_gate (only when nobody plays), ...
│   ├── infrastructure/               # event_manager, spam_protection_service, action logging,
│   │                                 #   container status/info/facts, game queries, update_notifier, ...
│   ├── donation/                     # Donation system (unified/ sub-module)
│   ├── mech/                         # Mech evolution system and caches
│   ├── discord/                      # Channel cleanup, conditional update cache, embeds, overview,
│   │                                 #   message_lifetimes, private_panels
│   ├── translation/                  # Translation services
│   ├── status/                       # Status cache pass-through
│   ├── member_count/                 # Member count tracking
│   ├── web/                          # Web page services incl. two_factor_service.py
│   ├── admin/                        # admin_service.py
│   └── exceptions.py
├── utils/                             # Shared utilities (atomic_io, config_paths, settings,
│                                      #   token_security, key_crypto, logging_utils, ...)
├── locales/                           # Translation files (40 languages)
├── config/                            # Configuration (persistent volume): config.json,
│                                      #   channels/, containers/, two_factor.json, tls/, backups/
├── cached_animations/                 # Pre-rendered WebP animations (built into image)
├── cached_displays/                   # Pre-rendered mech display images (built into image)
├── assets/                            # Assets directory (owned by ddc at runtime)
├── templates/                         # Additional templates
├── scripts/                           # entrypoint.sh, fix_ownership.py, disable_2fa.py,
│                                      #   reset_password.py, check_image_boundary.sh, ...
├── tools/                             # Development tools
├── docs/                              # Documentation (SECURITY.md, V3_ARCHITECTURE_PLAN.md, ...)
├── tests/                             # unit, integration, spec, security, performance, load, js
└── logs/                              # Application logs (persistent volume)
```

## Docker Integration

DDC uses the **Docker Python SDK** (`docker` 7.1.0):

*   **Through the proxy**: every client is built by `build_docker_client` (`services/docker_service/client_factory.py`) via `docker.from_env()`, so it follows `DOCKER_HOST`. In the image, `DOCKER_HOST` is the proxy socket. The old `docker_socket_path` setting is no longer used.
*   **API version**: negotiated once with the daemon and reused.
*   **Connection pooling**: `DockerClientService` (`docker_client_pool.py`) keeps up to 3 `docker.DockerClient` instances.
*   **Async support**: `asyncio.to_thread()` for non-blocking Docker API calls
*   **Adaptive timeouts**: per-container timeouts via `PerformanceProfileService` (10 s-45 s)
*   **What the proxy allows**: list, inspect, logs, stats, start, stop, restart, image inspect. Everything else gets 403. See [Security](Security).

## Multi-Language Support

`cogs/translation_manager.py` provides a singleton `TranslationManager`:

*   **Languages**: every JSON file in `locales/` (40 languages). English (`en`) is the default and fallback.
*   **Implementation**: in-memory dictionaries loaded from `locales/*.json`
*   **Usage in bot code**: `_(text)`

## Key Dependencies (from requirements.prod.txt)

| Package | Version | Purpose |
|---------|---------|---------|
| Flask | 3.1.3 | Web framework |
| Werkzeug | >=3.1.6,<5 | WSGI toolkit; TLS server in self-signed mode |
| py-cord | 2.6.1 | Discord bot framework |
| waitress | 3.0.2 | Production WSGI server |
| docker | 7.1.0 | Docker Python SDK |
| gevent | 25.9.1 | Installed; monkey-patching only with `DDC_ENABLE_GEVENT=1` |
| cachetools | 5.3.2 | Cache utilities (e.g. animation LRU) |
| Flask-HTTPAuth | >=4.8.1,<5 | HTTP Basic fallback |
| Flask-WTF | >=1.2.1,<3 | CSRF protection |
| croniter | >=6.0.0,<8 | Cron schedules for tasks |
| segno | 1.6.6 | QR code for 2FA setup |
| psutil | >=7.0.0,<8 | Memory stats for the performance endpoint |
| opengsq | >=3.6.2,<4 | Game-server player counts |
| Pillow | >=12.1.1,<14 | Mech animation image processing |
| cryptography | >=50.0.0,<52 | Token encryption, TLS certificate |

APScheduler and flask-limiter are no longer used.

## Data Flow Examples

### Container Start Operation

1.  **User Action**: User clicks "Start" in Discord (scheduled tasks and group actions take the same path)
2.  **Frontend Layer**: the cog calls `DockerActionService`
3.  **Service Layer**: the service gets a client from the `DockerClientService` pool and sends `POST /containers/{id}/start` to the allowlist proxy, which forwards it to Docker
4.  **Logging**: the cog records the action with `log_user_action(...)` (action log)
5.  **Response**: the result is returned to the user with a success or failure message

### Mech Donation Flow

1.  **Trigger**: a donation is recorded by hand in the Web UI (`/api/donation/submit`) or from Discord
2.  **Processing**: `UnifiedDonationService` validates and records it, and the mech power and level are recalculated
3.  **Event Emission**: `donation_completed` via `EventManager`
4.  **Reaction**: the mech status cache handles the event and emits `discord_update_needed` so the Discord displays refresh

### Scheduled Task Execution

1.  **Trigger**: the scheduler's check loop (every 60 s by default, `DDC_SCHEDULER_CHECK_INTERVAL`) finds due tasks
2.  **Validation**: checks that the task is still valid and enabled. A task that was missed by more than the grace period is rescheduled, not run late.
3.  **Execution**: runs the task in batches, with limited concurrency (e.g. a container start through the proxy)
4.  **Logging**: the result is logged, and the task's next run is written back
