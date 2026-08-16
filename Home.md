# MMPM — The MagicMirror Package Manager

MMPM is a command line and web-based package manager for [MagicMirror](https://github.com/MagicMirrorOrg/MagicMirror). Modeled after `apt`, it simplifies installing, removing, upgrading, and managing MagicMirror packages — plus controlling MagicMirror itself — from either a CLI or a browser-based UI.

## Features

- Search, install, remove, and upgrade MagicMirror packages from the command line or web UI
- Version pinning and rollback via `mmpm.lock` (`mmpm rollback`, `mmpm sync`)
- Add private or unlisted packages to your local database as [Custom Packages](https://github.com/Bee-Mar/mmpm/wiki/MMPM-Custom-Packages)
- Install, start, stop, and restart MagicMirror (supports `pm2` and `docker-compose`)
- Hide and show MagicMirror modules on the fly
- Live log streaming, database inspection, and a built-in `doctor` command for diagnostics
- Tab completion for your shell

## Getting Started

1. **Install MMPM**: see the [Installation](https://github.com/Bee-Mar/mmpm/wiki/MMPM-Installation-&-Removal) page
2. **Run the guided setup**: `mmpm guided-setup` walks you through configuring MMPM and installing the UI
3. **Refresh the package database**: `mmpm update`
4. **Install something**: `mmpm add MMM-mmpm`

For a quick reference of every subcommand (and their aliases), see [CLI Commands](https://github.com/Bee-Mar/mmpm/wiki/MMPM-CLI-Commands).

## Wiki Pages

| Page | Description |
|---|---|
| [CLI Commands](https://github.com/Bee-Mar/mmpm/wiki/CLI-Commands) | Reference for all `mmpm` subcommands and aliases |
| [Environment Variables](https://github.com/Bee-Mar/mmpm/wiki/MMPM-Environment-Variables) | Configuring MMPM via `mmpm-env.json` |
| [Custom Packages](https://github.com/Bee-Mar/mmpm/wiki/MMPM-Custom-Packages) | Adding private or unlisted packages to your database |
| [Tab Completion](https://github.com/Bee-Mar/mmpm/wiki/MMPM-CLI-Tab-Completion-Setup) | Enabling shell autocompletion for `mmpm` |

## Getting Help

- Run `mmpm <subcommand> --help` for details on any command
- Run `mmpm doctor` to diagnose common installation and configuration problems
- File bugs and feature requests on the [issue tracker](https://github.com/Bee-Mar/mmpm/issues)
