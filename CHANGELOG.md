# Changelog

**English** | [日本語](CHANGELOG.ja.md)

User-facing release notes for PulseGuard (an independent product series separate from RoamSwitch).
Package distribution: <https://lafine.net/linux/dl/pulseguard/>

---

## 0.1.0 (2026-12-07)

Initial release of PulseGuard — a lightweight Linux hardware predictive care and autonomous data evacuation daemon (`pulseguardd`) with CUI / TUI (`pulseguard` / `pulseguard-tui`) and GTK3 GUI + tray app (`pulseguard-app`).

- **Added: hardware predictive care daemon (`pulseguardd`).** Monitors NVMe/SATA SMART wear level, 24h rolling media/reallocated error deltas (`/var/lib/pulseguard/history.json`), drive temperature, battery health, voltage drop, AC power loss, CPU temperature, and cooling fan stall (`fan*_input` at 0 RPM), evaluated with a penalty-based `HealthScore` (0–100, 3-minute sustain, 10-minute hysteresis recovery).
- **Added: autonomous mitigation and emergency evacuation.** On `DEGRADED`, locks battery charge threshold to 80% and switches the CPU governor to `powersave` (auto-restored on recovery). On `CRITICAL`, disables non-zram swap (`swapoff`) and runs `rsync` emergency evacuation (`--delete` strictly prohibited, append & update only). Supports native D-Bus notifications (`notify-send` fallback) and the `org.pulseguard.Daemon.StateChanged` signal.
- **Added: loose-coupled RoamSwitch integration.** Exposes atomic `/run/pulseguard/status.json` (`0644` on tmpfs, `schema_version: "1.0"`) for Node Admission Control when installed alongside RoamSwitch.
- **Added: 3-mode UI, 10-language support, and update checks.** Includes headless CUI/TUI (`ratatui`, `/run/pulseguard/control.sock` with `SO_PEERCRED` auth), RoamSwitch Linux–aligned GTK 3.24 GUI (9 tabs + `ksni` tray), 10 languages + `system` default (`ja`, `en`, `zh-Hans`, `zh-Hant`, `ko`, `de`, `fr`, `es`, `it`, `pt-PT`), and manual update checks against `https://lafine.net/linux/dl/pulseguard/latest.json`.
- **Distribution**: `amd64` and `arm64` `.deb` packages, `.tar.gz` archives (`.sha256`), and AUR `PKGBUILD` built on Debian 12 (`bookworm`, `glibc >= 2.34`) are published at <https://lafine.net/linux/dl/pulseguard/>.
