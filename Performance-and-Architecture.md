# Performance and Architecture

This page documents DDC's architecture and performance characteristics as implemented in the current codebase (v2.1.x, `develop` branch).

## Process Model

DDC runs as a **single process** with two components sharing the same Python interpreter:

- **Web UI**: Flask 3.1.3 served by Waitress 3.0.2 on port 9374, running in a daemon thread with 4 worker threads.
- **Discord Bot**: py-cord 2.6.1 running in the main thread, handling signals (SIGINT/SIGTERM).

The entry point is `run.py`. The web server thread is started first as a daemon, then the bot takes over the main thread. If the bot exits, the daemon thread is automatically killed.

**Source**: `run.py` lines 27-77.

```python
# Simplified from run.py
web_thread = threading.Thread(target=start_web_server, daemon=True, name="Web-UI")
web_thread.start()
run_bot()  # Main thread - py-cord handles signals here
```

Waitress configuration (from `run.py`):
```python
serve(app, host="0.0.0.0", port=9374, threads=4, ident="DDC-Web", _quiet=True)
```

## Key Dependencies

Versions from `requirements.prod.txt`:

| Package | Version | Role |
|---------|---------|------|
| Flask | 3.1.3 | Web framework |
| Waitress | 3.0.2 | Production WSGI server |
| py-cord | 2.6.1 | Discord bot framework |
| docker (docker-py) | 7.1.0 | Docker Engine API client |
| cryptography | >=46.0.5 | Token encryption |
| APScheduler | 3.11.2 | Task scheduling |
| cachetools | 5.3.2 | LRU cache for animations |
| gevent | 25.5.1 | Async container lifecycle management |
| Flask-HTTPAuth | 4.8.0 | Web panel authentication |
| Pillow | >=12.1.1 | Mech animation image processing |
| flask-limiter | >=3.5.0 | Rate limiting |

## Architecture Layers

### Presentation Layer

Two user-facing interfaces share the same service layer:

- **Discord Bot** (`bot.py`, `cogs/`): Slash commands, UI components (buttons/views), event handlers, multi-language support (de/fr/en).
- **Web UI** (`app/`): Flask blueprints, factory pattern via `app/web_ui.py` (`create_app()`), Jinja2 templates, REST API endpoints.

### Service Layer

DDC uses a "Service First" architecture with domain-driven design. Services live under `services/` and follow these patterns:

- **Singleton instances** via `get_*_service()` factory functions.
- **Frozen dataclasses** for Request/Result objects (type safety, immutability).
- **ServiceResult pattern** for consistent error handling across services.
- **Event-driven communication** via `EventManager` (`services/infrastructure/event_manager.py`).

Key service domains:
- `services/config/` -- Configuration loading, caching, validation, token encryption.
- `services/docker_service/` -- Docker client pooling, status fetching.
- `services/docker_status/` -- Performance profiling, adaptive timeouts.
- `services/discord/` -- Conditional update cache, embed management.
- `services/mech/` -- Mech evolution system, animation caching.
- `services/infrastructure/` -- Container status, event manager.
- `services/status/` -- Status cache pass-through to ContainerStatusService.
- `services/donation/` -- Ko-fi donation management.
- `services/web/` -- Web panel page services.

### Integration Layer

- **Docker Engine**: Accessed via docker-py 7.1.0 through a Unix socket (`/var/run/docker.sock`). No Docker CLI dependency in the container.
- **Discord API**: Via py-cord 2.6.1.
- **File System**: JSON config files in `/app/config/`.

## Caching Architecture

DDC uses a multi-layer caching strategy. Each layer addresses a different data access pattern.

### L1: Configuration Cache

**File**: `services/config/config_cache_service.py`

Caches parsed JSON configuration in memory. Invalidation is based on the filesystem modification time of the config directory -- if the config file hasn't been modified, the cached copy is returned.

- **Thread safety**: `threading.Lock`
- **Invalidation**: On config directory `mtime` change
- **Token caching**: Decrypted tokens are cached by SHA-256 hash of (encrypted_token + password_hash)

### L2: Docker Status Cache

**File**: `services/infrastructure/container_status_service.py`, `services/docker_service/status_cache_runtime.py`

Two cooperating components:

1. **ContainerStatusService**: Maintains a TTL-based cache of raw Docker data and formatted status tuples. Default TTL is 30 seconds, configurable via `DDC_DOCKER_CACHE_DURATION`.

2. **DockerStatusCacheRuntime**: A thread-safe snapshot container (`threading.RLock`) that the Discord cog publishes to. Other modules read from this snapshot without importing the heavy cog. Uses `copy.deepcopy` for safe cross-thread access.

### L3: Performance Profile Cache

**File**: `services/docker_status/performance_service.py`

Tracks per-container response times in a sliding window (last 20 measurements) and calculates adaptive timeouts.

- **Timeout range**: 5,000ms (min) to 45,000ms (max)
- **Default timeout**: 30,000ms for unknown containers
- **Classification**: Containers with avg response > 8,000ms are classified as "slow"
- **Timeout formula**: `max(avg * 2.0, worst * 1.5, 5000)`, capped at max_timeout. Containers with < 80% success rate get an additional 1.5x multiplier.

Configuration defaults (from `PerformanceConfig` dataclass in `services/docker_status/models.py`):

| Parameter | Default | Description |
|-----------|---------|-------------|
| `min_timeout` | 5,000ms | Minimum adaptive timeout |
| `max_timeout` | 45,000ms | Maximum adaptive timeout |
| `default_timeout` | 30,000ms | Timeout for new containers |
| `slow_threshold` | 8,000ms | Threshold for "slow" classification |
| `history_window` | 20 | Sliding window size |
| `timeout_multiplier` | 2.0 | Base multiplier for avg response time |

### L4: Discord Conditional Update Cache

**File**: `services/discord/conditional_update_cache_service.py`

Tracks the last content sent per `channel_id:display_name` key. If content hasn't changed, the Discord API call is skipped entirely. Logs statistics every 50 skipped updates. Automatic cleanup triggers every 100 operations when cache exceeds 50 entries, keeping the 25 most recent.

### L5: Discord UI Performance Caches

**File**: `cogs/control_ui.py`

Module-level caches for hot-path UI operations:

- `_timestamp_format_cache` -- Formatted timezone strings (max 100 entries, evicts oldest 20).
- `_permission_cache` -- Channel permission lookups (max 50 entries, evicts oldest 10).
- `_view_cache` -- Discord view objects.
- `_translation_cache` -- Translations (LRU via `OrderedDict`).
- `_box_element_cache` -- Box elements (LRU via `OrderedDict`).

All caches are cleared every 5 minutes by `performance_cache_clear_loop` in `cogs/docker_control.py` (a `@tasks.loop(minutes=5)` task).

## Docker Client Pool

**File**: `services/docker_service/docker_client_pool.py`

The `DockerClientService` manages a pool of `docker.DockerClient` connections with queue-based access:

- **Max connections**: 3 (default).
- **Fast path**: Immediate acquisition from pool with async lock -- reuses existing clients, pings to verify liveness.
- **Slow path**: If pool is full, requests are queued. An event-driven processor (`asyncio.Event`) serves queued requests as clients become available. No busy-waiting.
- **Queue timeout**: `max(90s, operation_timeout * 3)`.
- **Connection creation**: Reads `docker_socket_path` from `docker_config.json`, falls back to `docker.from_env()`.
- **Stale connection cleanup**: Every 60 seconds, dead connections are pinged and discarded.
- **Statistics tracking**: Total requests, timeouts, average wait time, max queue depth.

Request/Result pattern:
```python
# Frozen dataclasses for type-safe API
DockerClientRequest(operation='stats', container_name='nginx', timeout_seconds=30.0)
DockerClientResult(success=True, client=..., queue_wait_time_ms=0.0, connection_time_ms=12.3)
```

## Animation Cache

**File**: `services/mech/animation_cache_service.py`

The `AnimationCacheService` pre-generates mech animations at 100% speed and stores them as WebP files on disk (`cached_animations/` directory). Speed adjustments are done by modifying frame durations at runtime rather than re-rendering frames.

Key optimizations:
- **Speed quantization**: Speeds are rounded to 5% buckets (5, 10, 15, ..., 100), reducing unique cache entries by ~80%.
- **LRU RAM cache**: Only the 4 most recently used animations are kept in memory (`cachetools.LRUCache(maxsize=4)`).
- **Cache-only in Docker**: The production container only includes pre-built `cached_animations/` -- no source PNG frames are shipped.
- **Resolution tiers**: "small" and "big" variants.

## Docker Image Optimization

**File**: `Dockerfile`

DDC uses a multi-stage build on **Alpine 3.23.3**:

### Build Stage

1. Installs build-time dependencies (gcc, musl-dev, libffi-dev, openssl-dev, jpeg-dev, zlib-dev).
2. Creates a virtualenv with all Python packages.
3. Strips pip/setuptools/wheel from the venv.
4. Strips `.so` binaries with `--strip-unneeded`.
5. Removes `.pyc`, `__pycache__`, test directories, `.egg-info`.
6. Extracts cleaned `site-packages` to `/runtime/site-packages`.

### Production Stage

1. Installs only runtime dependencies: `python3`, `ca-certificates`, `jpeg`, `zlib`, `tzdata`, `su-exec`, `expat`.
2. Copies cleaned `site-packages` from builder to `/opt/runtime/site-packages`.
3. Strips the CPython standard library: removes `test`, `ensurepip`, `idlelib`, `tkinter`, `turtledemo`, `lib2to3`, `pydoc_data`, `unittest`, `distutils`, `xmlrpc`, and test subdirectories.
4. Strips the Python interpreter binary and `lib-dynload/*.so` files.
5. Removes `wget` (CVE mitigation).
6. Runs as a dedicated `ddc` user (UID 1000) in the `docker` group. Entrypoint starts as root to fix volume permissions, then drops privileges.

Environment variables set in the image:
```
PYTHONPATH="/app:/opt/runtime/site-packages"
PYTHONDONTWRITEBYTECODE=1
PYTHONUNBUFFERED=1
PYTHONOPTIMIZE=1
```

## Configurable Performance Settings

These environment variables can be set in the Web UI's Advanced Settings or via Docker environment:

| Variable | Default | Description |
|----------|---------|-------------|
| `DDC_DOCKER_CACHE_DURATION` | `30` | Docker status cache TTL in seconds |
| `DDC_BACKGROUND_REFRESH_INTERVAL` | `30` | Seconds between background status refreshes |
| `DDC_BACKGROUND_REFRESH_LIMIT` | `50` | Max containers per background refresh |
| `DDC_BACKGROUND_REFRESH_TIMEOUT` | `30` | Timeout for background refresh operations |

**Source**: `services/web/configuration_page_service.py`, `app/utils/web_helpers.py`, `app/templates/_advanced_settings_modal.html`.

## Background Services

DDC runs several background loops (all in `cogs/docker_control.py`):

| Loop | Interval | Purpose |
|------|----------|---------|
| `heartbeat_send_loop` | Configurable | Sends heartbeat pings |
| `status_update_loop` | Configurable | Refreshes container statuses |
| `periodic_message_edit_loop` | Configurable | Updates Discord status messages |
| `inactivity_check_loop` | Configurable | Checks for inactive channels |
| `performance_cache_clear_loop` | 5 minutes | Clears UI caches to prevent memory growth |

## Monitoring

**Docker resource monitoring:**
```bash
docker stats ddc --no-stream
```

**Cache performance logs** (automatic, every 50 skipped updates):
```
UPDATE_STATS: Skipped 150 / Sent 30 (83.3% saved)
```

**Pool statistics** are available programmatically via:
```python
service = get_docker_client_service()
stats = service.get_queue_stats()
# Returns: total_requests, timeouts, average_wait_time, current_queue_size, etc.
```
