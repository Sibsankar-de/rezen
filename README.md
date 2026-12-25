<div align="center">

<p>
  <img src="assets/logo.png" alt="Rezen" width="420" />
</p>

<h3>Remote Device &amp; Screen Control over LAN</h3>

<p>
  Open-source, cross-platform screen sharing and remote keyboard/mouse control over your local network.<br />
  No accounts. No cloud. No relay servers.
</p>

<p>
  <a href="https://github.com/Sibsankar-de/rezen/actions/workflows/tests.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/Sibsankar-de/rezen/tests.yml?branch=main&label=tests&logo=pytest&logoColor=white&style=flat-square" alt="Tests" />
  </a>
  <a href="https://github.com/Sibsankar-de/rezen/actions/workflows/release.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/Sibsankar-de/rezen/release.yml?label=release%20build&logo=githubactions&logoColor=white&style=flat-square" alt="Release Build" />
  </a>
  <a href="https://github.com/Sibsankar-de/rezen/releases">
    <img src="https://img.shields.io/github/v/release/Sibsankar-de/rezen?label=version&color=blue&style=flat-square" alt="Latest Release" />
  </a>
  <a href="https://www.python.org/">
    <img src="https://img.shields.io/badge/python-3.12%2B-3776AB?logo=python&logoColor=white&style=flat-square" alt="Python 3.12+" />
  </a>
  <a href="#platform-support">
    <img src="https://img.shields.io/badge/platform-Linux%20%7C%20Windows-informational?style=flat-square" alt="Platform: Linux | Windows" />
  </a>
</p>

<p>
  <a href="LICENSE">
    <img src="https://img.shields.io/github/license/Sibsankar-de/rezen?color=green&style=flat-square" alt="MIT License" />
  </a>
  <a href="https://github.com/Sibsankar-de/rezen/stargazers">
    <img src="https://img.shields.io/github/stars/Sibsankar-de/rezen?style=flat-square" alt="GitHub Stars" />
  </a>
  <a href="https://github.com/Sibsankar-de/rezen/issues">
    <img src="https://img.shields.io/github/issues/Sibsankar-de/rezen?style=flat-square" alt="Open Issues" />
  </a>
  <a href="https://github.com/Sibsankar-de/rezen/commits/main">
    <img src="https://img.shields.io/github/last-commit/Sibsankar-de/rezen?style=flat-square" alt="Last Commit" />
  </a>
  <a href="https://docs.astral.sh/uv/">
    <img src="https://img.shields.io/badge/packaging-uv-DE5FE9?logo=uv&logoColor=white&style=flat-square" alt="Packaging: uv" />
  </a>
</p>

<p>
  <a href="#features">Features</a> &middot;
  <a href="#installation">Installation</a> &middot;
  <a href="#usage">Usage</a> &middot;
  <a href="#troubleshooting">Troubleshooting</a> &middot;
  <a href="#development">Development</a> &middot;
  <a href="#contributing">Contributing</a>
</p>

</div>

---

Rezen lets you view and control machines across different operating systems (Linux and Windows) directly over your local network. It handles automatic LAN device discovery, streams the host display with low-latency H.264 over TCP, and forwards keyboard and mouse input back to the host — all from a clean terminal UI or headless CLI modes.

> **Network note:** Both devices must be on the same LAN. Discovery uses UDP broadcast and will not work on networks with **client isolation** enabled (such as most public Wi-Fi hotspots or guest networks).

---

## Features

- **Zero-cloud LAN architecture** — direct peer-to-peer communication with no accounts, tracking, or relay servers.
- **Automatic device discovery** — finds other Rezen hosts on your subnet via the Rezen LAN Protocol (RLP) over UDP broadcast (`45871`).
- **Low-latency H.264 streaming** — encodes the host screen with PyAV (`libx264`, `zerolatency` tune, High profile) and streams over TCP.
- **Linux Wayland & X11 + Windows capture** — automatically selects the XDG Desktop Portal / PipeWire backend on Wayland or MSS on X11 and Windows.
- **Remote keyboard & mouse control** — forwards normalized keyboard and pointer input to the host via `evdev`/`uinput` on Linux and `pynput` across platforms.
- **Terminal UI & headless CLI** — ships with an interactive [Textual](https://textual.textualize.io/) TUI alongside scriptable headless broadcast and discovery modes.
- **Rotating file logging** — writes structured diagnostic logs to `logs/rezen.log` without cluttering the terminal UI.

---

## How It Works

```text
  ┌──────────────────────────┐                ┌──────────────────────────┐
  │       Host Machine       │                │      Client Machine      │
  │   (Broadcast / Share)    │                │   (Discover / Control)   │
  ├──────────────────────────┤                ├──────────────────────────┤
  │  UDP Broadcaster         │◄─ RLP 45871 ──►│  UDP Discovery           │
  │  TCP ConnectionManager   │◄─ Handshake ──►│  TCP ConnectionManager   │
  │  Capture → H.264 Encoder │── Video TCP ──►│  H.264 Decoder → OpenCV  │
  │  Input Receiver/Injector │◄─ Input TCP ───│  Input Capture/Streamer  │
  └──────────────────────────┘                └──────────────────────────┘
```

1. The host advertises its presence using UDP broadcast on port `45871`.
2. The client discovers available devices and initiates a TCP connection (`HELLO` / `HELLO_ACK` handshake).
3. Once connected, the host streams H.264-encoded screen frames and the client renders them in an OpenCV window.
4. Keyboard and mouse events captured while the remote screen window is focused are normalized and forwarded back to the host.

---

## Platform Support

| Platform | Screen Capture | Input Capture & Control | Notes |
| --- | --- | --- | --- |
| **Linux (X11)** | MSS | `evdev` / `uinput` & `pynput` | Requires membership in the `input` group |
| **Linux (Wayland)** | XDG Portal + PipeWire (GStreamer) | `evdev` / `uinput` | Requires approving the compositor's **Share** dialog |
| **Windows** | MSS | `pynput` | Run terminal as Administrator to control elevated windows |

### Prerequisites

- **Python 3.12+** (automatically handled by the installer scripts via `uv` if needed)
- **Same LAN** with UDP/TCP port **`45871`** permitted through your local firewall
- **Linux system packages** (installed automatically by `install.sh` on `apt`, `dnf`, and `pacman` systems):
  `libGL`, `libglib2`, `libevdev`, and `gstreamer` + `pipewire` (for Wayland capture)

---

## Installation

### Linux

```bash
curl -fsSL https://raw.githubusercontent.com/Sibsankar-de/rezen/main/install.sh | bash
```

After installation, open a new terminal or run `source ~/.bashrc` (or `~/.zshrc`) to pick up the `rezen` command.

<details>
<summary>Custom install directory &amp; Wayland permissions</summary>

```bash
REZEN_INSTALL_DIR=/opt/rezen REZEN_BIN_DIR=/usr/local/bin \
  curl -fsSL https://raw.githubusercontent.com/Sibsankar-de/rezen/main/install.sh | bash
```

The installer adds your user to the `input` group and configures udev rules for `/dev/uinput` and `/dev/input/event*` so Wayland keyboard and mouse capture/injection work cleanly. If you run Rezen outside the generated launcher before logging out and back in, run:

```bash
newgrp input
```

</details>

### Windows

Run in PowerShell:

```powershell
powershell -ExecutionPolicy Bypass -c "irm https://raw.githubusercontent.com/Sibsankar-de/rezen/main/install.ps1 | iex"
```

After installation, open a new terminal to pick up the `rezen` command. The installer creates a `rezen.cmd` launcher and preserves your configuration.

> **Updating:** Re-running the install command on either Linux or Windows automatically updates your existing installation to the latest version on `main`.

### Install from source

```bash
git clone https://github.com/Sibsankar-de/rezen.git
cd rezen
uv sync --no-dev
uv run rezen
```

---

## Usage

### Interactive Terminal UI

```bash
rezen
```

From the home screen, choose one of two roles:

- **Start Broadcasting** — advertise this device on the LAN and wait for an incoming connection to share your screen.
- **Discover Devices** — scan the LAN for broadcasting Rezen devices, select one, and start controlling its screen.

Press `Ctrl+Q` at any time to quit the TUI.

### Headless CLI Modes

**Broadcast your device without the TUI:**

```bash
rezen --start-broadcast
```

**Scan for other Rezen devices without the TUI:**

```bash
rezen --start-discover
```

Both headless modes run continuously until interrupted with `Ctrl+C`.

### CLI Reference

| Flag | Short | Default | Description |
| --- | --- | --- | --- |
| `--version` | `-v` | — | Show application version and exit |
| `--help` | `-h` | — | Show help message and exit |
| `--start-broadcast` | `-b` | `false` | Run as a headless LAN broadcaster |
| `--start-discover` | `-d` | `false` | Run as a headless LAN device scanner |
| `--interval` | `-i` | `2.0` (broadcast) / `3.0` (discover) | Seconds between broadcast heartbeats or discovery scans |
| `--timeout` | `-t` | `2.0` | Discovery scan timeout in seconds |

---

## Troubleshooting

<details>
<summary><strong>Devices don't see each other</strong></summary>

- Confirm both machines are on the same local subnet and not connected to a guest/public Wi-Fi network with **client isolation** enabled.
- Allow **UDP and TCP port `45871`** in your firewall (e.g., `ufw`, `firewalld`, or Windows Defender Firewall).
- Check `logs/rezen.log` for socket binding or broadcast errors.

</details>

<details>
<summary><strong>Remote screen is black on Linux (Wayland)</strong></summary>

- Approve the desktop portal **Share** prompt on the host machine when prompted.
- Ensure `gstreamer1.0-pipewire` (or your distro's equivalent) is installed.
- On older environments without portal support, switch to an X11 session (e.g., *Ubuntu on Xorg*) so MSS can read the framebuffer.

</details>

<details>
<summary><strong>Keyboard or mouse control doesn't work on Linux</strong></summary>

- Verify your user belongs to the `input` group (`id -nG`).
- Ensure the `uinput` kernel module is loaded (`ls -l /dev/uinput`).
- Re-run `install.sh` or log out and back in to refresh group permissions.

</details>

<details>
<summary><strong>Can't control elevated/admin windows on Windows</strong></summary>

- Launch your terminal as **Administrator** before running `rezen` on the host machine.

</details>

<details>
<summary><strong>Collecting debug logs</strong></summary>

Check `logs/rezen.log` for runtime details. When filing an issue, remove any sensitive details such as private IP addresses before sharing logs.

</details>

---

## Development

**Prerequisites:** Python 3.12+, [uv](https://docs.astral.sh/uv/), and Git.

```bash
git clone https://github.com/Sibsankar-de/rezen.git
cd rezen
uv sync
```

| Task | Command |
| --- | --- |
| Run Rezen | `uv run rezen` |
| Run tests | `uv run pytest` |
| Lint | `uv run ruff check .` |
| Format | `uv run ruff format .` |
| Type check | `uv run mypy src/` |

---

## Releases

Releases are automated via [GitHub Actions](.github/workflows/release.yml) and documented in [CHANGELOG.md](CHANGELOG.md). Pushing a version tag matching `v*` extracts that version's section from `CHANGELOG.md` as the release notes (falling back to GitHub auto-generated notes if missing), builds the wheel and source distribution, generates SHA-256 checksums, and creates or updates the GitHub Release:

```bash
git tag v0.1.0
git push origin v0.1.0
```

Pre-release tags containing a hyphen (e.g., `v0.2.0-beta.1`) are automatically marked as pre-releases.

---

## Security & Privacy

- All traffic stays on your local network — Rezen sends no telemetry and connects to no external servers.
- Rezen is intended for **trusted local networks** and machines you own or have explicit permission to access. Traffic is currently unencrypted on the LAN.

---

## Contributing

Contributions are welcome — bug fixes, features, docs, tests, and platform improvements are all appreciated!

- Read [CONTRIBUTING.md](CONTRIBUTING.md) for setup details, coding guidelines, and the PR workflow.
- Found a bug or have an idea? [Open an issue](https://github.com/Sibsankar-de/rezen/issues).

---

## License

Rezen is released under the [MIT License](LICENSE).

<div align="center">
  <sub>Built by <a href="https://github.com/Sibsankar-de">Sibsankar De</a></sub>
</div>
