# Changelog

**English** | [日本語](CHANGELOG.ja.md)

User-facing release notes for PulseGuard.

---

## 0.1.2 (2026-12-08)

Added the official PulseGuard app & system tray icon and overhauled all `pulseguard-app` GUI tabs with live configuration visibility, inline IPC feedback, and built-in help.

- **Added: PulseGuard application icon & matching system tray icon.** Added SVG and transparent PNG icons (`48x48`, `128x128`, `256x256`, `512x512`, `scalable`), using the same icon for the app window, sidebar header, and `ksni` tray indicator.
- **Improved: comprehensive GUI (`pulseguard-app`) tabs, evacuation visibility & built-in Help.**
  - Dashboard, Storage, Power & Thermal, Evacuation (showing trigger timing, `watch_paths`, `destination`, and reachability), RoamSwitch (`/run/pulseguard/status.json` & detection state), and Help (quick guide, live diagnostics, and online manual button) now display actionable information both online and offline.
  - Added inline execution feedback for evacuation, dry-run, config reload, battery charge limit, and CPU powersave buttons.
- **Published artifacts (`0.1.2`)**:
  - APT repository guide: <https://lafine.net/linux/dl/pulseguard/apt/index.html>
  - RPM repository guide: <https://lafine.net/linux/dl/pulseguard/rpm/index.html>
  - Pacman repository guide: <https://lafine.net/linux/dl/pulseguard/arch/index.html>
  - `.deb` (`amd64`): <https://lafine.net/linux/dl/pulseguard/pulseguard_0.1.2_amd64.deb>
  - `.deb` (`arm64`): <https://lafine.net/linux/dl/pulseguard/pulseguard_0.1.2_arm64.deb>
  - `.tar.gz` (`x86_64`): <https://lafine.net/linux/dl/pulseguard/pulseguard-0.1.2-linux-x86_64.tar.gz> ([SHA256](https://lafine.net/linux/dl/pulseguard/pulseguard-0.1.2-linux-x86_64.tar.gz.sha256))
  - `.tar.gz` (`aarch64`): <https://lafine.net/linux/dl/pulseguard/pulseguard-0.1.2-linux-aarch64.tar.gz> ([SHA256](https://lafine.net/linux/dl/pulseguard/pulseguard-0.1.2-linux-aarch64.tar.gz.sha256))
  - `latest.json`: <https://lafine.net/linux/dl/pulseguard/latest.json>
  - Arch Linux `PKGBUILD`: <https://lafine.net/linux/dl/pulseguard/PKGBUILD>

## 0.1.1 (2026-12-08)

Completed the distribution packages so every official package (`.deb`, `.rpm`, `.pkg.tar.zst`, `.tar.gz`) bundles **all 4 binaries including TUI (`pulseguard-tui`) and GTK3 GUI + tray (`pulseguard-app`)**.

- **Added: all 4 binaries bundled (`pulseguardd`, `pulseguard`, `pulseguard-tui`, `pulseguard-app`).** Built inside Debian 12 (`bookworm`, `glibc >= 2.34`) with `libgtk-3-dev` for both `amd64` and `arm64`.
- **Added: desktop integration & automatic daemon startup.** Added `/usr/share/applications/pulseguard.desktop` alongside `/etc/xdg/autostart/pulseguard-app.desktop`, and enabled automatic `pulseguard.service` activation/start during `.deb`, `.rpm`, and `.pkg.tar.zst` installation when `systemd` is active.
- **Published artifacts (`0.1.1`)**:
  - APT repository guide: <https://lafine.net/linux/dl/pulseguard/apt/index.html>
  - RPM repository guide: <https://lafine.net/linux/dl/pulseguard/rpm/index.html>
  - Pacman repository guide: <https://lafine.net/linux/dl/pulseguard/arch/index.html>
  - `.deb` (`amd64`): <https://lafine.net/linux/dl/pulseguard/pulseguard_0.1.1_amd64.deb>
  - `.deb` (`arm64`): <https://lafine.net/linux/dl/pulseguard/pulseguard_0.1.1_arm64.deb>
  - `.tar.gz` (`x86_64`): <https://lafine.net/linux/dl/pulseguard/pulseguard-0.1.1-linux-x86_64.tar.gz> ([SHA256](https://lafine.net/linux/dl/pulseguard/pulseguard-0.1.1-linux-x86_64.tar.gz.sha256))
  - `.tar.gz` (`aarch64`): <https://lafine.net/linux/dl/pulseguard/pulseguard-0.1.1-linux-aarch64.tar.gz> ([SHA256](https://lafine.net/linux/dl/pulseguard/pulseguard-0.1.1-linux-aarch64.tar.gz.sha256))
  - `latest.json`: <https://lafine.net/linux/dl/pulseguard/latest.json>
  - Arch Linux `PKGBUILD`: <https://lafine.net/linux/dl/pulseguard/PKGBUILD>

## 0.1.0 (2026-12-07)

Initial release of PulseGuard — a Linux hardware predictive care and autonomous data evacuation daemon (`pulseguardd`) with CUI / TUI (`pulseguard`).

- **Added: hardware predictive care daemon (`pulseguardd`).** Monitors NVMe/SATA SMART wear level, 24h rolling media/reallocated error deltas (`/var/lib/pulseguard/history.json`), drive temperature, battery health, voltage drop, AC power loss, CPU temperature, and cooling fan stall (`fan*_input` at 0 RPM), evaluated with a penalty-based `HealthScore` (0–100, 3-minute sustain, 10-minute hysteresis recovery).
- **Added: autonomous mitigation and emergency evacuation.** On `DEGRADED`, locks battery charge threshold to 80% and switches the CPU governor to `powersave` (auto-restored on recovery). On `CRITICAL`, disables non-zram swap (`swapoff`) and runs `rsync` emergency evacuation (`--delete` strictly prohibited, append & update only). Supports native D-Bus notifications (`notify-send` fallback) and the `org.pulseguard.Daemon.StateChanged` signal.
- **Added: loose-coupled RoamSwitch integration.** Exposes atomic `/run/pulseguard/status.json` (`0644` on tmpfs, `schema_version: "1.0"`) for Node Admission Control when installed alongside RoamSwitch.
- **Added: CUI / TUI (`pulseguard`), 10-language support, and update checks.** Includes headless CUI/TUI (`ratatui`, `/run/pulseguard/control.sock` with `SO_PEERCRED` auth), 10 languages + `system` default (`ja`, `en`, `zh-Hans`, `zh-Hant`, `ko`, `de`, `fr`, `es`, `it`, `pt-PT`), and manual update checks against `https://lafine.net/linux/dl/pulseguard/latest.json`.
- **Published artifacts (`0.1.0`)**: Built on Debian 12 (`bookworm`, `glibc >= 2.34`) containing `pulseguardd` and `pulseguard` (`pulseguard-app` GTK3 GUI binary is not included in the `0.1.0` prebuilt distribution). Published as GPG-signed APT (`apt`), RPM (`dnf` / `zypper`), and Pacman (`pacman`) repositories.
  - APT repository guide: <https://lafine.net/linux/dl/pulseguard/apt/index.html>
  - RPM repository guide: <https://lafine.net/linux/dl/pulseguard/rpm/index.html>
  - Pacman repository guide: <https://lafine.net/linux/dl/pulseguard/arch/index.html>
  - `.deb` (`amd64`): <https://lafine.net/linux/dl/pulseguard/pulseguard_0.1.0_amd64.deb>
  - `.deb` (`arm64`): <https://lafine.net/linux/dl/pulseguard/pulseguard_0.1.0_arm64.deb>
  - `.tar.gz` (`x86_64`): <https://lafine.net/linux/dl/pulseguard/pulseguard-0.1.0-linux-x86_64.tar.gz> ([SHA256](https://lafine.net/linux/dl/pulseguard/pulseguard-0.1.0-linux-x86_64.tar.gz.sha256))
  - `.tar.gz` (`aarch64`): <https://lafine.net/linux/dl/pulseguard/pulseguard-0.1.0-linux-aarch64.tar.gz> ([SHA256](https://lafine.net/linux/dl/pulseguard/pulseguard-0.1.0-linux-aarch64.tar.gz.sha256))
  - `latest.json`: <https://lafine.net/linux/dl/pulseguard/latest.json>
  - Arch Linux `PKGBUILD`: <https://lafine.net/linux/dl/pulseguard/PKGBUILD>
