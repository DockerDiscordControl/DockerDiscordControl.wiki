# Memory Optimization

DDC is designed to be memory-efficient, suitable for resource-constrained environments like NAS devices.

## Built-in Optimizations

### 1. Alpine Linux Base

The Docker image uses Alpine Linux 3.23.3:
- Small base image footprint compared to Debian-based alternatives
- musl libc (lighter than glibc)
- apk package manager (smaller packages than apt)

### 2. Multi-Stage Docker Build

The Dockerfile uses a two-stage build to minimize the final image.

**Builder stage** installs compilation tools (`gcc`, `musl-dev`, `libffi-dev`, etc.) and Python packages into a virtualenv, then:
- Removes pip, setuptools, and wheel from the virtualenv
- Strips all `.so` binaries with `strip --strip-unneeded`
- Deletes `.pyc` files, `__pycache__` dirs, test suites, and `.egg-info` dirs
- Extracts the cleaned `site-packages` tree to `/runtime/site-packages`

**Runtime stage** installs only runtime dependencies (`python3`, `ca-certificates`, `jpeg`, `zlib`, `tzdata`, `su-exec`, `expat`) and then:
- Copies the cleaned site-packages from the builder
- Removes CPython stdlib modules not needed at runtime: `test`, `ensurepip`, `idlelib`, `tkinter`, `turtledemo`, `lib2to3`, `pydoc_data`, `unittest`, `distutils`, `xmlrpc`, plus test subdirectories of `email`, `ctypes`, and `sqlite3`
- Strips the Python binary and stdlib `.so` files
- Removes `wget` (CVE mitigation)

Build tools (gcc, musl-dev, py3-pip) are not present in the final image.

### 3. Python Runtime Optimizations

Environment variables set in the container:

```
PYTHONPATH="/app:/opt/runtime/site-packages"
PYTHONDONTWRITEBYTECODE=1
PYTHONUNBUFFERED=1
PYTHONOPTIMIZE=1
```

- **`PYTHONPATH`** points directly at installed packages (no virtualenv activation overhead)
- **`PYTHONDONTWRITEBYTECODE=1`** prevents writing `.pyc` files to disk
- **`PYTHONUNBUFFERED=1`** disables stdout/stderr buffering for immediate log output
- **`PYTHONOPTIMIZE=1`** removes assert statements and enables bytecode optimizations

### 4. GC and Allocator Tuning

`app/bootstrap/performance.py` applies runtime tweaks at startup:

- **GC thresholds** adjusted to `(700, 10, 10)` (from the CPython default of `(700, 10, 10)` -- the code allows overriding via parameter)
- **`gc.freeze()`** called to reduce long-term arena growth (can be disabled by setting `DDC_DISABLE_GC_FREEZE=true`)
- **`MALLOC_TRIM_THRESHOLD_=131072`** set to encourage the allocator to release memory back to the OS when idle

### 5. Docker Container Resource Limits

Memory and CPU limits are configured in `docker-compose.yml`:

```yaml
deploy:
  resources:
    limits:
      cpus: '2.0'
      memory: 512M
    reservations:
      cpus: '0.25'
      memory: 128M
```

- **Memory hard limit**: 512MB (container is OOM-killed if exceeded)
- **Memory reservation**: 128MB (minimum guaranteed by Docker scheduler)
- **CPU limit**: 2.0 cores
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

Maximum log storage: 30MB (3 files at 10MB each).

### 7. Caching

**Animation cache**: Uses `cachetools.LRUCache(maxsize=4)` in the animation cache service to strictly limit the number of cached mech animations held in memory.

**Docker status cache**: A custom dictionary-based cache with a configurable TTL (default 30 seconds, override via `DDC_DOCKER_CACHE_DURATION` env var). This avoids repeated Docker API calls for container status.

**Performance profiles**: The `PerformanceProfileService` tracks the last 20 response time measurements per container, enabling adaptive timeout calculations.

### 8. Memory-Efficient Data Structures

The `ScheduledTask` class in `services/scheduling/scheduler.py` uses `__slots__` to reduce per-instance memory overhead:

```python
class ScheduledTask:
    __slots__ = [
        'task_id', 'container_name', 'action', 'cycle', 'status', 'is_active',
        'cron_string', 'time_str', ...
    ]
```

### 9. Process Architecture

The container runs a single Python process (`python3 run.py`) launched via `entrypoint.sh`. The entrypoint handles volume permissions and privilege dropping (via `su-exec`) before starting the application. There is no process supervisor -- the bot and web UI run within the same Python process.

### 10. Docker Python SDK

DDC uses `docker==7.1.0` (Docker Python SDK) for container management via direct socket communication, avoiding the overhead of shelling out to the `docker` CLI.

## Resource Limits

### Recommended Allocation

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM       | 256MB   | 512MB       |
| CPU       | 1 core  | 2 cores     |
| Disk      | 500MB   | 1GB         |

These values match what is configured in `docker-compose.yml`. The 512MB limit provides headroom above normal operation.

## Monitoring Memory Usage

```bash
# Docker stats
docker stats ddc

# Inside container
docker exec ddc ps aux
```

## Troubleshooting High Memory Usage

1. **Check logs for errors:**
   ```bash
   docker logs ddc --tail 100 | grep -i "error\|warning"
   ```

2. **Restart the container:**
   ```bash
   docker-compose restart
   ```

3. **Clean up Docker resources:**
   ```bash
   docker system df
   docker system prune
   ```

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
- Use the recommended 512MB memory limit
- Monitor memory usage periodically
- Keep Docker daemon healthy (prune regularly)
- Update to the latest DDC version

**Avoid:**
- Setting memory limit below 256MB
- Disabling swap completely (unless required)
- Managing very large numbers of containers on low-memory systems
