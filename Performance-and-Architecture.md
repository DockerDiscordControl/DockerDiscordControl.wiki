# Performance and Architecture

This page documents DDC's architecture and performance characteristics as implemented in v3.1.0. Changes on the `develop` branch for v3.1.1 are marked *(v3.1.1)*.

## Process Model

The DDC container runs two processes:

- **The DDC application** (`python3 run.py`, user `ddc`), with two components sharing one interpreter:
  - **Web UI**: Flask 3.1.3 in a daemon thread named `Web-UI`, served by Waitress 3.0.2 on `DDC_WEB_PORT` (default 9374). With `DDC_TLS_MODE=self-signed`, werkzeug's threaded TLS server is used instead, because waitress cannot terminate TLS.
  - **Discord Bot**: py-cord 2.6.1 on the main thread.
- **The Docker allowlist proxy** (`python3 -I /opt/ddc-proxy/allowlist_proxy.py`, user `ddcproxy`), started by the entrypoint and restarted by a shell loop if it exits. DDC's Docker calls go through it.

The web thread is started first, then the bot takes over the main thread after a 1-second pause. If the bot exits, the daemon web thread ends with it. If the web server fails, the whole process exits so Docker's restart policy restarts the container.

**Source**: `run.py` (`start_web_server`, `main`), `scripts/entrypoint.sh` (`start_docker_proxy`).

```python
# Simplified from run.py
web_thread = threading.Thread(target=start_web_server, daemon=True, name="Web-UI")
web_thread.start()
time.sleep(1)
run_bot()  # Main thread
```

Waitress configuration (from `run.py`):
```python
threads = int(os.environ.get("DDC_WAITRESS_THREADS", "0")) or max(4, min(8, os.cpu_count() or 4))
threads = max(2, min(16, threads))
serve(app, host="0.0.0.0", port=port, threads=threads, ident="DDC-Web", _quiet=True)
```

If the port is busy, binding is retried 5 times, 3 seconds apart.

gevent is installed, but monkey-patching is opt-in (`DDC_ENABLE_GEVENT=1`) and off in production.

## Key Dependencies

From `requirements.prod.txt`:

| Package | Version | Role |
|---------|---------|------|
| Flask | 3.1.3 | Web framework |
| Waitress | 3.0.2 | Production WSGI server |
| py-cord | 2.6.1 | Discord bot framework |
| docker (docker-py) | 7.1.0 | Docker Engine API client |
| cryptography | >=50.0.0,<52 | Token encryption, TLS certificate |
| cachetools | 5.3.2 | LRU cache for animations |
| gevent | 25.9.1 | Installed; patching only with `DDC_ENABLE_GEVENT=1` |
| Flask-HTTPAuth | >=4.8.1,<5 | HTTP Basic fallback |
| Flask-WTF | >=1.2.1,<3 | CSRF protection |
| croniter | >=6.0.0,<8 | Cron schedules |
| psutil | >=7.0.0,<8 | Memory stats for the performance endpoint |
| Pillow | >=12.1.1,<14 | Mech animation image processing |

APScheduler and flask-limiter are no longer used. Scheduling and rate limiting are DDC's own code.

## Architecture Layers

### Presentation Layer

Two user-facing interfaces share the same service layer:

- **Discord Bot** (`bot.py`, `cogs/`): slash commands, UI components (buttons/views), event handlers, translations from `locales/` (40 languages, English fallback).
- **Web UI** (`app/`): Flask blueprints, factory pattern via `app/web_ui.py` (`create_app()`), Jinja2 templates, REST API endpoints.

### Service Layer

DDC uses a "Service First" architecture. Services live under `services/`:

- **Singleton instances** via `get_*_service()` factory functions.
- **Request/Result dataclasses** (many of them frozen) for service APIs.
- **Events** via `EventManager` (`services/infrastructure/event_manager.py`) for a few notifications (e.g. `donation_completed`).

Key service domains:
- `services/config/` -- Configuration loading, caching, validation, token encryption, backup/restore.
- `services/docker_proxy/` -- The Docker allowlist proxy.
- `services/docker_service/` -- Docker client factory and pooling, container actions.
- `services/docker_status/` -- Status fetching, performance profiling, adaptive timeouts.
- `services/discord/` -- Conditional update cache, embed management.
- `services/mech/` -- Mech evolution system, animation caching.
- `services/infrastructure/` -- Container status cache, event manager, spam protection.
- `services/status/` -- Status cache pass-through to ContainerStatusService.
- `services/donation/` -- Donation bookkeeping (donations are recorded by hand).
- `services/scheduling/` -- Scheduled tasks (own check loop).
- `services/web/` -- Web panel page services.

### Integration Layer

- **Docker Engine**: via docker-py 7.1.0, through the allowlist proxy's Unix socket (`/run/ddc-proxy/docker.sock`). Only the proxy opens `/var/run/docker.sock`. No Docker CLI in the container.
- **Discord API**: via py-cord 2.6.1.
- **File System**: JSON config files in `/app/config/`.

## The Docker Proxy Path

Every Docker API call DDC makes passes through the allowlist proxy:

- **One connection per request**: the proxy forwards each request with `Connection: close` and relays the answer until the daemon closes. Each call is a new connection on a local Unix socket.
- **Concurrency bound**: at most 64 open connections. Beyond that, a connection gets `503` immediately.
- **Timeouts**: a request head must arrive within 30 s. The daemon's answer is awaited up to 120 s, and for stop/restart up to `t` + 60 s (1 hour when no `t` is given), so long stops are not cut off.
- **API version**: docker-py would send `GET /version` on every client it builds. DDC negotiates the version once and reuses it (`services/docker_service/client_factory.py`).

## One Beat for Everything That Asks Docker

*(v3.1)* The status loop (`status_update_loop` in `cogs/background_loops.py`) is the one clock for everything that needs container data:

- **One fetch per beat.** Each fetch feeds the status cache, the player counts, the join check and the [Container Watchdog](Container-Watchdog). The status message edits run right after the fetch (`edit_due_messages` in `cogs/message_updates.py`) and fetch on their own only when something is missing, for example after an action or a failed fetch.
- **The pace** is `DDC_DOCKER_CACHE_DURATION` (default 30 s), or the shortest update interval of a channel with auto-refresh if that is shorter (`status_beat_seconds`). A channel is due when its update interval is reached within half a beat, so a channel set to five minutes is edited every fifth minute, and "Last update" is the moment DDC looked at Docker.
- **Before v3.1** the message edits ran in a loop of their own, ticking once a minute beside the status loop. When they found the data older than a display accepts, they fetched from Docker themselves. The load was about the same, but it came on two paths, the watchdog saw only every second fetch, and "every minute" could become every two minutes.

### The Web Panel's Container List

The web panel keeps its container list fresh with a background worker (`DDC_BACKGROUND_REFRESH_INTERVAL`, default 30 s):

- **One request instead of one per container.** The list answer from Docker carries everything the panel shows; only a container whose image tag has moved on since it was created is looked up on its own. Measured on a host with 37 containers: 2 requests instead of 38 every 30 seconds.
- **Only while somebody uses the panel.** The worker refreshes only while pages are being called up, and stops asking Docker five minutes after the last one. Docker's healthcheck, static files and the login page do not count as a visit. The first page after a pause fetches a fresh list itself.

## Caching Architecture

DDC uses several cache layers, each for a different data access pattern.

### L1: Configuration Cache

**File**: `services/config/config_cache_service.py`

Caches parsed JSON configuration in memory. The cached copy is returned as long as the newest modification time of the config directory and its subdirectories has not changed.

- **Thread safety**: `threading.Lock`
- **Invalidation**: on an mtime change in the config directory tree
- **Token caching**: decrypted tokens are cached by SHA-256 of (encrypted_token + password_hash)

### L2: Docker Status Cache

**Files**: `services/infrastructure/container_status_service.py`, `services/docker_service/status_cache_runtime.py`

1. **ContainerStatusService**: the single TTL cache for raw Docker data and formatted status tuples. TTL = `DDC_DOCKER_CACHE_DURATION` × 2.5, which is **75 seconds** with the default of 30.

2. **DockerStatusCacheRuntime**: a thread-safe snapshot (`threading.RLock`) that the Discord cog publishes to. Other modules read it without importing the cog, and `copy.deepcopy` keeps cross-thread access safe.

### L3: Performance Profile Cache

**File**: `services/docker_status/performance_service.py`

Tracks per-container response times in a sliding window (last 20 measurements) and calculates adaptive timeouts.

- **Timeout range**: 10,000 ms (min) to 45,000 ms (max)
- **Default timeout**: 30,000 ms for unknown containers
- **Classification**: containers with an average response above 8,000 ms are "slow"
- **Timeout formula**: `max(p95 * 2.0, worst * 1.5, 10000)`, capped at 45,000 ms, where `p95` is the 95th-percentile response time (a run of fast polls cannot shrink the timeout below what a slow poll needs). Containers with a success rate below 80 % then get an extra 1.5×, so they can reach 67,500 ms.

Configuration (built in `PerformanceProfileService`, dataclass `PerformanceConfig` in `services/docker_status/models.py`):

| Parameter | Value | Description |
|-----------|-------|-------------|
| `min_timeout` | 10,000ms | Minimum adaptive timeout |
| `max_timeout` | 45,000ms | Maximum adaptive timeout (before the low-success multiplier) |
| `default_timeout` | 30,000ms | Timeout for new containers |
| `slow_threshold` | 8,000ms | Threshold for "slow" classification |
| `history_window` | 20 | Sliding window size |
| `timeout_multiplier` | 2.0 | Multiplier for the 95th-percentile response time |

### L4: Discord Conditional Update Cache

**File**: `services/discord/conditional_update_cache_service.py`

Tracks the last content sent per `channel_id:display_name` key. If the content has not changed, the Discord API call is skipped. Logs statistics every 50 skipped updates. Every 100 operations, if the cache holds more than 50 entries, it keeps the 25 most recent.

### L5: Discord UI Performance Caches

**File**: `cogs/control_ui.py`

Module-level caches for hot-path UI operations:

- `_timestamp_format_cache` -- formatted timestamps
- `_view_cache` -- Discord view objects
- `_box_element_cache` -- box elements (LRU via `OrderedDict`, trimmed above 50 entries)
- `_container_static_data` -- static container data
- `_view_template_cache` -- view templates per container state

All of them are cleared every 5 minutes by `performance_cache_clear_loop` in `cogs/background_loops.py`.

## Docker Client Pool

**File**: `services/docker_service/docker_client_pool.py`

`DockerClientService` manages a pool of `docker.DockerClient` instances with queue-based access:

- **Max clients**: 3 (default).
- **Fast path**: takes a free client from the pool under an async lock and pings it to check it is alive.
- **Slow path**: if all clients are busy, requests are queued. An event-driven processor (`asyncio.Event`) serves them as clients free up, without busy-waiting.
- **Queue timeout**: `max(90s, operation_timeout * 3)`.
- **Client creation**: `build_docker_client` (`client_factory.py`) uses `docker.from_env()`, following `DOCKER_HOST`, which points at the proxy. The old `docker_socket_path` setting is ignored.
- **Stale client cleanup**: every 60 seconds.
- **Statistics tracking**: total requests, timeouts, average wait time, max queue depth.

Request/Result pattern:
```python
DockerClientRequest(operation='stats', container_name='nginx', timeout_seconds=30.0)
DockerClientResult(success=True, client=..., queue_wait_time_ms=0.0, connection_time_ms=12.3)
```

## Web Login Cost

HTTP Basic sends the password with every request, and each check runs PBKDF2-SHA256 with 600,000 iterations. `app/auth.py` therefore caches a **successfully verified** credential for 60 seconds (at most 32 entries, keyed by an HMAC under a per-process random key). The code comment records 85.6 ms per full check against 2.2 ms for an unauthenticated request, measured in the production container. A wrong password never hits the cache and always pays the full cost. A form login keeps a session instead of re-sending the password.

## Animation Cache

**File**: `services/mech/animation_cache_service.py`

The `AnimationCacheService` uses mech animations pre-generated at 100 % speed and stored as WebP files in `cached_animations/`. Speed changes adjust frame durations at runtime instead of re-rendering frames.

- **Speed quantization**: speeds are rounded to 5 % buckets (5, 10, ..., 100).
- **LRU RAM cache**: only the 4 most recently used animations stay in memory (`cachetools.LRUCache(maxsize=4)`).
- **Cache-only in Docker**: the image ships only the pre-built `cached_animations/`, with no source PNG frames.
- **Resolution tiers**: "small" and "big".

## Docker Image Optimization

**File**: `Dockerfile`

A multi-stage build on **Alpine 3.24** (digest-pinned):

### Build Stage

1. Installs build-time dependencies (gcc, musl-dev, libffi-dev, openssl-dev, jpeg-dev, zlib-dev).
2. Creates a virtualenv with all Python packages.
3. Strips pip/setuptools/wheel from the venv.
4. Strips `.so` binaries with `--strip-unneeded`.
5. Removes `.pyc`, `__pycache__`, test directories, `.egg-info`.
6. Extracts the cleaned `site-packages` to `/runtime/site-packages`.

### Production Stage

1. Installs only runtime dependencies: `python3`, `ca-certificates`, `jpeg`, `zlib`, `tzdata`, `su-exec`, `expat`.
2. Copies the cleaned `site-packages` from the builder to `/opt/runtime/site-packages`.
3. Strips the CPython standard library: removes `test`, `ensurepip`, `idlelib`, `tkinter`, `turtledemo`, `lib2to3`, `pydoc_data`, `unittest`, `distutils` and test subdirectories. `xmlrpc` is kept on purpose, because the game-server query library imports it.
4. Strips the Python interpreter binary and `lib-dynload/*.so` files.
5. Removes `wget` (CVE mitigation).
6. Creates two users: `ddc` (UID 1000) runs the app, and `ddcproxy` (UID 2375) runs the Docker proxy. Application code is owned by root and read-only. Only the data directories belong to `ddc`. The entrypoint starts as root to set up users and permissions and start the proxy, then drops to `ddc`.

Environment variables set in the image:
```
DDC_VERSION="3.1.0"            # 3.1.1 on the develop branch
DOCKER_HOST="unix:///run/ddc-proxy/docker.sock"
PYTHONPATH="/app:/opt/runtime/site-packages"
PYTHONDONTWRITEBYTECODE=1
PYTHONUNBUFFERED=1
PYTHONOPTIMIZE=1
TZ="Europe/Berlin"
```

## Configurable Performance Settings

These can be set in the Web UI's Advanced Settings or as Docker environment variables:

| Variable | Default | Description |
|----------|---------|-------------|
| `DDC_DOCKER_CACHE_DURATION` | `30` | Status loop interval in seconds (a channel with a shorter auto-refresh interval makes it faster); the status cache TTL is 2.5× this value |
| `DDC_BACKGROUND_REFRESH_INTERVAL` | `30` | Seconds between background refreshes of the web panel's container list, only while the panel is used |
| `DDC_BACKGROUND_REFRESH_LIMIT` | `50` | Max containers per background refresh |
| `DDC_BACKGROUND_REFRESH_TIMEOUT` | `30` | Timeout for background refresh operations |
| `DDC_WAITRESS_THREADS` | CPUs, 4-8 | Web server thread pool (clamped 2-16); environment variable only |
| `DDC_SCHEDULER_CHECK_INTERVAL` | `60` | Seconds between scheduler checks |

**Source**: `services/web/configuration_page_service.py`, `app/utils/web_helpers.py`, `app/templates/_advanced_settings_modal.html`, `run.py`, `services/scheduling/scheduler_service.py`.

## Background Services

Discord loops (mixins of the Docker control cog in `cogs/background_loops.py` and `cogs/message_updates.py`):

| Loop | Interval | Purpose |
|------|----------|---------|
| `heartbeat_send_loop` | 5 min default, configurable 1-60 min | Pings the configured HTTPS monitoring URL |
| `status_update_loop` | the [one beat](#one-beat-for-everything-that-asks-docker): `DDC_DOCKER_CACHE_DURATION` (30 s), or a shorter channel interval | Removes expired notices, refreshes container statuses, feeds player counts, join notices and the watchdog, then edits the due status messages |
| `inactivity_check_loop` | 30-s tick | Checks for channel inactivity and regenerates messages |
| `performance_cache_clear_loop` | 5 minutes | Clears UI caches to prevent memory growth |
| `start_mech_cache_loop`, `initial_animation_cache_warmup` | once at start | Mech cache start and animation warmup |
| `check_donation_notifications` (`cogs/docker_control.py`) | 30 s | Picks up donations booked in the Web UI |

The recurring loops are wrapped in `survives_one_bad_cycle` (`cogs/loop_safety.py`), so a single failing cycle does not stop a loop.

Other background work:
- **Scheduler**: its own check loop (default every 60 s), in the bot's event loop or its own thread.
- **Web layer**: a Docker cache refresh thread and a mech decay thread (`app/web/background.py`). They can be switched off with `DDC_ENABLE_BACKGROUND_REFRESH=false` / `DDC_ENABLE_MECH_DECAY=false`.

## Monitoring

**Docker resource monitoring:**
```bash
docker stats ddc --no-stream
```

The default compose file limits DDC to 2 CPUs, 512 MB memory and 256 processes.

**Log volume** *(v3.1.1)*: a status cycle in which nothing went wrong writes nothing at INFO. The routine lines of each beat ("Loaded server order", "Fast adaptive fetch completed", "Using cached power data", the per-container "Loaded ACTIVE container" lines and the cache clearing) are DEBUG; "[STATUS_LOOP] Cache updated" and "Direct Cog Periodic message update finished" reach INFO only when the beat had errors or messages not found. Every log is bounded: the container log by the compose file (3 x 10 MB), `logs/discord.log` at 6 x 10 MB, `logs/bot_error.log` at 4 x 5 MB.

**Cache performance logs** (automatic, every 50 skipped updates):
```
UPDATE_STATS: Skipped 150 / Sent 30 (83.3% saved)
```

**Pool statistics** are available programmatically via:
```python
service = get_docker_client_service()
stats = service.get_queue_stats()
# Returns: total_requests, timeouts, average_wait_time, current_queue_size,
#          available_clients, clients_in_use, max_connections, ...
```
