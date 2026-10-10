# Alpine Linux Base Image

DDC uses **Alpine Linux 3.24** as its container base image, pinned by digest
(`alpine:3.24@sha256:28bd5fe8...`) in both build stages. It was chosen for its minimal
footprint, fast security patching, and container-optimized design. The runtime uses Alpine's
own `python3` package (Python 3.14 since the move from Alpine 3.23.3 to 3.24).

## Why Alpine?

- **Small image size**: a much smaller final image than a Debian base
- **Minimal attack surface**: Only essential runtime packages are installed
- **Rapid security updates**: the runtime stage runs `apk upgrade` at build time
- **Container-optimized**: Alpine is purpose-built for containerization with musl libc

## Multi-Stage Build

The Dockerfile uses a two-stage build to keep the final image lean:

### Builder Stage

Installs build-time dependencies (python3, python3-dev, py3-pip, gcc, musl-dev, libffi-dev,
openssl-dev, jpeg-dev, zlib-dev), creates a Python virtual environment, installs all pip
packages from `requirements.prod.txt`, then:

- Removes pip/setuptools/wheel from the venv (not needed at runtime)
- Strips all `.so` binaries with `--strip-unneeded`
- Deletes `.pyc` files, `__pycache__` dirs, `test`/`tests` directories, and `.egg-info` metadata
- Copies the cleaned site-packages to `/runtime/site-packages`

### Runtime Stage

Starts from a fresh `alpine:3.24` (same digest) with only these packages, then runs
`apk upgrade`:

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
- **No supervisor** -- DDC runs bot and Web UI in one process started by its own entrypoint script
- **No freetype** -- removed because it pulls in vulnerable libpng, and DDC does not use font rendering
- **No docker-cli** -- DDC uses the Docker Python SDK (`docker==7.1.0`) for all container operations
- **No wget** -- the busybox wget applet is explicitly deleted after package installation (CVE-2025-60876, HTTP header injection)

## Python Environment

```dockerfile
ENV DDC_VERSION="3.1.0" \
    DOCKER_HOST="unix:///run/ddc-proxy/docker.sock" \
    PYTHONPATH="/app:/opt/runtime/site-packages" \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PYTHONOPTIMIZE=1 \
    TZ="Europe/Berlin"
```

- `PYTHONDONTWRITEBYTECODE=1`: no `.pyc` files are written
- `PYTHONUNBUFFERED=1`: real-time Docker log output
- `PYTHONOPTIMIZE=1`: removes `assert` statements (level 1, not 2)
- `DOCKER_HOST` points at DDC's Docker allowlist proxy (v3.0), for the app and for
  `docker exec` sessions alike
- `DDC_VERSION` is the version shown by the startup banner, the web panel's footer and `/health`
  (to a logged-in caller). The released image says `3.1.0`; the `develop` branch is at `3.1.1`

Third-party packages live in `/opt/runtime/site-packages`, copied from the builder stage. No virtualenv wrapper is used at runtime.

## Binary Stripping

The runtime stage installs `binutils` temporarily to strip:

- `/usr/bin/python3`
- `/usr/lib/libpython3.*`
- All `.so` files in the stdlib `lib-dynload` directory

The `binutils` package is removed immediately after stripping via `apk del .strip-deps`.

## Stdlib Cleanup

These stdlib modules are removed from the runtime image to save space:

`test`, `ensurepip`, `idlelib`, `tkinter`, `turtledemo`, `lib2to3`, `pydoc_data`, `unittest`, `distutils`, `email/test`, `ctypes/test`, `sqlite3/test`

`xmlrpc` is intentionally **kept**: the `opengsq` package (game-server player counts) imports
`xmlrpc.client` when it loads.

Dynamic modules for `_tkinter`, `_tkinter_impl`, `tkinter`, and `readline` are also deleted,
as are all `__pycache__` directories and `.pyc` files of the stdlib.

## Users and File Ownership

```dockerfile
RUN addgroup -g 1000 -S ddc && \
    adduser -u 1000 -S ddc -G ddc && \
    addgroup -g 2375 -S ddcproxy && \
    adduser -u 2375 -S -D -H -s /sbin/nologin -G ddcproxy ddcproxy && \
    adduser ddc ddcproxy
```

- `ddc` (UID/GID 1000, changeable with `PUID`/`PGID`) runs the application
- `ddcproxy` (UID/GID 2375) runs only the Docker allowlist proxy; at start the entrypoint
  adds it - and only it - to the Docker socket's group
- `ddc` joins the `ddcproxy` group so it can reach the proxy socket `/run/ddc-proxy/docker.sock`
- Until v2.4.1 the image had a `docker` group (GID 281) and `ddc` was in it; that is gone

Ownership:
- Application code (`/app`, including `entrypoint.sh`) and the proxy
  (`/opt/ddc-proxy/allowlist_proxy.py`) are owned by root and read-only for everyone else, so
  `ddc` cannot change what root runs at the next start
- Only the data directories `/app/config`, `/app/logs`, `/app/cached_displays` and
  `/app/cached_animations` belong to `ddc`
- The image includes the helpers `scripts/reset_password.py`, `scripts/disable_2fa.py` and
  `scripts/fix_ownership.py` (the link-safe ownership repair the entrypoint uses)

The container starts as root so the entrypoint can fix volume ownership on Unraid/NAS systems
and start the proxy as `ddcproxy`; it then drops to the `ddc` user via `su-exec`. See the
[Installation Guide](Installation-Guide) for `PUID`/`PGID` and why `--user` must not be used.

## Health Check and Port

- `EXPOSE 9374`; the Web UI port can be changed with `DDC_WEB_PORT`
- The image's `HEALTHCHECK` uses `python3` (there is no curl or wget) to call
  `http://127.0.0.1:<port>/health` every 30 s (start period 60 s); it ignores `HTTP(S)_PROXY`
  and uses HTTPS when `DDC_TLS_MODE=self-signed`
- `ENTRYPOINT ["/app/entrypoint.sh"]`

## Key Dependencies (requirements.prod.txt)

| Package | Version | Purpose |
|---------|---------|---------|
| Flask | 3.1.3 | Web UI framework |
| Werkzeug | >=3.1.6,<5.0.0 | WSGI utilities (also the TLS server for `DDC_TLS_MODE=self-signed`) |
| Flask-WTF | >=1.2.1,<3.0.0 | CSRF protection |
| Flask-HTTPAuth | >=4.8.1,<5.0.0 | Web UI login |
| py-cord | 2.6.1 | Discord bot (discord.py fork) |
| waitress | 3.0.2 | Production WSGI server |
| docker | 7.1.0 | Docker Engine SDK |
| cryptography | >=50.0.0,<52.0.0 | Encryption, self-signed certificate |
| aiohttp | >=3.13.5,<4.0.0 | Async HTTP (the minimum opengsq asks for) |
| gevent | 25.9.1 | Installed; monkey-patching only with `DDC_ENABLE_GEVENT=1` |
| Pillow | >=12.1.1,<14.0.0 | Mech animation images |
| croniter | >=6.0.0,<8.0.0 | Cron schedules for scheduled tasks |
| psutil | >=7.0.0,<8.0.0 | Memory stats for the performance endpoint |
| opengsq | >=3.6.2,<4.0.0 | Game-server player-count queries |
| segno | 1.6.6 | QR code for the 2FA setup page |

APScheduler, PyYAML, python-json-logger, flask-limiter and limits are no longer part of the
production image.

## Debugging Commands

Run `docker exec` as the `ddc` user (`-u ddc`) so no root-owned files end up in the data
directories.

```bash
# Check Alpine version (3.24.x)
docker exec -u ddc ddc cat /etc/alpine-release

# Check Python version
docker exec -u ddc ddc python3 --version

# List installed system packages
docker exec -u ddc ddc apk list --installed

# Verify Python environment
docker exec -u ddc ddc env | grep -E 'PYTHON|DOCKER_HOST'

# Verify Docker access through the allowlist proxy
docker exec -u ddc ddc python3 -c "import docker; print(docker.from_env().ping())"

# Check service status and logs
docker logs ddc --tail 50
docker stats ddc --no-stream
```
