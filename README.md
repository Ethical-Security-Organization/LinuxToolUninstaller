<div align="center">

<img src="LinuxToolUninstaller/assets/logo.png" alt="Linux Tool Uninstaller Logo" width="180">

# Linux Tool Uninstaller

### Advanced Linux Application & Tool Removal Manager

**Detect • Analyze • Uninstall • Clean • Protect**

[![Version](https://img.shields.io/badge/Version-5.0-blue?style=for-the-badge)](https://github.com/ethical-tool/LinuxToolUninstaller)
[![Platform](https://img.shields.io/badge/Platform-Kali%20%7C%20Debian-orange?style=for-the-badge)](https://www.kali.org/)
[![Python](https://img.shields.io/badge/Python-3-blue?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

**A GUI-based Linux utility for finding user-installed applications and tools, removing unwanted software, and cleaning eligible leftovers while helping protect essential Kali Linux and Debian packages.**

</div>

---

## About

**Linux Tool Uninstaller** is a desktop utility developed by **Ethical Security**. It helps Linux users review applications and tools installed from different sources and manage their removal from one graphical interface.

The application can detect software from package managers and other installation locations, identify protected distribution packages, and scan for eligible leftover files after an uninstall operation.

## Features

- **Multi-source detection:** Checks APT packages, desktop applications, Flatpak, Snap, PIP/PIPX, NPM, GEM, Cargo, Go, AppImages, `/opt` programs, and Git-cloned tools.
- **Graphical interface:** Browse detected applications and tools in one place.
- **Custom tool detection:** Includes a filter for custom GitHub tools.
- **Protected packages:** Identifies Kali/Debian repository packages and marks protected entries.
- **Deep Scan:** Searches for eligible leftover configuration, cache, and launcher files.
- **Full Remove:** Offers automatic leftover scanning after supported removal operations.
- **Application icons:** Displays available application icons in the interface.
- **Search and filters:** Find tools by name, source, size, or protection status.
- **APT safety checks:** Simulates package removal before carrying out the operation.
- **Diagnostics:** Provides a built-in dependency and environment check.

## Screenshots

The application assets are stored in the repository. You can add screenshots here as the project develops.

## Requirements

- Kali Linux or another compatible Debian-based distribution
- Python 3
- `python3-tk`
- Root privileges for system-level installation and package removal

Some detection features depend on the relevant package managers and utilities being available on the system.

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/ethical-tool/LinuxToolUninstaller.git
```

### 2. Open the application directory

```bash
cd LinuxToolUninstaller-main/LinuxToolUninstaller
```

### 3. Install

```bash
sudo sh install.sh
```

The installer places the application in `/opt/linux-tool-uninstaller` and creates the `linux-tool-uninstaller` command.

### 4. Launch

```bash
linux-tool-uninstaller
```

## Run Without Installing

From the application directory:

```bash
cd LinuxToolUninstaller-main/LinuxToolUninstaller
chmod +x run.sh
./run.sh
```

Root permission may be requested for system-level package operations.

## Usage

1. Launch Linux Tool Uninstaller.
2. Allow the application to scan available installation sources.
3. Search or filter the detected entries.
4. Review the selected tool and its protection status.
5. Choose the required removal option and review the confirmation.
6. Use **DEEP SCAN** to look for eligible leftovers, or enable **FULL REMOVE** where appropriate.

**Important:** Review every removal confirmation carefully. Back up important data before removing software. No automated tool can guarantee protection on every customized Linux system.

## Filters

| Filter | Purpose |
|---|---|
| `APPS` | Desktop applications |
| `ALL` | All detected entries |
| `APT PKGS` | APT packages |
| `GITHUB-CUSTOM` | Custom GitHub tools |
| `PIP-NPM-GEM` | Python, Node.js, and Ruby packages |
| `PROTECTED` | Entries marked as protected |
| `> 100 MB` | Large applications and packages |

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl + F` | Search |
| `Ctrl + A` | Select all |
| `F5` | Refresh |
| Right-click | Open context menu |

## Commands

| Command | Description |
|---|---|
| `linux-tool-uninstaller` | Launch the application |
| `linux-tool-uninstaller --doctor` | Run diagnostics |
| `sudo sh /opt/linux-tool-uninstaller/uninstall_me.sh` | Uninstall the application |

## Safety Design

The project includes several safeguards intended to reduce the risk of removing essential system software:

- Kali/Debian repository packages are identified using package-origin information.
- Unverified package origins are treated conservatively as protected.
- Critical package names and patterns are blocked.
- APT removal is simulated before execution.
- The operation is aborted if the simulation indicates essential packages would be removed.
- Global `apt autoremove` is not used.
- Dpkg-owned files are excluded as deep-scan deletion candidates.

These safeguards reduce risk but do not replace user review. Check the selected entries and confirmation details before proceeding.

## Project Structure

```text
LinuxToolUninstaller-main/
├── LICENSE
├── README.md
├── logo.png
└── LinuxToolUninstaller/
    ├── README.md
    ├── linux_tool_uninstaller.py
    ├── install.sh
    ├── run.sh
    ├── uninstall_me.sh
    └── assets/
        ├── logo.png
        ├── logo_small.png
        └── splash.png
```

## Technology Stack

- **Python 3** — application logic
- **Tkinter** — graphical user interface
- **APT / DPKG** — Debian package management
- **Shell scripting** — installation and removal workflow

## Compatibility

Designed primarily for **Kali Linux** and compatible **Debian-based distributions**. Feature availability may vary depending on the package managers and utilities installed on the system.

## License

This project includes a `LICENSE` file. See that file for the applicable license terms.

---

<div align="center">

## Developed by Ethical Security

**Building practical tools for Linux and cybersecurity.**

[GitHub Organization](https://github.com/ethical-tool) · [Project Repository](https://github.com/ethical-tool/LinuxToolUninstaller)

</div>
