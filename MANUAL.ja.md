# PulseGuard ユーザーマニュアル (日本語)

[English](MANUAL.md) | **日本語**

---

## 1. 動作要件・対応ディストリビューション

- **アーキテクチャ**: `amd64` (`x86_64`) / `arm64` (`aarch64`)
- **対応 OS**（`glibc >= 2.34` 環境）:
  - Ubuntu 22.04 / 24.04+、Debian 12+、Linux Mint、Raspberry Pi OS (64-bit)
  - Fedora、RHEL 9+ / AlmaLinux 9+ / Rocky Linux 9+
  - openSUSE Leap 15.6+ / Tumbleweed
  - Arch Linux / Manjaro / EndeavourOS
- **依存ツール**: `smartmontools`, `rsync`（デスクトップ通知には `libnotify-bin` / `libnotify`、GUI には GTK3 `libgtk-3-0` / `gtk3`）

---

## 2. インストール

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
# /etc/pacman.conf に以下を追記:
# [pulseguard]
# SigLevel = Required DatabaseRequired
# Server = https://lafine.net/linux/dl/pulseguard/arch/$arch
sudo pacman -Sy pulseguard
```

---

## 3. デーモン管理 (`pulseguardd`)

`v0.1.1` 以降のパッケージを導入すると、`systemd` が稼働している環境では `pulseguard.service` が自動的に有効化・起動されます。

```bash
# 稼働状態の確認
sudo systemctl status pulseguard

# 手動での起動・有効化（必要な場合）
sudo systemctl enable --now pulseguard

# 設定反映のための再起動
sudo systemctl restart pulseguard

# ログの確認
sudo journalctl -u pulseguard -f
```

---

## 4. GUI (`pulseguard-app`) の使い方

デスクトップ環境では、アプリケーションメニューの **PulseGuard** または端末から起動できます。ログイン時は自動起動（`/etc/xdg/autostart/pulseguard-app.desktop`）により `--minimized` でタスクバートレイへ常駐します。

```bash
# ウィンドウを開いて起動
pulseguard-app

# トレイ常駐（最小化）で起動
pulseguard-app --minimized
```

### タブ構成（9 タブ）
1. **Dashboard**: 総合 `HealthScore`（0〜100）、状態（`HEALTHY` / `DEGRADED` / `CRITICAL`）、劣化理由の一覧
2. **Storage**: NVMe / SATA ドライブの温度、SMART 寿命消耗率、メディアエラー増分
3. **Power & Thermal**: AC 電源、バッテリー健康度・充電制限、CPU 温度、ファン回転数
4. **Evacuation**: 緊急退避の設定状態、ドライラン / 緊急退避の実行
5. **RoamSwitch**: `/run/pulseguard/status.json` の連携ステータス確認
6. **Language**: 表示言語の切り替え（`system` 自動追従 ＋ 10 言語）
7. **Updates**: <https://lafine.net/linux/dl/pulseguard/latest.json> への手動アップデート確認、`pkexec` によるパッケージ更新実行
8. **About**: `pulseguard-app`・`pulseguardd` のバージョン、依存ツール状態表示
9. **Help**: 基本操作とトラブルシューティング案内

---

## 5. TUI (`pulseguard tui` / `pulseguard-tui`) の使い方

SSH 接続先やヘッドレスサーバでは、ターミナル上で対話型ダッシュボードを起動できます。

```bash
# CUI サブコマンド経由で起動
pulseguard tui

# 直接バイナリで起動（色なし・言語指定も可能）
pulseguard-tui --no-color --lang ja
```

### キー操作
| キー | 動作 |
| :--- | :--- |
| `r` | ステータスを即時再読込 |
| `d` | 緊急退避の **ドライラン**（実コピーなしで確認） |
| `e` | 緊急退避を実行（確認ダイアログで `y` / `Y` で実行） |
| `m` | 保護（バッテリー充電制限・CPU 省電力）の切り替え |
| `l` | 表示言語選択モーダルを開く（`↑`/`↓` または `j`/`k` で選択、`Enter` で確定、`Esc` で閉じる） |
| `q` / `Esc` | TUI を終了 |

---

## 6. CUI (`pulseguard`) コマンドリファレンス

```bash
# 現在のヘルススコア・劣化理由を表示（--json で JSON 出力）
pulseguard status [--json]

# 定期的にステータスを監視表示（既定 5 秒間隔）
pulseguard watch [--interval 5]

# 環境セルフチェック（smartctl / rsync / notify-send / sysfs / 退避先）
pulseguard doctor [--json]

# 緊急退避の実行 / ドライラン
pulseguard evacuate [--dry-run]

# 保護機能の個別制御
pulseguard mitigate status
pulseguard mitigate charge-limit on|off
pulseguard mitigate thermal on|off
pulseguard mitigate restore

# 設定再読込 / 表示言語変更
pulseguard config reload
pulseguard config lang <system|ja|en|zh-Hans|zh-Hant|ko|de|fr|es|it|pt-PT>

# アップデート確認・バージョン表示
pulseguard update check [--json]
pulseguard --version
```

---

## 7. 設定ファイル (`/etc/pulseguard/config.toml`)

設定ファイルがなくてもデフォルト値で動作しますが、**緊急退避先**を指定する場合は `/etc/pulseguard/config.toml` を編集して `sudo systemctl restart pulseguard` を実行します。

```toml
[general]
language = "system"         # system | ja | en | zh-Hans | zh-Hant | ko | de | fr | es | it | pt-PT
poll_interval_sec = 30      # /sys 監視・status.json 更新間隔（秒）
smart_interval_min = 60     # smartctl 監視間隔（分）

[mitigation]
auto_battery_charge_limit = true   # DEGRADED 時に充電上限 80% へ制限
auto_thermal_throttle = true       # 85℃超過（3分継続）で powersave へ切替

[evacuation]
enabled = true
watch_paths = ["Documents", "Desktop", "projects"]
destination = "/mnt/nas/pc-evacuation"   # または SSH: "backup@nas.local:/srv/evac/"
trigger_on_critical = true
```

> 緊急退避は `rsync` の `--delete` を**一切使用せず**、追記・更新のみで安全に退避します。

---

## 8. RoamSwitch 連携

同一ノードに RoamSwitch Server Edition (`roamswitch-server-daemon`) が導入されている場合、`/run/pulseguard/status.json` を通じて自動連携し、異常時の新規ワークロード制限（`DEGRADED` 時 1 並列 / `CRITICAL` 時受付拒否）および RoamSwitch の通知経路（通知履歴・Webhook・Telegram・Slack・Email 等）への転送が行われます。PulseGuard が未導入の環境では RoamSwitch 側は何も制約せず通常動作します。

---

## 9. アップデート・アンインストール

### アップデート
- **Ubuntu / Debian**: `sudo apt update && sudo apt install --only-upgrade pulseguard`
- **Fedora / RHEL / Alma**: `sudo dnf upgrade pulseguard`
- **openSUSE**: `sudo zypper refresh && sudo zypper update pulseguard`
- **Arch Linux**: `sudo pacman -Syu pulseguard`
- **GUI**: `pulseguard-app` の **Updates** タブから確認・適用できます。

### アンインストール
```bash
# Ubuntu / Debian
sudo apt remove pulseguard       # 設定 /etc/pulseguard/config.toml を残す場合
sudo apt purge pulseguard        # 設定も削除する場合

# Fedora / RHEL / Alma
sudo dnf remove pulseguard

# Arch Linux
sudo pacman -R pulseguard
```
