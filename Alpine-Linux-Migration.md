# Alpine Linux Base Image

DDC uses **Alpine Linux 3.23.3** as its container base image, chosen for its minimal footprint, fast security patching, and container-optimized design.

## Why Alpine?

- **Small image size**: Alpine base is ~7MB vs ~120MB for Debian, resulting in a much smaller final image
- **Minimal attack surface**: Only essential runtime packages are installed
- **Rapid security updates**: Alpine's security team patches vulnerabilities quickly
- **Container-optimized**: Alpine is purpose-built for containerization with musl libc

## Multi-Stage Build

The Dockerfile uses a two-stage build to keep the final image lean:

### Builder Stage

Installs build-time dependencies (gcc, musl-dev, libffi-dev, openssl-dev, jpeg-dev, zlib-dev), creates a Python virtual environment, installs all pip packages from `requirements.prod.txt`, then:

- Removes pip/setuptools/wheel from the venv (not needed at runtime)
- Strips all `.so` binaries with `--strip-unneeded`
- Deletes `.pyc` files, `__pycache__` dirs, test suites, and `.egg-info` metadata
- Copies the cleaned site-packages to `/runtime/site-packages`

### Runtime Stage

Starts from a fresh `alpine:3.23.3` with only these packages:

```
python3         # Python interpreter (no dev tools)
ca-certificates # SSL/TLS root certificates
jpeg            # JPEG runtime library (for Pillow)
zlib            # Compression runtime (for Pillow)
tzdata          # Timezone data
su-exec         # Privilege dropping for Unraid/NAS volume permissions
expat           # XML parser library
```

Notable exclusions:
- **No supervisor** -- DDC uses its own entrypoint script
- **No freetype** -- removed because it pulls in vulnerable libpng, and DDC does not use font rendering
- **No docker-cli** -- DDC uses the Docker Python SDK (`docker==7.1.0`) for all container operations via socket
- **No wget** -- the busybox wget applet is explicitly deleted after package installation (CVE-2025-60876, HTTP header injection)

## Python Environment

```dockerfile
ENV PYTHONPATH="/app:/opt/runtime/site-packages"
ENV PYTHONDONTWRITEBYTECODE=1  # No .pyc files (saves ~10MB, reduces I/O)
ENV PYTHONUNBUFFERED=1         # Real-time Docker log output
ENV PYTHONOPTIMIZE=1           # Remove assert statements (level 1, not 2 -- level 2 breaks tools that use docstrings)
```

Third-party packages live in `/opt/runtime/site-packages`, copied from the builder stage. No virtualenv wrapper is used at runtime.

## Binary Stripping

The runtime stage installs `binutils` temporarily to strip:

- `/usr/bin/python3`
- `/usr/lib/libpython3.*`
- All `.so` files in the stdlib `lib-dynload` directory

The `binutils` package is removed immediately after stripping via `apk del .strip-deps`.

## Stdlib Cleanup

These stdlib modules are removed from the runtime image to save space:

`test`, `ensurepip`, `idlelib`, `tkinter`, `turtledemo`, `lib2to3`, `pydoc_data`, `unittest`, `distutils`, `xmlrpc`, `email/test`, `ctypes/test`, `sqlite3/test`

Dynamic modules for `_tkinter`, `_tkinter_impl`, `tkinter`, and `readline` are also deleted.

## User Setup

```dockerfile
RUN addgroup -g 1000 -S ddc && \
    adduser -u 1000 -S ddc -G ddc && \
    (addgroup -g 281 -S docker 2>/dev/null || addgroup -S docker) && \
    adduser ddc docker
```

- Creates system user `ddc` with UID/GID 1000
- Creates a `docker` group (GID 281, matching common Docker socket group) and adds `ddc` to it
- The container starts as root so the entrypoint can fix volume permissions on Unraid/NAS systems, then drops to the `ddc` user via `su-exec`

## Key Dependencies (requirements.prod.txt)

| Package | Version | Purpose |
|---------|---------|---------|
| Flask | 3.1.3 | Web UI framework |
| Werkzeug | >=3.1.6 | WSGI utilities |
| py-cord | 2.6.1 | Discord bot (py-cord fork) |
| waitress | 3.0.2 | Production WSGI server |
| docker | 7.1.0 | Docker Engine SDK |
| cryptography | >=46.0.5 | TLS/encryption |
| aiohttp | >=3.12.14 | Async HTTP |
| gevent | 25.5.1 | Async container lifecycle |
| Pillow | >=12.1.1 | Mech animation images |
| APScheduler | 3.11.2 | Task scheduling |

## Debugging Commands

```bash
# Check Alpine version
docker exec ddc cat /etc/alpine-release

# Check Python version
docker exec ddc python3 --version

# List installed system packages
docker exec ddc apk list --installed

# Verify Python environment
docker exec ddc env | grep PYTHON

# Verify Docker SDK works
docker exec ddc python3 -c "import docker; print(docker.from_env().ping())"

# Check service status and logs
docker logs ddc --tail 50
docker stats ddc --no-stream
```
