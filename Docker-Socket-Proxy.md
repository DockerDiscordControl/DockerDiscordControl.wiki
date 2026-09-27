# Docker Socket Proxy (Allowlist)

DDC needs the Docker socket, and write access to the Docker API amounts to root on the host. Since v3.0, DDC's own code no longer talks to the socket directly. A small allowlist proxy inside the same container sits in front of it and passes on only the few Docker API calls DDC needs. You do not have to install or configure anything for this: it is part of the image and starts on its own.

This page explains what the proxy lets through, what it refuses, and which setups switch it off.

## How It Works

| Part | Detail |
| :--- | :--- |
| **Proxy user** | `ddcproxy` (UID/GID `2375`, no home directory, shell `/sbin/nologin`). This user is the only one allowed to open the real Docker socket. |
| **DDC user** | `ddc` (UID/GID `1000`, changed by `PUID`/`PGID`). `ddc` is **not** in the Docker socket's group. It reaches Docker only through the proxy. |
| **Real socket** | `/var/run/docker.sock` (your bind mount) |
| **Proxy socket** | `/run/ddc-proxy/docker.sock` (directory mode `750`, socket mode `0660`) |
| **Proxy code** | `/opt/ddc-proxy/allowlist_proxy.py`, root-owned and read-only |
| **`DOCKER_HOST`** | Set in the image to `unix:///run/ddc-proxy/docker.sock`, so a `docker exec` session into DDC goes through the proxy as well |

At start, the entrypoint (`scripts/entrypoint.sh`) starts the proxy as `ddcproxy` and waits up to 5 seconds for its socket. If the proxy ever exits, it is restarted after 2 seconds. The log shows one of these lines:

```
Docker allowlist proxy listening on /run/ddc-proxy/docker.sock
Docker allowlist proxy did not come up within 5s
[DDC] docker proxy exited - restarting in 2s
```

DDC also cannot change how it starts. The application code, the entrypoint and the proxy belong to root and are read-only for `ddc`. Only the data directories (`config`, `logs`, `cached_displays`, `cached_animations`) belong to `ddc`.

## What the Proxy Allows

The whole policy is a list of ten rules (`services/docker_proxy/allowlist_proxy.py`). A request passes only if its method and path match a rule **and** every query parameter it carries is one that rule allows.

| Method | Path | Allowed query parameters | Used for |
| :--- | :--- | :--- | :--- |
| `GET` | `/_ping` | none | Health / reachability |
| `HEAD` | `/_ping` | none | Health / reachability |
| `GET` | `/version` | none | API version negotiation |
| `GET` | `/containers/json` | `all, limit, size, trunc_cmd, filters, since, before` | Container list |
| `GET` | `/containers/{name}/json` | `size` | Container details |
| `GET` | `/containers/{name}/logs` | `stdout, stderr, timestamps, follow, tail, since, until` | Logs / Live Logs |
| `GET` | `/containers/{name}/stats` | `stream, one-shot` | CPU / memory |
| `POST` | `/containers/{name}/start` | none | Start |
| `POST` | `/containers/{name}/stop`, `/restart` | `t` | Stop / restart |
| `GET` | `/images/{ref}/json` | none | Image-update notice (read-only) |

An API version prefix such as `/v1.43/...` is accepted only for version **1.24 or later**.

## What the Proxy Refuses

Everything else is refused before it reaches Docker. That includes creating containers, `exec`, pulling images and `/info`. Refusals are answered as JSON: `{"message": "<reason> (DDC docker proxy)"}`.

| Answer | When |
| :--- | :--- |
| **403** `endpoint not allowed` | Any method/path/parameter not in the list above, or a path containing `%`, `//`, `\`, `.`/`..` segments, `;` in the query or `#` |
| **403** | A `Transfer-Encoding` or `Upgrade` header, or any request body (`Content-Length` above 0) |
| **400** | A malformed request (bare CR/LF, duplicate or non-numeric `Content-Length`) |
| **413** | A body over 64 KiB |
| **503** `too many connections` | More than 64 connections at once |
| **502** `docker daemon unreachable` | The proxy cannot reach Docker itself |

Every refused request is logged as `docker proxy: DENIED <METHOD> <path>`.

**Limits:**
- A request head may be at most 64 KiB and must arrive within 30 seconds.
- The idle timeout is 120 seconds.
- A stop or restart is waited for as long as it takes: the container's stop timeout plus 60 seconds, at least 120 seconds, and 3600 seconds if no timeout is sent. A slow-stopping container therefore no longer comes back as an error.

## Setups That Disable the Proxy

### Started with `--user`

If the container is started with `--user`, the entrypoint cannot start the proxy. In that case DDC falls back to the raw socket and logs:

```
Docker access: RAW socket, no allowlist proxy (container started with --user?)
Start without --user and use PUID/PGID so the proxy can run.
```

**Fix:** start the container without `--user` and use `PUID`/`PGID` instead (defaults `1000`/`1000`, values up to `65534`).

If the proxy was started but does not answer, DDC does **not** fall back to the raw socket. It logs `Docker allowlist proxy is not listening on … DDC does NOT fall back to the raw socket.`

If no Docker socket is mounted, the proxy is not started (`Docker socket not mounted - the allowlist proxy is not started`).

### Socket Permissions That Bypass the Proxy

The proxy only helps if `ddc` cannot open the real socket itself. The entrypoint checks the socket's group and mode and warns in each of these cases. These are warnings, and DDC still starts.

| Situation | Log warning |
| :--- | :--- |
| The socket's group is `2375` (the proxy's own group) | `SECURITY: the Docker socket's group (<gid>) is the proxy user's own group - ddc can open the socket directly, past the allowlist proxy.` |
| `PGID` equals the socket's group | `PGID equals the Docker socket's GID (<gid>): ddc can reach the socket directly, past the allowlist proxy. Use a PGID other than <gid>.` |
| The socket is writable for everyone (mode `666`) | `SECURITY: <user> can open /var/run/docker.sock directly - the allowlist proxy does not bind DDC. Check the socket's mode on the host (should be 660).` |

A socket owned by the root group (GID 0) is supported: `ddcproxy` joins that group and the log says so.

In the first three cases the web panel also shows a red notice to the logged-in user:

> SECURITY: DDC can open the Docker socket directly, so the allowlist proxy restricts nothing. Check the socket on the host: its group must not be your PGID or 2375, and its mode should be 660 (not 666).

The panel notice appears only when the proxy is in use but bypassable. In the `--user` case there is only the log line above.

## `docker_socket_path` Is No Longer Used

Every Docker client in DDC is built by one factory (`services/docker_service/client_factory.py`) and follows `DOCKER_HOST`. The old `docker_socket_path` setting has no effect. If it is set to anything other than `/var/run/docker.sock`, DDC logs once:

```
docker_config.docker_socket_path is set to '<x>', but it is no longer used since v3.0: every Docker client follows DOCKER_HOST.
```

## Health Endpoint

`/health` reports the Docker path without a login: `"docker": {"path": "proxy" | "direct", "state": ...}`. The state comes from a `GET /_ping` with a 2-second timeout:

| State | Meaning |
| :--- | :--- |
| `ok` | Docker answered |
| `proxy_unreachable` | The proxy socket could not be opened |
| `docker_unreachable` | The proxy answered but Docker did not (or, without the proxy, the socket could not be opened) |
| `error` | Any other failure |
| `not_checked` | `DOCKER_HOST` is not a unix socket |

## Checking the Boundary Yourself

`scripts/check_image_boundary.sh [container-name]` runs on the Docker host (default container name `dockerdiscordcontrol`). As the `ddc` user it tries to write to `/app` and `/opt/ddc-proxy`, open the raw socket, call `GET /info` and create a container. All of these must fail, and the create must be refused by the DDC docker proxy with a 403. The script also checks that ping and list still work and that `config` and `logs` are writable. It ends with `Boundary holds.` or `BOUNDARY BROKEN - see FAIL lines above.`

## What It Does Not Protect

The allowlisted calls still let DDC start, stop and restart **any** container on the host, and read its logs and details. A takeover of DDC can still do exactly that. What the proxy removes is the rest of the Docker API, such as creating a privileged container or running `exec`. See `docs/SECURITY.md` in the repository for the full threat model.

---
*See also: [Security](Security), [HTTPS and Reverse Proxy](HTTPS-and-Reverse-Proxy), [Troubleshooting](Troubleshooting)*
