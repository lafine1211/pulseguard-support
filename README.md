# PulseGuard Public Support & Release Notes

**English** | [日本語](README.ja.md)

**PulseGuard** is a hardware predictive care and autonomous data evacuation tool for Linux PCs, daily machines, and home servers.

- **User Manual (English)**: [MANUAL.md](MANUAL.md)
- **ユーザーマニュアル（日本語）**: [MANUAL.ja.md](MANUAL.ja.md)
- **Changelog (English)**: [CHANGELOG.md](CHANGELOG.md)
- **更新履歴（日本語）**: [CHANGELOG.ja.md](CHANGELOG.ja.md)

## Installation (Package Managers)

### Ubuntu / Debian / Linux Mint / Raspberry Pi OS (`apt`)

```bash
curl -fsSL https://lafine.net/linux/dl/pulseguard/apt/pulseguard-archive-keyring.asc \
  | sudo gpg --dearmor -o /usr/share/keyrings/pulseguard-archive-keyring.gpg
echo "deb [arch=amd64,arm64 signed-by=/usr/share/keyrings/pulseguard-archive-keyring.gpg] https://lafine.net/linux/dl/pulseguard/apt stable main" \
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

## Published Artifacts (`v0.1.2`)

- **Manifest**: <https://lafine.net/linux/dl/pulseguard/latest.json>
- **Debian / Ubuntu (`.deb`)**:
  - amd64 (`x86_64`): <https://lafine.net/linux/dl/pulseguard/pulseguard_0.1.2_amd64.deb>
  - arm64 (`aarch64`): <https://lafine.net/linux/dl/pulseguard/pulseguard_0.1.2_arm64.deb>
- **Tarball (`.tar.gz` / `.sha256`)**:
  - `x86_64`: <https://lafine.net/linux/dl/pulseguard/pulseguard-0.1.2-linux-x86_64.tar.gz> ([SHA256](https://lafine.net/linux/dl/pulseguard/pulseguard-0.1.2-linux-x86_64.tar.gz.sha256))
  - `aarch64`: <https://lafine.net/linux/dl/pulseguard/pulseguard-0.1.2-linux-aarch64.tar.gz> ([SHA256](https://lafine.net/linux/dl/pulseguard/pulseguard-0.1.2-linux-aarch64.tar.gz.sha256))
- **Arch Linux (`PKGBUILD`)**: <https://lafine.net/linux/dl/pulseguard/PKGBUILD>

> Note: This repository hosts public release notes and distribution links only (no source code).
