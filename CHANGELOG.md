# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.0] - 2026-12-25

Initial release of Rezen.

### Added

- Automatic LAN device discovery over UDP broadcast (no cloud, accounts, or relay servers).
- Real-time screen sharing over TCP using H.264 streaming.
- Cross-platform support for Linux (X11 and Wayland) and Windows.
- Remote keyboard and mouse control from the viewer window.
- Interactive terminal UI for broadcasting, discovering, and connecting to devices.
- Headless CLI modes (`--start-broadcast` and `--start-discover`).
- One-line installers for Linux (`install.sh`) and Windows (`install.ps1`).
- Automated test and tag-driven release workflows via GitHub Actions.

[Unreleased]: https://github.com/Sibsankar-de/rezen/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/Sibsankar-de/rezen/releases/tag/v0.1.0
