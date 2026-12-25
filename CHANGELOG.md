# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- GitHub Actions test workflow (`.github/workflows/tests.yml`) running `pytest` on pushes and pull requests to `main`.
- GitHub Actions release workflow (`.github/workflows/release.yml`) triggered by `v*` tags to build wheel/sdist packages, generate SHA-256 checksums, and create or update GitHub Releases using notes from this changelog.

### Changed

- Redesigned `README.md` with centered Rezen ASCII banner, dynamic CI/release/project badges, architecture overview, platform support matrix, configuration reference, and troubleshooting guide.

## [0.1.0] - 2026-11-23

Initial release of Rezen — cross-platform remote device and screen control over a local network.

### Added

- **Rezen LAN Protocol (RLP):** Automatic UDP broadcast discovery (`45871`) with dynamic broadcast address detection, continuous async discovery loop, and TCP connection management with `HELLO` / `HELLO_ACK` handshakes.
- **Screen Capture & H.264 Streaming:** Real-time H.264 encoding and decoding via PyAV (`libx264`, `zerolatency`), MSS screen capture for X11 and Windows, XDG Desktop Portal / PipeWire backend for Linux Wayland, and a dedicated OpenCV renderer process.
- **Remote Input Control:** Bidirectional keyboard and mouse event streaming with `evdev`/`uinput` support for Wayland and `pynput` support across platforms, including screen-size calibration, relative pointer mapping, and window-focus gating.
- **Terminal UI & Headless CLI:** Interactive Textual TUI (`Home`, `Broadcast`, `Discover`, `Connecting`, and `Connected` screens) plus headless `--start-broadcast` (`-b`) and `--start-discover` (`-d`) CLI modes.
- **Configuration & Logging:** Pydantic environment configuration via `.env` (`.env.example` included), SQLite device persistence, and rotating file logging (`logs/rezen.log`).
- **Installers:** One-line installer and updater scripts for Linux (`install.sh` with `input` group and udev rule setup) and Windows (`install.ps1` with `.cmd` launcher).
- **Documentation & Licensing:** MIT License and contributor guidelines (`CONTRIBUTING.md`).

### Fixed

- Linux installer permissions for `evdev` / `/dev/uinput` input access and Windows installer execution-policy / launcher handling.
- Broadcast and input-capture feedback loop issues, plus mouse focus-window gating and X11 window scaling/socket leaks.
- Multiprocessing file-descriptor sanitization when launching the OpenCV renderer process under Textual.
- Generalized remote disconnect cleanup across active streaming and input sessions.

[Unreleased]: https://github.com/Sibsankar-de/rezen/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/Sibsankar-de/rezen/releases/tag/v0.1.0
