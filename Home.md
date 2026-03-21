# Welcome to the DockerDiscordControl Wiki

**DockerDiscordControl (DDC)** is a Discord bot and web interface for monitoring and controlling Docker containers directly from Discord. It includes a gamification layer through an evolving "Mech" system driven by community donations.

**Current Version:** v2.1.9 | **Homepage:** [ddc.bot](https://ddc.bot)

## Key Features

*   **Docker Control via Discord**: Start, stop, and restart containers using interactive buttons on status and control panels, or use slash commands (`/serverstatus`, `/ss`, `/control`, `/info`).
*   **Live Logs in Discord**: View real-time container log output directly in Discord with auto-refresh controls (via the Debug Logs button on container info panels).
*   **Web Dashboard**: A web interface at port 9374 for configuration, container log viewing, task management, automation rules, security audit, action logs, performance stats, and donation/mech management.
*   **Channel Management**: Separate Status Channels (community-facing) and Control Channels (admin-facing) with per-container granular permissions (status visibility, start, stop, restart).
*   **Admin Users**: Designate Discord users as admins who get full control in status channels. Add admins via the `/addadmin` slash command or the Web UI.
*   **Scheduled Tasks**: Schedule container start/stop/restart operations with Once, Daily, Weekly, Monthly, and Yearly cycles. Tasks are managed via buttons on Discord control panels and through the Web UI tasks interface.
*   **Auto-Action System (AAS)**: Automatic container actions triggered by Discord messages matching keywords (with fuzzy matching), regex patterns, or webhook content. Includes cooldown safety, protected containers, and atomic locking.
*   **Status Watchdog**: Dead Man's Switch monitoring that periodically pings an external URL (e.g., Healthchecks.io, Uptime Kuma) via HTTPS. If DDC stops running, the external service alerts you.
*   **Mech Evolution System**: 11 evolution levels (from "The Rustborn Husk" to "OMEGA MECH") with animated WebP graphics, power decay mechanics, and a premium key system. Driven by community donations.
*   **Multi-Language Support**: Full Discord UI translations in English, German, and French. Language is switchable via the Web UI.
*   **Container Info System**: Attach custom information and password-protected details to containers. Includes automatic WAN IP detection with custom port support (via `/info` command).
*   **Security**: PBKDF2-SHA256 password hashing (600,000 iterations), Fernet-encrypted bot tokens, configurable spam protection with cooldowns, role-based channel permissions, path traversal protection, and XSS prevention.
*   **Slash Commands**: `/serverstatus` (alias `/ss`), `/control`, `/addadmin`, `/help`, `/ping`, `/donate`, `/info`.

## Getting Started

### [Installation Guide](Installation-Guide)
Step-by-step installation instructions for Docker Compose, Unraid, Synology, and other platforms. Covers PUID/PGID setup for NAS systems.

### [Discord Bot Setup](Discord-Bot-Setup)
Guide to creating your Discord bot, obtaining the bot token and Guild ID, and configuring required permissions.

### [Configuration](Configuration)
Environment variables (`FLASK_SECRET_KEY`, `DDC_ADMIN_PASSWORD`, `PUID`/`PGID`, cache tuning, scheduler intervals), configuration files, and Web UI settings.

## Advanced Documentation

### [Architecture](Architecture)
Technical design overview: service-oriented architecture with dedicated services for config, Docker, scheduling, automation, mech/donation, Discord embeds, and web management.

### [Web UI Settings](WebUI_Settings)
All settings available in the Web Dashboard, including spam protection configuration, container permissions, admin user management, and advanced performance tuning.

### [Mech System](Mech_System)
The gamification system: 11 evolution levels, power decay per day, premium keys, animated WebP graphics, and the donation workflow.

### [Web UI Settings](WebUI_Settings) — Auto-Action System
The Web UI Settings page documents the Auto-Action System (AAS) for automatic container actions triggered by Discord messages: keyword matching, fuzzy search, regex patterns, cooldowns, and protected containers.

### [Task System](Task-System)
Scheduling container operations (Once, Daily, Weekly, Monthly, Yearly) via Discord button interactions or the Web UI.

### [Security](Security)
Authentication (PBKDF2-SHA256, encrypted tokens), channel permissions, spam protection, path traversal guards, and deployment best practices (private network / VPN recommended).

### [Troubleshooting](Troubleshooting)
Solutions for common issues including permissions (PUID/PGID), port conflicts, Docker socket access, and configuration persistence on SMB/NFS mounts.

---
*Last updated: March 21, 2026*
