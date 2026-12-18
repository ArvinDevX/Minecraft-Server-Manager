# Minecraft Server Manager

A Windows-based management and monitoring toolkit for Minecraft Java servers, designed to make routine server operations easier to supervise from a single command-line dashboard.

> **Project status:** Repository setup in progress. The application source code, downloadable packages, and release builds have **not** been published yet.

## Overview

Minecraft Server Manager is intended to provide a practical control layer around a Minecraft server process. The project focuses on server lifecycle management, live system monitoring, safe scheduled restarts, and useful operational logs.

The initial implementation was developed around a Paper-based Minecraft Java server and uses a Windows batch launcher with PowerShell for management tasks.

## Planned capabilities

The project documentation is being prepared around these capabilities. Exact requirements and compatibility details will be documented alongside the source when it is published.

- **Server lifecycle control** — start and supervise the server process.
- **Live monitoring** — display CPU, memory, and GPU usage, along with server uptime and other system information.
- **Player visibility** — show connected-player information when it is available from the server.
- **Scheduled graceful restarts** — warn players, save server state, and request a clean shutdown through RCON before restarting.
- **Crash detection and recovery** — detect unexpected server exits and support recovery.
- **Operational logging** — keep manager activity in a persistent log.
- **PowerShell-based RCON** — communicate with the server without requiring a separate `rcon.exe` utility.

## Project layout

The repository will be organized to keep application code, documentation, and genuine screenshots separate.

```text
Minecraft-Server-Manager/
├── README.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── SECURITY.md
├── .gitignore
├── docs/
│   ├── PROJECT_STRUCTURE.md
│   └── ROADMAP.md
├── src/
│   └── README.md
├── docs/
│   ├── INSTALLATION.md
│   ├── PROJECT_STRUCTURE.md
│   └── ROADMAP.md
└── screenshots/
    └── README.md
```

The layout may be extended when the actual source package is added. No application source or release package is included in this repository yet.

## Documentation

- [Project structure](docs/PROJECT_STRUCTURE.md)
- [Installation status](docs/INSTALLATION.md)
- [Roadmap](docs/ROADMAP.md)
- [Changelog](CHANGELOG.md)
- [Contributing](CONTRIBUTING.md)
- [Security policy](SECURITY.md)

## Screenshots

Screenshots will be added after they are captured from the real application running on a Windows system. No mockups or generated interface images will be presented as application screenshots.

See [screenshots/README.md](screenshots/README.md).

## Development roadmap

The first public source drop will be prepared as a clearly identified initial release after the original project files have been reviewed for secrets and packaged with installation instructions.

**Version 2.0 is planned and under development.** Its planned direction includes expanded monitoring, backup management, interactive console controls, crash recovery improvements, and performance history. These are roadmap items and must not be interpreted as features of the initial release unless confirmed in that release's documentation.

See the [roadmap](docs/ROADMAP.md) for the current outline.

## Requirements and compatibility

The project targets Windows-based management of Minecraft Java servers. A precise Windows, PowerShell, Java, and Minecraft compatibility matrix will be published after the source and supported test environment have been reviewed.

## License

A license has not been selected yet. Until a license is added, all rights are reserved by the copyright holder; do not assume that this repository is already open source or that its contents may be redistributed.

## Contributions

Contribution guidelines are available in [CONTRIBUTING.md](CONTRIBUTING.md). Please open an issue before proposing substantial changes.

---

*This repository is being prepared. Source files, verified screenshots, installation steps, and release artifacts will be added in separate, reviewed updates.*
