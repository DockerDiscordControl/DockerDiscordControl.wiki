# Security

DDC is designed with security in mind, controlling access to critical Docker infrastructure.

## Web Dashboard Security

### Authentication
*   **Login Required**: The Web UI is protected by a login page with HTTP Basic Authentication.
*   **Single Admin User**: Currently, DDC supports a single admin user (default: `admin`).
*   **Password Hashing**: Passwords are never stored in plain text. They are hashed using Werkzeug's `generate_password_hash` (PBKDF2-SHA256) before storage in `web_config.json`.
*   **First-Time Setup**: New installations use temporary credentials (`admin`/`setup`) or a setup page at `/setup` for initial configuration.
*   **Session Management**:
    *   Sessions last 30 days by default (`PERMANENT_SESSION_LIFETIME`)
    *   Sessions are automatically refreshed on each request
    *   Session cookies are HttpOnly (prevents JavaScript access)
    *   Session cookies are set to Secure when HTTPS is detected
    *   SameSite policy is set to "Lax" to prevent CSRF attacks

### Rate Limiting
*   **Built-in Rate Limiter**: Simple IP-based rate limiting protects against brute force attacks
*   **Limits**: 100 authentication requests per minute per IP address
*   **Response**: Returns HTTP 429 "Too many login attempts. Please try again later."
*   **Exclusions**: Static resources, health checks, and donation status endpoints are excluded
*   **Implementation**: Automatic cleanup of old entries, thread-safe operation

### Security Headers
DDC automatically sets security headers on all responses:
*   **Content-Security-Policy**: Restricts resource loading to prevent XSS attacks
    *   `default-src 'self'` - Only load resources from same origin
    *   `script-src 'self' 'unsafe-inline'` - Allow inline scripts (required for UI)
    *   `style-src 'self' 'unsafe-inline'` - Allow inline styles
    *   `font-src 'self'` - Only load fonts from same origin
    *   `img-src 'self' data: blob: https://cdn.buymeacoffee.com https://*.paypal.com` - Allow images from trusted sources
    *   `object-src 'none'` - Block plugins and embedded objects
    *   `base-uri 'self'` - Restrict base URL to prevent injection
    *   `form-action 'self'` - Forms can only submit to same origin
    *   `frame-ancestors 'none'` - Prevent clickjacking
*   **X-Content-Type-Options**: `nosniff` - Prevent MIME type sniffing
*   **X-Frame-Options**: `SAMEORIGIN` - Prevent embedding in frames from other origins
*   **Referrer-Policy**: `strict-origin-when-cross-origin` - Control referrer information

### Token Encryption
*   **Bot Token Protection**: Discord bot token is encrypted using Fernet (symmetric encryption)
*   **Key Derivation**: Uses PBKDF2-HMAC with 260,000 iterations for key generation
*   **Storage**: Encrypted tokens are stored in `config.json`, never in plain text
*   **Mech Key**: Additional encryption key stored in `.mech_key` file for premium features

### Best Practices
*   **Change Default Password**: Always set a secure password during first-time setup.
*   **Use Strong Passwords**: Minimum 8 characters recommended, with mixed case, numbers, and symbols.
*   **Reverse Proxy**: Highly recommended to run DDC behind a reverse proxy (like Nginx, Caddy, or Traefik) with SSL/TLS encryption (HTTPS), especially if exposing to the internet.
*   **Network Isolation**: Consider running DDC in an isolated Docker network.
*   **Regular Updates**: Keep DDC updated to receive security patches.

## Discord Security

### Bot Permissions
The Bot requires specific Discord permissions to function:
*   **Read/Send Messages**: To post status updates and respond to commands
*   **Embed Links**: For rich status displays with embeds
*   **Use External Emojis**: For custom UI elements (optional, enhances visuals)
*   **Manage Messages**: To clean up old status messages (optional but recommended)
*   **Use Slash Commands**: Required for slash command registration

### Gateway Intents
DDC uses `py-cord` and requires the following privileged intents in the Discord Developer Portal:
*   **Message Content Intent**: May be required depending on your command setup
*   **Guild Members Intent**: Required if using member count features
*   **Guilds Intent**: Required for basic guild operations (automatically enabled)

### Command Authorization
*   **Channel-Based Permissions**: DDC implements granular permission system at the channel level
*   **Container-Level Permissions**: Each container can have specific allowed actions
*   **Permission Types**:
    *   `status` - View container status
    *   `control` - Start/stop/restart containers
    *   `logs` - View container logs
    *   `info` - View container information
    *   `task` - Create/manage scheduled tasks
*   **Slash Commands**: DDC uses Discord's application commands for enhanced security and UX

## Docker Security

### Socket Access
DDC requires access to the Docker Socket (`/var/run/docker.sock`) to control containers.

**Security Implications:**
*   **Root-Level Access**: This grants the container effectively root-level access to the host system's Docker daemon
*   **Container Escape**: A compromised DDC container could potentially control other containers or the host
*   **Privilege Escalation**: Malicious actors could use Docker API to escalate privileges

**Mitigation Strategies:**

1. **Network Isolation**
   *   Run DDC in an isolated Docker network
   *   Use Docker's bridge networking to limit container access
   *   Consider using Docker socket proxy (like tecnativa/docker-socket-proxy)

2. **Socket Proxy** (Recommended for Production)
   ```yaml
   # Example using docker-socket-proxy
   services:
     socket-proxy:
       image: tecnativa/docker-socket-proxy
       container_name: ddc-socket-proxy
       environment:
         - CONTAINERS=1  # Allow container operations
         - POST=1        # Allow POST requests (start/stop)
       volumes:
         - /var/run/docker.sock:/var/run/docker.sock:ro
       networks:
         - ddc-network

     ddc:
       image: ghcr.io/dockerdiscordcontrol/dockerdiscordcontrol:latest
       environment:
         - DOCKER_SOCKET=ddc-socket-proxy:2375
       networks:
         - ddc-network
   ```

3. **Firewall Configuration**
   *   Never expose port 9374 directly to the internet
   *   Use a reverse proxy with SSL/TLS termination
   *   Implement IP whitelisting if possible
   *   Use VPN or SSH tunnel for remote access

4. **Container Permissions**
   *   DDC runs as user 99:100 (nobody:users) by default on Unraid
   *   Container has limited capabilities
   *   No privileged mode required

5. **Access Control**
   *   Limit which containers DDC can control through the UI
   *   Use channel permissions to restrict who can perform actions
   *   Review container action logs regularly

### Configuration Security

**File Permissions:**
*   Configuration files should be readable/writable only by DDC container
*   Recommended: 644 for JSON files, 755 for directories
*   Token files should never be world-readable

**Backup Security:**
*   Configuration files may contain encrypted tokens
*   Backups should be stored securely
*   Do not commit `config/` directory to version control
*   Use `.gitignore` to exclude sensitive files

**Environment Variables:**
DDC supports environment variables for sensitive configuration:
*   `DDC_ADMIN_PASSWORD` - Set admin password on first start
*   `FLASK_SECRET_KEY` - Custom Flask secret key
*   `DOCKER_SOCKET` - Custom Docker socket path
*   Never log or expose these variables

## Audit and Monitoring

### Action Logging
*   DDC logs all user actions through the Web UI
*   Action log includes: timestamp, action type, target, source
*   Accessible via Web UI's action log page
*   Useful for security audits and troubleshooting

### Security Monitoring
```bash
# Monitor authentication attempts
docker logs ddc | grep -i "login\|auth\|password"

# Check for rate limiting
docker logs ddc | grep "Rate limit"

# Review container actions
docker logs ddc | grep "CONTROL\|SAVE\|DELETE"

# Check for errors
docker logs ddc | grep -i "error\|exception\|failed"
```

### Regular Security Tasks
1. **Review Logs**: Check logs weekly for suspicious activity
2. **Update Regularly**: Keep DDC updated for security patches
3. **Password Rotation**: Change admin password periodically
4. **Permission Audit**: Review container and channel permissions
5. **Backup Verification**: Ensure backups are secure and recoverable

## Common Security Questions

**Q: Is it safe to expose DDC to the internet?**
A: Not directly. Always use a reverse proxy with HTTPS, and consider additional authentication like Authelia, Authentik, or VPN.

**Q: Can DDC access my host system?**
A: DDC can only access what the Docker daemon allows. It cannot directly access host files unless they're mounted as volumes.

**Q: What happens if DDC is compromised?**
A: An attacker could control any container DDC has access to. Use socket proxy and network isolation to limit blast radius.

**Q: How is the bot token protected?**
A: The token is encrypted using Fernet with PBKDF2 key derivation (260,000 iterations) before storage.

**Q: Should I run DDC as root?**
A: No. DDC runs as an unprivileged user (99:100) by default. Docker socket access provides necessary privileges.

## Reporting Security Issues

If you discover a security vulnerability in DDC:
1. **Do NOT** open a public GitHub issue
2. Contact the maintainers privately via GitHub Security Advisories
3. Provide detailed information about the vulnerability
4. Allow reasonable time for a fix before public disclosure

Security is a shared responsibility. By following these best practices, you can safely use DDC to manage your Docker containers.
