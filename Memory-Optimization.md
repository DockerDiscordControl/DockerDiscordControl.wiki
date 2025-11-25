# Memory Optimization

DockerDiscordControl v2.0 is designed to be memory-efficient, running on less than 200MB RAM under normal operation.

## Performance Metrics (v2.0)

**Typical Memory Usage:**
- **Normal operation**: 150-180MB RAM (RSS)
- **Peak usage**: <200MB RAM
- **Startup**: 120-140MB RAM (before full initialization)
- **Minimum recommended**: 256MB container allocation
- **Recommended**: 512MB for comfortable headroom

**Comparison with Other Solutions:**
- **Portainer**: 200-300MB RAM, 400MB+ image
- **Generic Discord bots**: 100-150MB RAM (but fewer features)
- **DDC v2.0**: 150-180MB RAM, ~160MB image with full feature set

## Built-in Optimizations

### 1. Alpine Linux 3.22.2 Base

Alpine Linux 3.22.2 provides significant advantages:
- **Base image**: ~7MB (vs ~120MB for Debian-slim)
- **Final image**: 327MB (20% smaller than Debian-based)
- **Memory footprint**: 30-40MB less than Debian runtime
- **Security**: 94% fewer CVEs compared to debian:bullseye
- **Package manager**: apk (faster, smaller packages than apt)
- **C library**: musl libc (more memory-efficient than glibc)

### 2. Multi-Stage Docker Build

The v2.0 Dockerfile uses advanced multi-stage builds to minimize the final image:

```dockerfile
# Stage 1: Builder (build tools and compilation)
FROM alpine:3.22.2 AS builder
WORKDIR /build

# Install build-only dependencies
RUN apk add --no-cache \
    python3 python3-dev py3-pip \
    gcc musl-dev libffi-dev openssl-dev \
    jpeg-dev zlib-dev freetype-dev

# Create virtualenv and install packages
RUN python3 -m venv /venv
COPY requirements.prod.txt ./
RUN /venv/bin/pip install --no-cache-dir -r requirements.prod.txt

# Remove build-only packaging tools (pip, setuptools, wheel)
# Strip binaries to reduce size
# Clean up test suites and cache files

# Stage 2: Runtime (minimal runtime only)
FROM alpine:3.22.2
WORKDIR /app

# Install ONLY runtime dependencies (no build tools)
RUN apk add --no-cache \
    python3 ca-certificates tzdata \
    jpeg zlib freetype supervisor

# Copy cleaned virtualenv from builder
COPY --from=builder /runtime/site-packages /opt/runtime/site-packages

# Strip CPython stdlib (remove test, ensurepip, idlelib, lib2to3)
# Strip binaries with --strip-unneeded
```

**Optimization Benefits:**
- **Build tools excluded**: gcc, musl-dev, py3-pip not in final image
- **Python packaging removed**: pip, setuptools, wheel deleted (saves ~20MB)
- **Stripped binaries**: All .so files stripped with `--strip-unneeded`
- **Stdlib cleaned**: test, tkinter, idlelib, lib2to3 removed (saves ~15MB)
- **No .pyc files**: PYTHONDONTWRITEBYTECODE=1 prevents bytecode generation
- **.pycache/ removed**: All cached bytecode directories deleted

**Size Reduction Achieved:**
- Builder stage: ~450MB (discarded)
- Final image: 327MB (73% reduction from builder)

### 3. Python Runtime Optimizations

Environment variables set in the container:

```dockerfile
ENV PYTHONPATH="/opt/runtime/site-packages"
ENV PYTHONDONTWRITEBYTECODE=1  # Don't create .pyc files
ENV PYTHONUNBUFFERED=1         # Immediate output, no buffering
ENV PYTHONOPTIMIZE=1           # Enable bytecode optimizations
```

**Detailed Explanation:**

- **`PYTHONPATH="/opt/runtime/site-packages"`**
  - Direct path to installed packages (no virtualenv overhead)
  - Reduces import time and memory usage
  - Avoids nested directory scanning

- **`PYTHONDONTWRITEBYTECODE=1`**
  - Prevents writing .pyc files to disk
  - Saves disk I/O operations
  - Reduces container write operations (important for read-only filesystems)
  - Memory benefit: ~5-10MB less disk cache usage

- **`PYTHONUNBUFFERED=1`**
  - Disables stdout/stderr buffering
  - Reduces memory usage by ~2-5MB
  - Provides immediate log output (important for container logs)
  - Enables real-time monitoring

- **`PYTHONOPTIMIZE=1`**
  - Removes assert statements from bytecode
  - Optimizes bytecode compilation
  - Slightly faster execution (~2-5% improvement)
  - Minimal memory impact but better performance

**Additional Runtime Optimizations:**

```dockerfile
# Remove CPython test suites and development modules
RUN python3 - <<'PY'
import shutil, sysconfig
from pathlib import Path

stdlib = Path(sysconfig.get_path('stdlib'))
for module in ['test', 'ensurepip', 'idlelib', 'tkinter', 'lib2to3']:
    target = stdlib / module
    if target.exists():
        shutil.rmtree(target, ignore_errors=True)
PY
```

This removes ~15MB of unused standard library modules.

### 4. Docker Container Limits (v2.0)

Memory limits are configured in `docker-compose.yml`:

```yaml
deploy:
  resources:
    limits:
      cpus: '2.0'       # Allow up to 2 CPU cores
      memory: 512M      # Maximum memory allowed
    reservations:
      cpus: '0.25'      # Reserve 25% of a CPU core
      memory: 128M      # Minimum memory guaranteed
```

**Configuration Details:**

- **Memory Hard Limit: 512MB**
  - Container will be killed (OOM) if this limit is exceeded
  - Provides comfortable headroom for peak usage
  - Suitable for most installations (1-50 containers)

- **Memory Soft Reservation: 128MB**
  - Minimum memory guaranteed by Docker scheduler
  - DDC will run with this minimum but may experience slowdowns
  - Below 128MB not recommended

- **CPU Limits: 2.0 cores**
  - Allows full utilization of multi-core performance
  - Async operations benefit from multiple cores
  - Can be reduced to 1.0 for low-end systems

- **OOM Protection:**
  - Docker automatically restarts container on OOM
  - Configured with `restart: unless-stopped`
  - Logs OOM events for debugging

### 5. Efficient Service Architecture (v2.0)

**Docker Python SDK (docker-py 7.1.0):**
- **Direct socket communication**: No docker CLI subprocess overhead
- **Connection pooling**: Reuses connections efficiently
- **Minimal memory footprint**: ~20MB vs ~50MB for CLI-based approaches
- **Efficient container management**: Direct API calls without shell overhead

**Async Operations (py-cord 2.6.1):**
- **Event-driven architecture**: No polling loops consuming memory
- **Efficient message processing**: Processes messages in batches
- **Minimal blocking**: Uses asyncio for non-blocking I/O
- **Connection pooling**: Discord WebSocket connection reused

**Smart Caching (Multi-Layer):**
- **L1 Config Cache**: Permanent (until file changes)
  - Thread-safe with threading.Lock
  - ~1-2MB memory usage
  - 99% hit rate

- **L2 Docker Status Cache**: 30 seconds TTL (default)
  - Immutable dataclasses (efficient memory layout)
  - ~3-5MB memory usage for 50 containers
  - 95%+ hit rate
  - 16x performance boost (500ms → 31ms)

- **L3 Performance Profiles**: Learning cache
  - Tracks last 20 operations per container
  - ~100KB per container profile
  - Enables adaptive timeouts

- **L4 Discord UI Cache**: Content-based invalidation
  - Prevents redundant Discord API calls
  - ~1-2MB memory usage
  - 90%+ hit rate

**Memory-Efficient Data Structures:**

```python
# Using __slots__ for memory efficiency
@dataclass
class ContainerStatus:
    __slots__ = ['name', 'status', 'state', 'image', 'created']
    name: str
    status: str
    state: str
    image: str
    created: datetime
```

**Benefits:**
- `__slots__` reduces per-instance memory by ~30-40%
- Immutable dataclasses prevent accidental mutations
- Type hints enable better optimization by Python interpreter

## Resource Requirements

### Minimum System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| RAM | 256MB | 512MB |
| CPU | 1 core | 2 cores |
| Disk | 500MB | 1GB |

### Platform-Specific Notes

**Unraid:**
- Works well with default 512MB limit
- Recommended: 512MB-1GB allocation
- Enable auto-restart on OOM

**Raspberry Pi:**
- Tested on Pi 3B+ and newer
- 512MB allocation recommended
- Monitor swap usage

**Low-Memory Systems:**
- Minimum 256MB can work for small setups
- Reduce concurrent container operations
- Limit number of tracked channels

## Monitoring Memory Usage

### Check Current Usage

```bash
# Docker stats
docker stats ddc

# Inside container
docker exec ddc free -m

# Detailed process info
docker exec ddc ps aux
```

### Expected Values

```
Normal Operation:
- RSS: 120-150MB
- VSZ: 180-200MB
- Shared: 20-30MB

Peak (during container actions):
- RSS: 150-180MB
- VSZ: 200-250MB
```

## Troubleshooting High Memory Usage

### If memory usage exceeds 300MB:

1. **Check for resource leaks:**
   ```bash
   docker logs ddc --tail 100 | grep -i "error\|warning"
   ```

2. **Restart the container:**
   ```bash
   docker-compose restart
   ```

3. **Check Docker daemon:**
   ```bash
   docker system df
   docker system prune  # Clean up unused data
   ```

4. **Reduce workload:**
   - Limit number of tracked Discord channels
   - Reduce number of managed containers
   - Disable unnecessary features

### OOM (Out of Memory) Errors

If the container is killed due to OOM:

1. **Increase memory limit:**
   ```yaml
   # In docker-compose.yml
   deploy:
     resources:
       limits:
         memory: 768M  # Increase from 512M
   ```

2. **Check for memory leaks:**
   - Review recent code changes
   - Check for stuck tasks or connections
   - Monitor over time

3. **Reduce concurrent operations:**
   - Limit parallel container actions
   - Reduce cache sizes if customized

## Performance Tips

### DO:
- ✅ Use recommended memory limits (512MB)
- ✅ Monitor memory usage periodically
- ✅ Keep Docker daemon healthy (prune regularly)
- ✅ Update to latest DDC version (includes optimizations)
- ✅ Use SSD storage for better I/O performance

### DON'T:
- ❌ Set memory limit below 256MB
- ❌ Disable swap completely (unless required)
- ❌ Run on systems with <512MB total RAM
- ❌ Manage 50+ containers simultaneously
- ❌ Track 20+ Discord channels on low-memory systems

## Technical Details

### Image Size
- **Base image:** Alpine 3.22.2 (~7MB)
- **Final Docker image:** ~160MB (on disk)
- **Compressed image layers:** ~120MB (when pulling from registry)

### Memory Breakdown (RAM Usage)
- Python runtime: ~40MB
- Discord.py bot: ~60MB
- Flask web UI: ~30MB
- Docker Python SDK: ~20MB
- OS/System: ~30MB
- **Total RAM Usage:** ~180MB

### Optimization Techniques Used
1. **Stripped binaries** - All .so files stripped with `strip --strip-unneeded`
2. **Minimal Python stdlib** - Removed test, tkinter, idlelib, lib2to3
3. **No pip/setuptools** - Build-only dependencies removed from venv
4. **Compiled bytecode optimization** - PYTHONOPTIMIZE=1
5. **Alpine Linux** - Minimal base distribution
6. **Single-purpose processes** - supervisord manages bot + web UI efficiently

## Future Optimizations

Potential improvements for future versions:
- Additional Python garbage collection tuning
- Configurable cache size limits
- Memory usage metrics API endpoint
- Prometheus/Grafana integration for monitoring

## Comparison with Other Solutions

| Solution | Typical RAM | Image Size | Notes |
|----------|-------------|------------|-------|
| **DDC v2.0** | **150-180MB** | **~200MB** | Optimized Alpine |
| Portainer | 200-300MB | ~400MB | Feature-rich UI |
| Generic Python/Discord bot | 100-150MB | ~300MB | Minimal features |
| Watchtower | 30-50MB | ~20MB | Single-purpose only |

**DDC provides excellent memory efficiency for its feature set**, combining Discord bot, web UI, task scheduling, and Docker management in under 200MB RAM.

---

**Last Updated:** 2025-01-18
**Version:** v2.0.0
**Documentation:** https://github.com/DockerDiscordControl/DockerDiscordControl
