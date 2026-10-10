# HTTPS and Reverse Proxy

Since v3.0, DDC can serve the web panel over HTTPS itself, or work together with a TLS-terminating reverse proxy. Two environment variables control this: `DDC_TLS_MODE` and `DDC_TRUSTED_PROXIES`. HTTPS is optional, but [Two-Factor Authentication](Two-Factor-Authentication) can only be set up over it.

On Unraid, the template kept in DDC's repository offers both variables (advanced view). The template Community Apps installs may not have them yet; then add them yourself as variables.

## `DDC_TLS_MODE`

| Value | What DDC does |
| :--- | :--- |
| `off` (default) | Plain HTTP on port 9374, the same as before v3.0 |
| `proxy` | TLS ends at your reverse proxy. DDC accepts only requests that the proxy marks as HTTPS, and requires `DDC_TRUSTED_PROXIES`. |
| `self-signed` | DDC serves HTTPS itself on port 9374, with a certificate it creates and renews on its own |

The value is case-insensitive. An unknown value is a startup error, not a silent fallback to HTTP:

```
DDC_TLS_MODE='x' is not one of off, proxy, self-signed - refusing to start rather than serving plain HTTP where TLS was asked for
```

In that case the web server fails to start, and DDC exits so the container gets restarted.

### Mode `proxy`

- The session cookie is marked `Secure`.
- **`DDC_TRUSTED_PROXIES` is mandatory.** Without it (or if every entry is invalid), DDC refuses to start:
  ```
  DDC_TLS_MODE=proxy needs DDC_TRUSTED_PROXIES - the address or range of your reverse proxy. ...
  ```
- A request that did not arrive as HTTPS through a trusted proxy is answered with **403** `DDC runs with DDC_TLS_MODE=proxy: open it through your reverse proxy over HTTPS.` The exception is `/health`, which keeps answering for the container health check.
- The proxy must send `X-Forwarded-Proto: https`. DDC believes that header only from an address in `DDC_TRUSTED_PROXIES`.

### Mode `self-signed`

- DDC serves HTTPS on the same port (9374), TLS 1.2 or newer.
- Plain HTTP on that port is redirected (**301**) to `https://` on the same host and port.
- The certificate and key are stored in `config/tls/` as `ddc.crt` and `ddc.key` (key mode `0600`). The key is ECDSA P-256 and the certificate is issued to `DockerDiscordControl`.
- **Validity:** 825 days. The certificate is renewed at startup when fewer than 60 days remain, or when a name it must contain is missing.
- **Names in the certificate:** `localhost`, `127.0.0.1` and the container's hostname, plus anything listed in `DDC_TLS_HOSTNAMES` (comma-separated). Addresses the panel is actually opened under are learned and added automatically, up to 16 of them, kept in `config/tls/known_names.json`. Wildcards are never added.
- **Trusting the certificate:** your browser will warn, because the certificate is self-signed. DDC writes the SHA-256 fingerprint to the log at every start, so you can compare it with the one your browser shows:
  ```
  🔒 HTTPS with a self-signed certificate (new, valid until 2028-12-31). Trust step: compare the browser's SHA-256 fingerprint with AA:BB:...
  ```
- The container health check uses HTTPS in this mode. To ask it yourself from the host, follow the redirect and accept the certificate: `curl -skL http://localhost:9374/health`.

DDC does not send an HSTS header in any mode.

## `DDC_TRUSTED_PROXIES`

A comma-separated list of IP addresses or CIDR ranges (IPv4 or IPv6) of your reverse proxies, for example:

```yaml
environment:
  - DDC_TLS_MODE=proxy
  - DDC_TRUSTED_PROXIES=172.18.0.0/16
```

- `X-Forwarded-For`, `-Proto`, `-Host` and `-Port` are applied **only** when the direct peer is inside one of the listed ranges. DDC uses one hop from each header.
- **Without the variable, forwarded headers are believed from nobody.** The startup log says either `Forwarded headers trusted from: ...` or `Forwarded headers ignored (DDC_TRUSTED_PROXIES not set)`.
- An invalid entry is logged (`DDC_TRUSTED_PROXIES: '<entry>' is not an address or range - ignored`) and skipped.

**Why this matters:** before v3.0, DDC believed `X-Forwarded-For` from any client. A client that reached port 9374 directly could fake its address and escape the login rate limit. Now the rate limits (login, setup, 2FA codes, backup password) and the action log use the real peer address.

> **Behind a reverse proxy after upgrading:** set `DDC_TRUSTED_PROXIES` to your proxy's address or range. Until you do, the action log and the rate limits see the proxy's address instead of the client's.

## HTTPS and Two-Factor Authentication

- Setting up 2FA requires HTTPS (`proxy` or `self-signed`).
- **While 2FA is on, the panel answers only over HTTPS**, whatever `DDC_TLS_MODE` says. A plain HTTP request gets a 403 that explains how to switch 2FA off. `/static/`, `/health` and `/security/2fa/disable` are the only exceptions. See [Two-Factor Authentication](Two-Factor-Authentication).

## Session Settings

| Setting | Value |
| :--- | :--- |
| Idle timeout | 30 minutes, set by `DDC_SESSION_IDLE_TIMEOUT` in seconds (minimum 60) |
| Maximum session lifetime | 7 days |
| Cookie `Secure` flag | On in `proxy` and `self-signed` mode, and while 2FA is on |

---
*See also: [Security](Security), [Docker Socket Proxy](Docker-Socket-Proxy), [Configuration](Configuration)*
