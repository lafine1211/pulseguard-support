# PulseGuard User Manual

**English** | [日本語](MANUAL.ja.md)

---

## 1. Requirements & Supported Distributions

- **Architectures**: `amd64` (`x86_64`) / `arm64` (`aarch64`)
- **Supported OS** (`glibc >= 2.34`):
  - Ubuntu 22.04 / 24.04+, Debian 12+, Linux Mint, Raspberry Pi OS (64-bit)
  - Fedora, RHEL 9+ / AlmaLinux 9+ / Rocky Linux 9+
  - openSUSE Leap 15.6+ / Tumbleweed
  - Arch Linux / Manjaro / EndeavourOS
- **Dependencies**: `smartmontools`, `rsync` (optional: `libnotify-bin` / `libnotify` for desktop notifications, GTK3 `libgtk-3-0` / `gtk3` for GUI)

---

## 2. Installation

### Ubuntu / Debian / Linux Mint / Raspberry Pi OS (`apt`)

```bash
curl -fsSL https://lafine.net/linux/dl/pulseguard/apt/pulseguard-archive-keyring.asc \
  | sudo gpg --dearmor -o /usr/share/keyrings/pulseguard-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/pulseguard-archive-keyring.gpg] https://lafine.net/linux/dl/pulseguard/apt stable main" \
  | sudo tee /etc/apt/sources.list.d/pulseguard.list
sudo apt update && sudo apt install pulseguard
```

### Fedora / RHEL 9+ / AlmaLinux 9+ / Rocky 9+ (`dnf`)

```bash
sudo rpm --import https://lafine.net/linux/dl/pulseguard/rpm/RPM-GPG-KEY-pulseguard
sudo curl -fsSL -o /etc/yum.repos.d/pulseguard.repo https://lafine.net/linux/dl/pulseguard/rpm/fedora/pulseguard.repo
sudo dnf install pulseguard
```

### openSUSE (`zypper`)

```bash
sudo rpm --import https://lafine.net/linux/dl/pulseguard/rpm/RPM-GPG-KEY-pulseguard
sudo zypper addrepo https://lafine.net/linux/dl/pulseguard/rpm/opensuse/pulseguard.repo
sudo zypper refresh && sudo zypper install pulseguard
```

### Arch Linux (`pacman`)

```bash
curl -fsSL https://lafine.net/linux/dl/pulseguard/arch/pulseguard-repo-signing-key.asc -o /tmp/pulseguard.asc
sudo pacman-key --add /tmp/pulseguard.asc
sudo pacman-key --lsign-key 8E337F932070475E3ED5558CD8F672BC4BA0E0AB
# Append to /etc/pacman.conf:
# [pulseguard]
# SigLevel = Required DatabaseRequired
# Server = https://lafine.net/linux/dl/pulseguard/arch/$arch
sudo pacman -Sy pulseguard
```

---

## 3. Daemon Management (`pulseguardd`)

Starting with `v0.1.1`, installing the package automatically enables and starts `pulseguard.service` when `systemd` is active.

```bash
# Check daemon status
sudo systemctl status pulseguard

# Enable and start manually (if needed)
sudo systemctl enable --now pulseguard

# Restart after editing /etc/pulseguard/config.toml
sudo systemctl restart pulseguard

# View live logs
sudo journalctl -u pulseguard -f
```

---

## 4. Using the Desktop GUI (`pulseguard-app`)

Launch **PulseGuard** from your desktop application menu or from a terminal. At login, `/etc/xdg/autostart/pulseguard-app.desktop` starts it minimized in the system tray (`--minimized`).

```bash
# Open the GUI window
pulseguard-app

# Start minimized in the system tray
pulseguard-app --minimized
```

### Tabs (9 Tabs)
1. **Dashboard**: Overall `HealthScore` (0–100), state (`HEALTHY` / `DEGRADED` / `CRITICAL`), active degradation reasons
2. **Storage**: NVMe / SATA drive temperatures, wear level, and media error deltas
3. **Power & Thermal**: AC state, battery health & charge threshold, CPU thermal zones, fan RPM
4. **Evacuation**: Evacuation status, dry-run, and manual emergency sync
5. **RoamSwitch**: Live `/run/pulseguard/status.json` integration status
6. **Language**: Switch between `system` default and 10 supported languages
7. **Updates**: Manual update check against <https://lafine.net/linux/dl/pulseguard/latest.json> and `pkexec` package upgrade
8. **About**: Versions of `pulseguard-app` and `pulseguardd`, plus dependency status
9. **Help**: Quick reference and troubleshooting tips

---

## 5. Using the Headless TUI (`pulseguard tui` / `pulseguard-tui`)

Ideal for SSH sessions and headless servers:

```bash
# Launch via CLI subcommand
pulseguard tui

# Or invoke the standalone TUI binary directly
pulseguard-tui --no-color --lang en
```

### Keybindings
| Key | Action |
| :--- | :--- |
| `r` | Refresh status immediately |
| `d` | Run evacuation **dry-run** (no files modified) |
| `e` | Trigger emergency evacuation (confirm with `y` / `Y`) |
| `m` | Toggle mitigations (battery charge threshold / thermal throttle) |
| `l` | Open language selector (`↑`/`↓` or `j`/`k` to move, `Enter` to apply, `Esc` to cancel) |
| `q` / `Esc` | Quit TUI |

---

## 6. CLI Reference (`pulseguard`)

```bash
# Show current health score and degradation reasons
pulseguard status [--json]

# Watch status periodically (default: 5 seconds)
pulseguard watch [--interval 5]

# Run environment self-check (smartctl, rsync, notify-send, sysfs, destination)
pulseguard doctor [--json]

# Run emergency evacuation or dry-run
pulseguard evacuate [--dry-run]

# Control mitigations
pulseguard mitigate status
pulseguard mitigate charge-limit on|off
pulseguard mitigate thermal on|off
pulseguard mitigate restore

# Reload daemon config or change UI language
pulseguard config reload
pulseguard config lang <system|ja|en|zh-Hans|zh-Hant|ko|de|fr|es|it|pt-PT>

# Check for updates and print versions
pulseguard update check [--json]
pulseguard --version
```

---

## 7. Configuration (`/etc/pulseguard/config.toml`)

PulseGuard works with zero configuration out of the box. To configure **emergency evacuation**, edit `/etc/pulseguard/config.toml` and run `sudo systemctl restart pulseguard`:

```toml
[general]
language = "system"         # system | ja | en | zh-Hans | zh-Hant | ko | de | fr | es | it | pt-PT
poll_interval_sec = 30      # Fast loop interval in seconds
smart_interval_min = 60     # Slow SMART polling interval in minutes

[mitigation]
auto_battery_charge_limit = true   # Lock charge threshold to 80% on DEGRADED
auto_thermal_throttle = true       # Switch CPU governor to powersave after 3m >85C

[evacuation]
enabled = true
watch_paths = ["Documents", "Desktop", "projects"]
destination = "/mnt/nas/pc-evacuation"   # Or SSH: "backup@nas.local:/srv/evac/"
trigger_on_critical = true
```

> Emergency evacuation uses `rsync` **without `--delete`** (append and update only) so destination files are never accidentally wiped.

---

## 8. RoamSwitch Integration

When installed alongside RoamSwitch Server Edition (`roamswitch-server-daemon`), RoamSwitch monitors `/run/pulseguard/status.json` to apply Node Admission Control (throttling concurrency on `DEGRADED`, rejecting new workloads on `CRITICAL` / `EVACUATING`) and relays hardware alerts to RoamSwitch's configured notification channels. When PulseGuard is not installed, RoamSwitch operates completely unrestricted.

---

## 9. Upgrading & Uninstalling

### Upgrade
- **Ubuntu / Debian**: `sudo apt update && sudo apt install --only-upgrade pulseguard`
- **Fedora / RHEL / Alma**: `sudo dnf upgrade pulseguard`
- **openSUSE**: `sudo zypper refresh && sudo zypper update pulseguard`
- **Arch Linux**: `sudo pacman -Syu pulseguard`
- **GUI**: Use the **Updates** tab in `pulseguard-app`.

### Uninstall
```bash
# Ubuntu / Debian
sudo apt remove pulseguard
sudo apt purge pulseguard        # Also removes /etc/pulseguard/config.toml

# Fedora / RHEL / Alma
sudo dnf remove pulseguard

# Arch Linux
sudo pacman -R pulseguard
```
