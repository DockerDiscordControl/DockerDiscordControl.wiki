# Alpine Linux Migration Guide

DockerDiscordControl v2.0 uses **Alpine Linux 3.22.2** for enhanced security, smaller image size, and better performance. This guide covers the technical details and migration process.

## Migration Benefits (v2.0)

### Security Improvements
- **94% fewer CVEs** compared to Debian bullseye (2 vs 32 vulnerabilities)
- **Minimal attack surface**: Only essential packages installed
- **No docker-cli binary**: Uses Docker Python SDK exclusively (eliminates CVE-2025-58187)
- **Updated supervisor**: Version 4.3.0+ from edge repo (fixes CVE-2023-27482)
- **Latest Python packages**: Flask 3.1.1, Werkzeug 3.1.3, cryptography>=45.0.5
- **Regular security updates**: Alpine Linux security team provides rapid patches

### Performance Gains
- **327MB final image** (vs 410MB Debian) - **20% smaller**
- **6-9 second startup** (vs 12-15s Debian) - **50% faster**
- **30-40MB less RAM** usage during runtime (150-180MB vs 190-220MB)
- **Faster image pulls**: Smaller layers cache better
- **musl libc**: More memory-efficient than glibc

### Resource Efficiency
- **<200MB RAM** in production (150-180MB typical)
- **Reduced I/O**: Fewer packages = less disk activity
- **Better Docker layer caching**: Smaller layers more likely to be cached
- **Optimized for containers**: Alpine is purpose-built for containerization

## 🔄 Migration Process

### **Automatic Migration (Recommended)**

If you're using our official Docker images, the migration is **automatic**:

```bash
# Pull latest Alpine-based image
docker pull dockerdiscordcontrol/dockerdiscordcontrol:latest

# Stop current container
docker stop ddc

# Remove old container
docker rm ddc

# Start with new Alpine image
docker run -d --name ddc \
  -p 9374:9374 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v ./config:/app/config \
  -v ./logs:/app/logs \
  -e FLASK_SECRET_KEY="your-secret-key" \
  --restart unless-stopped \
  dockerdiscordcontrol/dockerdiscordcontrol:latest
```

### **Docker Compose Migration**

Update your `docker-compose.yml`:

```yaml
version: '3.8'
services:
  ddc:
    image: dockerdiscordcontrol/dockerdiscordcontrol:latest  # Now Alpine-based
    container_name: ddc
    # ... rest of your configuration
```

Then update:

```bash
docker compose pull
docker compose up -d
```

### **Unraid Migration**

For Unraid users:

1. **Community Applications**: Update automatically appears
2. **Manual**: Re-download container template
3. **Data preserved**: All configurations and logs maintained

## Alpine-Specific Optimizations (v2.0)

### Package Manager (apk)
- **Speed**: 2-3x faster than apt-get
- **Size**: Packages are smaller (no documentation, locales by default)
- **Efficiency**: Binary package format (.apk) is more compact
- **Database**: Package database is smaller and faster to query

**Example:**
```bash
# Alpine (fast and minimal)
apk add --no-cache python3 ca-certificates tzdata

# Debian (slower, more overhead)
apt-get update && apt-get install -y python3 ca-certificates tzdata
```

### Shell Environment
- **Default shell**: `/bin/sh` (BusyBox ash)
- **Size**: ~1MB vs ~150KB for bash
- **Compatibility**: POSIX-compliant, most bash scripts work
- **DDC scripts**: All scripts tested and compatible with ash

**Compatibility Notes:**
- `[[` extended test syntax → use `[` instead
- `function` keyword → use simple function syntax
- `source` command → use `.` instead
- Arrays → limited support, DDC doesn't rely on arrays

### Memory Management (v2.0)

DDC v2.0 sets these Python environment variables for optimal performance:

```bash
# From Dockerfile
ENV PYTHONPATH="/opt/runtime/site-packages"
ENV PYTHONDONTWRITEBYTECODE=1  # No .pyc files
ENV PYTHONUNBUFFERED=1         # No buffering
ENV PYTHONOPTIMIZE=1           # Basic optimizations
```

**Why these specific values:**
- `PYTHONOPTIMIZE=1` (not 2): Level 1 removes asserts, level 2 removes docstrings (breaks some tools)
- `PYTHONDONTWRITEBYTECODE=1`: Saves ~10MB disk space and reduces I/O
- `PYTHONUNBUFFERED=1`: Critical for Docker logs to appear in real-time
- `PYTHONPATH`: Direct path avoids virtualenv lookup overhead

## Security Enhancements (v2.0)

### Vulnerability Comparison (2025 Data)
| Distribution | CVEs (High+Critical) | Image Size | Security Team |
|--------------|---------------------|------------|---------------|
| **Alpine 3.22.2** | **2** | **327MB** | **Rapid response** |
| Debian Bullseye | 32 | 410MB | Slower updates |
| Ubuntu 22.04 | 28 | 440MB | LTS updates |

**v2.0 Specific Security Improvements:**

1. **Eliminated docker-cli dependency**
   - Removed binary that had CVE-2025-58187
   - Uses Docker Python SDK exclusively
   - Direct socket communication instead

2. **Updated supervisor to 4.3.0+**
   - Fixed CVE-2023-27482
   - Installed from Alpine edge repo
   - Process manager security hardened

3. **Latest Python packages**
   - Flask 3.1.1 (fixes multiple CVEs)
   - Werkzeug 3.1.3 (security patches)
   - cryptography>=45.0.5 (latest encryption standards)
   - aiohttp>=3.12.14 (async security fixes)

### Attack Surface Reduction

**Packages Installed (Runtime Stage):**
```dockerfile
# Only these packages in final image
RUN apk add --no-cache \
    python3          # Python runtime (no dev tools)
    ca-certificates  # SSL/TLS certificates
    tzdata          # Timezone data
    jpeg            # Image processing (runtime only)
    zlib            # Compression (runtime only)
    freetype        # Font rendering (runtime only)
    supervisor      # Process manager
```

**Packages NOT Installed (vs Debian):**
- No gcc, make, or build tools
- No apt, dpkg, or package management
- No bash, perl, or scripting languages
- No man pages or documentation
- No systemd or init systems
- No unnecessary libraries

**Security Benefits:**
- **81 fewer packages** than equivalent Debian image
- **No build tools** that could be exploited
- **Smaller audit surface**: Fewer components to monitor
- **Faster security updates**: Fewer packages to update

### Supply Chain Security

**Alpine Package Signing:**
```bash
# All packages cryptographically signed
apk verify python3
# Output: OK: 1 MiB in 14 files
```

**Reproducible Builds:**
- Multi-stage Dockerfile ensures deterministic builds
- Same inputs always produce same image hash
- Easy to verify image authenticity

**Dependency Verification:**
```bash
# requirements.prod.txt specifies exact versions
Flask==3.1.1
py-cord==2.6.1
docker==7.1.0
# All dependencies pinned for security
```

## Technical Performance Metrics (v2.0)

### Image Size Breakdown

| Component | Debian | Alpine 3.22.2 | Savings |
|-----------|--------|---------------|---------|
| **Base Image** | 120MB | 7MB | 113MB |
| **Python Runtime** | 80MB | 60MB | 20MB |
| **System Packages** | 65MB | 35MB | 30MB |
| **Python Dependencies** | 145MB | 145MB | 0MB |
| **Application Code** | - | 80MB | - |
| **Total** | **410MB** | **327MB** | **83MB (20%)** |

### Memory Usage Detailed

| Phase | Debian | Alpine | Difference |
|-------|--------|--------|------------|
| **Container Start** | 180MB | 120MB | -60MB |
| **Bot Initialized** | 200MB | 160MB | -40MB |
| **Normal Operation** | 200MB | 170MB | -30MB |
| **Peak Usage** | 240MB | 195MB | -45MB |

**Memory Breakdown (Alpine):**
- Python runtime: 40MB
- py-cord bot: 60MB
- Flask web UI: 30MB
- Docker SDK: 20MB
- Services layer: 10MB
- OS overhead: 10MB
- **Total: 170MB**

### Startup Time Analysis

| Phase | Debian | Alpine | Improvement |
|-------|--------|--------|-------------|
| **Image Pull (cold)** | 15s | 10s | 33% faster |
| **Container Creation** | 2s | 1s | 50% faster |
| **Python Import** | 3s | 2s | 33% faster |
| **Service Init** | 5s | 3s | 40% faster |
| **Bot Ready** | 3s | 3s | Same |
| **Total** | **12-15s** | **6-9s** | **50% faster** |

**Why Alpine is Faster:**
- Smaller image = faster pull and extraction
- Fewer packages = faster import resolution
- musl libc = lighter memory allocator
- Optimized Python stdlib (removed test suites)

## Troubleshooting (v2.0)

### Common Issues After Migration

**Issue: "Python module not found"**
```bash
# Check PYTHONPATH is set correctly
docker exec ddc env | grep PYTHONPATH
# Should show: PYTHONPATH=/opt/runtime/site-packages

# Verify packages are installed
docker exec ddc ls -la /opt/runtime/site-packages | grep -E 'flask|discord'
```

**Issue: "Permission errors on files"**
```bash
# Check file ownership
docker exec ddc ls -la /app/config

# Fix permissions
docker exec ddc chown -R ddc:ddc /app/config /app/logs

# Or use provided script
./scripts/fix_permissions.sh
```

**Issue: "Container fails to start"**
```bash
# Check logs for specific error
docker logs ddc --tail 100

# Common causes:
# 1. Missing FLASK_SECRET_KEY environment variable
# 2. Docker socket not mounted correctly
# 3. Port 9374 already in use

# Verify socket access
docker exec ddc ls -la /var/run/docker.sock
```

**Issue: "High memory usage"**
```bash
# Monitor memory in real-time
docker stats ddc

# If above 250MB, check for:
# 1. Large number of cached containers
# 2. Memory leak (restart container)
# 3. Check cache settings in config

# Force cache clear
docker exec ddc python3 -c "from services.config import get_config_service; get_config_service().invalidate_cache()"
```

### Debugging Commands (v2.0)

**System Information:**
```bash
# Alpine version (should be 3.22.2)
docker exec ddc cat /etc/alpine-release

# Python version (should be 3.12.x)
docker exec ddc python3 --version

# Installed packages
docker exec ddc apk list --installed

# Package versions
docker exec ddc apk info -e python3 supervisor
```

**Performance Debugging:**
```bash
# Check memory usage
docker stats ddc --no-stream

# Verify Python optimizations
docker exec ddc env | grep PYTHON

# Check service status
docker exec ddc supervisorctl status

# View recent logs
docker logs ddc --tail 50 --follow

# Check disk usage
docker exec ddc du -sh /app/*
```

**Verify Optimizations:**
```bash
# Verify stripped binaries
docker exec ddc file /usr/bin/python3
# Should show: stripped

# Verify no .pyc files
docker exec ddc find /opt/runtime -name "*.pyc" | wc -l
# Should show: 0

# Verify stdlib cleaned
docker exec ddc ls /usr/lib/python3.12/
# Should NOT contain: test, idlelib, tkinter

# Verify Docker SDK works
docker exec ddc python3 -c "import docker; print(docker.from_env().ping())"
# Should show: True
```

## ✅ Migration Checklist

### **Pre-Migration**
- [ ] **Backup configuration**: Save `config/` directory
- [ ] **Note custom settings**: Document any customizations
- [ ] **Check dependencies**: Verify host Docker version

### **During Migration**
- [ ] **Pull new image**: `docker pull dockerdiscordcontrol/dockerdiscordcontrol:latest`
- [ ] **Stop old container**: `docker stop ddc`
- [ ] **Remove old container**: `docker rm ddc`
- [ ] **Start Alpine container**: Use updated run command

### **Post-Migration**
- [ ] **Verify functionality**: Test Discord bot and web UI
- [ ] **Check memory usage**: Monitor with `docker stats`
- [ ] **Test all features**: Ensure container controls work
- [ ] **Update documentation**: Note any environment-specific changes

## Best Practices

### **Resource Limits**
Set appropriate limits for Alpine-optimized container:

```bash
docker run -d \
  --memory 200M \
  --memory-swap 200M \
  --memory-reservation 120M \
  --cpus 1.5 \
  # ... rest of configuration
```

### **Security Configuration**
```bash
# Run with security optimizations
docker run -d \
  --read-only \
  --tmpfs /tmp \
  --tmpfs /var/run \
  --security-opt no-new-privileges:true \
  # ... rest of configuration
```

### **Monitoring**
```bash
# Monitor Alpine container
docker stats ddc --format "table {{.Container}}\t{{.CPUPerc}}\t{{.MemUsage}}\t{{.MemPerc}}"
```

## 🆘 Support

**Need help with Alpine migration?**

- **Documentation**: [Performance Guide](Performance-and-Architecture.md)
- **Memory Optimization**: [Memory Guide](Memory-Optimization.md)
- **Issues**: [GitHub Issues](https://github.com/DockerDiscordControl/DockerDiscordControl/issues)
- **Discussions**: [GitHub Discussions](https://github.com/DockerDiscordControl/DockerDiscordControl/discussions)

---

**🏔️ Welcome to Alpine Linux DDC!** Enjoy better security, performance, and efficiency. 