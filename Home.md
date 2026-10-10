# Welcome to the DockerDiscordControl Wiki

**DockerDiscordControl (DDC)** is a Discord bot and web interface for monitoring and controlling Docker containers directly from Discord. It includes a gamification layer through an evolving "Mech" driven by community donations.

**Current Version:** v3.1.1 | **Homepage:** [ddc.bot](https://ddc.bot)

> **New in v3.1.0:** a restart or stop can wait until nobody plays, with a warning to the players first ([Task System](Task-System#only-when-nobody-plays)); every container has an [info display](Info-Display-and-Player-Counts) that says who is playing; player joins can be announced; DDC's notices remove themselves after a set time ([Message Lifetimes](Configuration#message-lifetimes)); and one status beat feeds everything that asks Docker ([Performance](Performance-and-Architecture#one-beat-for-everything-that-asks-docker)). Updating from v3.0 is a plain image update.

> **New in v3.1.1:** a watchdog rule that stops a game server nobody has played on for a set time ([Container Watchdog](Container-Watchdog)), an overview that shows a join at once, a reworked live-log panel with the whole log as a file, task dropdowns that offer no impossible date, a quieter log, and an image without known vulnerabilities. Updating from v3.1.0 is a plain image update.

> **Upgrading to v3.0?** Read [Upgrading to v3.0](Upgrading-to-v3) first. On Unraid it is a plain update; in short: reverse proxies need `DDC_TRUSTED_PROXIES`, `docker_socket_path` is no longer used, and a container started with `--user` cannot run the Docker proxy.

## Key Features

*   **Docker Control via Discord**: Start, stop and restart containers using interactive buttons on status and control panels, or use slash commands (`/serverstatus`, `/ss`, `/control`, `/info`).
*   **Live Logs in Discord**: The 📋 button in a container's info panel (control channels) shows its latest log lines, privately, with 🔄 refresh and ▶️ live updates. From v3.1.1 the panel also sends the last 5000 lines as a file (📥) and closes itself after its timeout.
*   **Web Dashboard**: A web interface at port 9374 (`DDC_WEB_PORT`) for configuration, container log viewing, task management, automation rules, action logs, performance stats, backup & restore, and donation/mech management.
*   **Channel Management**: Separate Status Channels (community-facing) and Control Channels (admin-facing) with per-container permissions (status visibility, start, stop, restart).
*   **Admin Users**: Designate Discord users as admins via the `/addadmin` slash command or the Web UI.
*   **Scheduled Tasks**: Schedule container start/stop/restart with Once, Daily, Weekly, Monthly and Yearly cycles, via Discord control panels or the Web UI. A restart or stop can wait until nobody plays *(v3.1)*.
*   **Container Groups & Compose Stacks** *(v3.0)*: Name your own groups of containers and use them as targets of tasks and auto-action rules, and control a group from the Discord admin list like a single container. Compose stacks are recognised and can be sorted together in the panel.
*   **Auto-Action System (AAS)**: Automatic container actions triggered by Discord messages matching keywords (with fuzzy matching), regex patterns, or webhook content.
*   **Container Watchdog** *(v3.0)*: Rules that react when a container stops, turns unhealthy, restarts repeatedly, stays above a CPU or memory threshold, or has a newer image in its registry; from v3.1.1 also a game server nobody has played on for a while. Includes per-container maintenance pauses and an alarm webhook (ntfy, Gotify, generic JSON).
*   **Status Watchdog**: A dead man's switch that periodically pings an external HTTPS URL (e.g. Healthchecks.io, Uptime Kuma). If DDC stops running, the external service alerts you.
*   **Mech Evolution System**: 11 evolution levels (from "The Rustborn Husk" to "OMEGA MECH") with animated WebP graphics. Energy works like a battery that drains per day, and each new release refuels an empty mech. Donations can be switched off with a premium key.
*   **Multi-Language Support**: 40 languages for the web UI and the Discord bot, selectable separately.
*   **Channel Translation**: Translate messages between configured channel pairs.
*   **Game-Server Player Counts**: Live player counts for supported game servers in the status overview, a ⚠️ for a game server that stopped answering, and optional join notices *(v3.1)*.
*   **Container Info System**: Every container has an info display *(v3.1)* with who is playing, the game server, uptime, restarts, health and whether a newer image exists. Attach custom information and password-protected details, with WAN IP detection and custom port support (via `/info`). See [Info Display and Player Counts](Info-Display-and-Player-Counts).
*   **Security**: A Docker allowlist proxy in front of the Docker socket *(v3.0)*, optional two-factor login and TLS modes *(v3.0)*, PBKDF2-SHA256 password hashing (600,000 iterations), Fernet-encrypted bot tokens, configurable spam protection with cooldowns, channel permissions, path traversal protection and XSS prevention.
*   **Backup & Restore** *(v3.0)*: Download the whole configuration as one file and restore it with a preview.
*   **Slash Commands**: `/serverstatus` (alias `/ss`), `/control`, `/addadmin`, `/help`, `/ping`, `/donate`, `/info`.

## Getting Started

### [Installation Guide](Installation-Guide)
Step-by-step installation instructions for Docker Compose, Unraid, Synology and other platforms. Covers PUID/PGID setup for NAS systems.

### [Discord Bot Setup](Discord-Bot-Setup)
Guide to creating your Discord bot, obtaining the bot token and Guild ID, and configuring required permissions.

### [Configuration](Configuration)
Environment variables, configuration files and Web UI settings.

## Advanced Documentation

### [Architecture](Architecture)
Technical design overview: service-oriented architecture with dedicated services for config, Docker, scheduling, automation, mech/donation, Discord embeds and web management.

### [Performance and Architecture](Performance-and-Architecture)
Process model and performance characteristics.

### [Web UI Settings](WebUI_Settings)
All settings in the Web Dashboard, including spam protection, container permissions, admin users, advanced performance tuning and the Auto-Action System.

### [Mech System](Mech_System)
The gamification system: 11 evolution levels, the energy battery and its daily decay, gifts, animated WebP graphics, and the donation workflow.

### [Task System](Task-System)
Scheduling container operations (Once, Daily, Weekly, Monthly, Yearly) via Discord button interactions or the Web UI.

### [Auto-Action System](Auto-Action-System) and [Container Watchdog](Container-Watchdog)
Actions triggered by Discord messages, and rules that react to container states (stopped, unhealthy, restart loops, CPU or memory, image updates).

### [Container Groups](Container-Groups), [Channel Translation](Channel-Translation), [Admin Users](Admin-Users), [Backup & Restore](Backup-and-Restore)
Groups and Compose stacks as one target, translated channel pairs, Discord admins, and the whole configuration as one file.

### [Info Display and Player Counts](Info-Display-and-Player-Counts)
The info display of every container, game-server player counts, the ⚠️ for a silent game server, and join notices.

### [Security](Security)
Authentication, encrypted tokens, channel permissions, spam protection, path traversal guards, and deployment best practices (private network or VPN recommended). See also [Docker Socket Proxy](Docker-Socket-Proxy), [HTTPS and Reverse Proxy](HTTPS-and-Reverse-Proxy) and [Two-Factor Authentication](Two-Factor-Authentication).

### [Memory Optimization](Memory-Optimization)
How the image and runtime keep memory use low, and the shipped resource limits.

### [Alpine Linux Migration](Alpine-Linux-Migration)
The Alpine Linux base image and its multi-stage build.

### [Development](Development)
Local setup, running the test groups, CI workflows and commit conventions.

### [Troubleshooting](Troubleshooting)
Solutions for common issues including permissions (PUID/PGID), port conflicts, Docker socket access, and configuration persistence on SMB/NFS mounts.

---
*Last updated for v3.1.1*
