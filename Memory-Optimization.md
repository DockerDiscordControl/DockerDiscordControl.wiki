# Memory Optimization

DDC is designed to be memory-efficient and to run in resource-constrained environments like NAS devices.

## Built-in Optimizations

### 1. Alpine Linux Base

The Docker image uses Alpine Linux 3.24 (`alpine:3.24`, pinned by digest):
- Small base image footprint compared to Debian-based alternatives
- musl libc
- apk package manager

### 2. Multi-Stage Docker Build

The Dockerfile uses a two-stage build to minimize the final image.

**Builder stage** installs compilation tools (`gcc`, `musl-dev`, `libffi-dev`, `openssl-dev`, `jpeg-dev`, `zlib-dev`, `python3-dev`, `py3-pip`) and the packages of `requirements.prod.txt` into a virtualenv, then:
- Removes pip, setuptools and wheel from the virtualenv
- Strips all `.so` binaries with `strip --strip-unneeded`
- Deletes `.pyc` files, `__pycache__` dirs, test suites and `.egg-info` dirs
- Extracts the cleaned `site-packages` tree to `/runtime/site-packages`

**Runtime stage** installs only runtime dependencies (`python3`, `ca-certificates`, `jpeg`, `zlib`, `tzdata`, `su-exec`, `expat`) and then:
- Copies the cleaned site-packages from the builder to `/opt/runtime/site-packages`
- Removes CPython stdlib modules not needed at runtime: `test`, `ensurepip`, `idlelib`, `tkinter`, `turtledemo`, `lib2to3`, `pydoc_data`, `unittest`, `distutils`, plus the test subdirectories of `email`, `ctypes` and `sqlite3`. `xmlrpc` is **kept**, because the game-server query library (opengsq) imports it at load time
- Removes `_tkinter` and `readline` from `lib-dynload`, and all stdlib `__pycache__`/`.pyc`
- Strips the Python binary, `libpython3.*` and the stdlib `.so` files
- Removes `wget` (CVE mitigation)

Build tools (gcc, musl-dev, py3-pip) are not present in the final image. Only the packages of `requirements.prod.txt` are installed; unused ones (APScheduler, PyYAML, python-json-logger, flask-limiter, limits) were removed from it on 2026-09-26.

### 3. Python Runtime Optimizations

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

- **`PYTHONPATH`** points directly at the installed packages (no virtualenv activation)
- **`PYTHONDONTWRITEBYTECODE=1`** prevents writing `.pyc` files to disk
- **`PYTHONUNBUFFERED=1`** disables stdout/stderr buffering for immediate log output
- **`PYTHONOPTIMIZE=1`** removes assert statements
- **`DOCKER_HOST`** sends every Docker call to DDC's allowlist proxy (see Process Architecture)

### 4. GC Tuning

`app/bootstrap/performance.py` applies runtime tweaks when the bot starts:

- **GC thresholds** set to `(700, 10, 10)` (the code allows overriding via parameter)
- **`gc.freeze()`** is called (can be disabled with `DDC_DISABLE_GC_FREEZE=true`)

An earlier `MALLOC_TRIM_THRESHOLD_` setting was removed: musl's allocator ignores it.

### 5. Docker Container Resource Limits

Memory, CPU and process limits are configured in `docker-compose.yml`:

```yaml
deploy:
  resources:
    limits:
      cpus: '2.0'
      memory: 512M
      pids: 256
    reservations:
      cpus: '0.25'
      memory: 128M
```

- **Memory hard limit**: 512MB (the container is OOM-killed if it is exceeded)
- **Memory reservation**: 128MB
- **CPU limit**: 2.0 cores
- **Process limit**: 256 PIDs
- **Restart policy**: `restart: unless-stopped`

### 6. Log Rotation

Docker log rotation is configured to prevent unbounded disk growth:

```yaml
logging:
  driver: json-file
  options:
    max-size: "10m"
    max-file: "3"
```

Maximum log storage: 30MB (3 files at 10MB each). `scripts/rebuild.sh` passes the same limits (`--log-opt max-size=10m --log-opt max-file=3`). A container started without them keeps its log forever, unless the Docker daemon (or Unraid's own log rotation) limits it.

DDC's own log files in `logs/` rotate as well:

| File | Rotates at | Files kept |
|------|-----------|-----------|
| `discord.log` | 10 MB | 6 (60 MB at most) |
| `bot_error.log` | 5 MB | 4 (20 MB at most) |
| `user_actions.log` | 5 MB | 4 |
| `user_actions.json` | last 10,000 actions | 1 |

*(v3.1.1)* A status cycle in which nothing went wrong writes nothing at INFO any more, so the same space holds weeks of real events instead of days of routine lines.

### 7. Caching

**Animation cache**: `cachetools.LRUCache(maxsize=4)` keeps at most four mech animations in memory. Speed-adjusted animation files on disk are capped by `DDC_ANIM_DISK_LIMIT_MB` (default 200 MB, `0` disables the cap); the least recently used files are evicted.

**Docker status cache**: a dictionary-based cache whose TTL is **2.5 × `DDC_DOCKER_CACHE_DURATION`** (default 30, so 75 seconds). The setting is read from the Web UI's Advanced Settings first, then from the environment. This avoids repeated Docker API calls for container status.

**Performance profiles**: the `PerformanceProfileService` keeps the last 20 response time measurements per container for adaptive timeouts.

### 8. Memory-Efficient Data Structures

The `ScheduledTask` class in `services/scheduling/scheduled_task.py` uses `__slots__` to reduce per-instance memory overhead:

```python
class ScheduledTask:
    __slots__ = [
        'task_id', 'container_name', 'action', 'cycle', 'status', 'is_active',
        'cron_string', 'time_str', ...
    ]
```

### 9. Process Architecture

`entrypoint.sh` starts as root, fixes volume ownership, and then runs two things:

1. **The Docker allowlist proxy** (`python3 -I /opt/ddc-proxy/allowlist_proxy.py`), as the separate user `ddcproxy`, in a restart loop. It is the only process that opens `/var/run/docker.sock`.
2. **DDC itself** (`python3 run.py`), after dropping to the user `ddc` via `su-exec`. The Discord bot runs in the main thread and the web UI in a daemon thread of the same process.

There is no process supervisor. The web server's thread pool scales with the host's CPUs (4-8 threads); `DDC_WAITRESS_THREADS` overrides it (clamped to 2-16).

### 10. Docker Python SDK

DDC uses `docker==7.1.0` (Docker Python SDK) for container management instead of shelling out to the `docker` CLI. Since v3.0 the SDK talks to the allowlist proxy's socket (`DOCKER_HOST`), not to the Docker socket directly.

## Resource Limits

### Recommended Allocation

| Component | Configured in `docker-compose.yml` |
|-----------|-----------|
| RAM       | 128MB reserved, 512MB limit |
| CPU       | 0.25 cores reserved, 2 cores limit |
| PIDs      | 256 limit |

There is no measured minimum in the repository. Values below the shipped 512MB limit are untested.

## Monitoring Memory Usage

```bash
# Docker stats
docker stats ddc

# Processes inside the container (DDC and the proxy)
docker exec -u ddc ddc ps aux
```

The Web UI's performance endpoint (`/performance_stats`, login required) also reports system memory and the DDC process's RSS, VMS and thread count.

## Troubleshooting High Memory Usage

1. **Check logs for errors:**
   ```bash
   docker logs ddc --tail 100 | grep -i "error\|warning"
   ```

2. **Restart the container:**
   ```bash
   docker-compose restart
   ```

3. **Check Docker's disk use:**
   ```bash
   docker system df
   ```
   Be careful with `docker system prune`: it also removes every **stopped** container, a game server stopped by a task or by the idle stop included.

4. **Reduce workload:**
   - Limit number of tracked Discord channels
   - Reduce number of managed containers

### OOM Errors

If the container is killed due to OOM:

1. **Increase memory limit** in `docker-compose.yml`:
   ```yaml
   deploy:
     resources:
       limits:
         memory: 768M
   ```

2. **Check for stuck tasks or connections** in the logs.

3. **Reduce concurrent container operations.**

## Performance Tips

**Do:**
- Keep the shipped 512MB memory limit
- Monitor memory usage periodically
- Update to the latest DDC version

**Avoid:**
- Managing very large numbers of containers on low-memory systems
