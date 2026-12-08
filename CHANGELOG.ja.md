# 変更履歴 (Changelog)

[English](CHANGELOG.md) | **日本語**

PulseGuard のユーザー向け変更履歴です。

---

## 0.1.2 (2026-12-08)

アプリアイコン・タスクトレイアイコンの追加と、GUI (`pulseguard-app`) 全タブの表示・操作フィードバック・組み込みヘルプの大幅拡充を行いました。

- **追加: PulseGuard アプリアイコン & タスクトレイアイコン対応。** 盾＋パルス波形の SVG / 透過 PNG アイコン（`48x48`, `128x128`, `256x256`, `512x512`, `scalable`）を追加し、ウィンドウアイコン・サイドバー・タスクトレイアイコンを同一アイコンで統一しました。
- **改善: GUI (`pulseguard-app`) 全タブの情報表示・退避設定可視化・組み込みヘルプ追加。**
  - デーモン稼働中・停止中どちらでも、Dashboard / Storage / Power & Thermal / Evacuation（退避の発動タイミング・`watch_paths`・`destination` 到達性）/ RoamSwitch（`/run/pulseguard/status.json` と RoamSwitch 検出状況）/ Help（クイックガイド・環境診断・オンラインマニュアルリンク）を表示するようにしました。
  - 緊急退避・ドライラン・設定再読込・バッテリー充電制限・CPU 省電力切替ボタンの実行結果を GUI 内に直接フィードバック表示します。
- **配布物 (`0.1.2`)**:
  - APT リポジトリ案内: <https://lafine.net/linux/dl/pulseguard/apt/index.html>
  - RPM リポジトリ案内: <https://lafine.net/linux/dl/pulseguard/rpm/index.html>
  - Pacman リポジトリ案内: <https://lafine.net/linux/dl/pulseguard/arch/index.html>
  - `.deb` (`amd64`): <https://lafine.net/linux/dl/pulseguard/pulseguard_0.1.2_amd64.deb>
  - `.deb` (`arm64`): <https://lafine.net/linux/dl/pulseguard/pulseguard_0.1.2_arm64.deb>
  - `.tar.gz` (`x86_64`): <https://lafine.net/linux/dl/pulseguard/pulseguard-0.1.2-linux-x86_64.tar.gz> （[SHA256](https://lafine.net/linux/dl/pulseguard/pulseguard-0.1.2-linux-x86_64.tar.gz.sha256)）
  - `.tar.gz` (`aarch64`): <https://lafine.net/linux/dl/pulseguard/pulseguard-0.1.2-linux-aarch64.tar.gz> （[SHA256](https://lafine.net/linux/dl/pulseguard/pulseguard-0.1.2-linux-aarch64.tar.gz.sha256)）
  - `latest.json`: <https://lafine.net/linux/dl/pulseguard/latest.json>
  - Arch Linux `PKGBUILD`: <https://lafine.net/linux/dl/pulseguard/PKGBUILD>

## 0.1.1 (2026-12-08)

配布パッケージ構成を拡充し、すべての公式パッケージ（`.deb` / `.rpm` / `.pkg.tar.zst` / `.tar.gz`）に **TUI (`pulseguard-tui`) と GTK3 GUI＋トレイ (`pulseguard-app`) を含む全 4 バイナリ** を同梱しました。

- **追加: 全 4 バイナリ同梱 (`pulseguardd`, `pulseguard`, `pulseguard-tui`, `pulseguard-app`)。** Debian 12 (`bookworm`, `glibc >= 2.34`) コンテナに `libgtk-3-dev` を導入し、`amd64` / `arm64` 両アーキテクチャで全 4 バイナリをビルド・同梱しました。
- **追加: デスクトップ統合とデーモン自動起動。** アプリケーションメニュー用 `/usr/share/applications/pulseguard.desktop` と自動起動 `/etc/xdg/autostart/pulseguard-app.desktop` を同梱し、`.deb` / `.rpm` / `.pkg.tar.zst` 導入時に systemd 稼働環境では `pulseguard.service` を自動有効化・起動します。
- **配布物 (`0.1.1`)**:
  - APT リポジトリ案内: <https://lafine.net/linux/dl/pulseguard/apt/index.html>
  - RPM リポジトリ案内: <https://lafine.net/linux/dl/pulseguard/rpm/index.html>
  - Pacman リポジトリ案内: <https://lafine.net/linux/dl/pulseguard/arch/index.html>
  - `.deb` (`amd64`): <https://lafine.net/linux/dl/pulseguard/pulseguard_0.1.1_amd64.deb>
  - `.deb` (`arm64`): <https://lafine.net/linux/dl/pulseguard/pulseguard_0.1.1_arm64.deb>
  - `.tar.gz` (`x86_64`): <https://lafine.net/linux/dl/pulseguard/pulseguard-0.1.1-linux-x86_64.tar.gz> （[SHA256](https://lafine.net/linux/dl/pulseguard/pulseguard-0.1.1-linux-x86_64.tar.gz.sha256)）
  - `.tar.gz` (`aarch64`): <https://lafine.net/linux/dl/pulseguard/pulseguard-0.1.1-linux-aarch64.tar.gz> （[SHA256](https://lafine.net/linux/dl/pulseguard/pulseguard-0.1.1-linux-aarch64.tar.gz.sha256)）
  - `latest.json`: <https://lafine.net/linux/dl/pulseguard/latest.json>
  - Arch Linux `PKGBUILD`: <https://lafine.net/linux/dl/pulseguard/PKGBUILD>

## 0.1.0 (2026-12-07)

初回リリースです。Linux 向けのハードウェア予知保全・自律データ退避デーモン（`pulseguardd`）および CUI / TUI（`pulseguard`）を公開しました。

- **追加: ハードウェア予知保全デーモン (`pulseguardd`)。** NVMe / SATA ストレージの SMART 寿命消耗率・24 時間ローリングのメディアエラー増分（`/var/lib/pulseguard/history.json`）・温度、バッテリー健康度・電圧降下・AC 電源断、CPU 温度・冷却ファン停止（`fan*_input` の 0 RPM）を監視し、減点式 `HealthScore`（0〜100、3 分間継続判定・10 分間ヒステリシス復帰）で評価します。
- **追加: 自律保護と緊急データ退避。** `DEGRADED` 時はバッテリー充電上限 80% ロックと CPU ガバナー `powersave` 切替（復帰時自動復元）、`CRITICAL` 時は非 zram スワップの `swapoff` と `rsync` による重要ディレクトリの緊急退避（`--delete` 禁止・追記更新のみ）を実行します。D-Bus ネイティブ通知（`notify-send` フォールバック）および `org.pulseguard.Daemon.StateChanged` シグナルにも対応しています。
- **追加: RoamSwitch 疎結合連携仕様。** `/run/pulseguard/status.json`（tmpfs 上のアトミック置換・`0644`・`schema_version: "1.0"`）により、同一ノード上の RoamSwitch と連携して Node Admission Control（並列数制限・受付停止）を行います。
- **追加: CUI / TUI (`pulseguard`)・10 言語対応・更新確認。** ヘッドレス環境向けの CUI / TUI（`ratatui`、`SO_PEERCRED` 認可の `/run/pulseguard/control.sock`）、`system` 自動追従を含む 10 言語（`ja`, `en`, `zh-Hans`, `zh-Hant`, `ko`, `de`, `fr`, `es`, `it`, `pt-PT`）、`https://lafine.net/linux/dl/pulseguard/latest.json` を参照する手動更新チェックに対応しました。
- **配布物 (`0.1.0`)**: Debian 12 (`bookworm`, `glibc >= 2.34`) 環境でビルドした `pulseguardd` と `pulseguard` を同梱しています（`pulseguard-app` GTK3 GUI バイナリは `0.1.0` のビルド済み配布物には含まれていません）。GPG 署名付き APT (`apt`) / RPM (`dnf`, `zypper`) / Pacman (`pacman`) リポジトリとして公開しています。
  - APT リポジトリ案内: <https://lafine.net/linux/dl/pulseguard/apt/index.html>
  - RPM リポジトリ案内: <https://lafine.net/linux/dl/pulseguard/rpm/index.html>
  - Pacman リポジトリ案内: <https://lafine.net/linux/dl/pulseguard/arch/index.html>
  - `.deb` (`amd64`): <https://lafine.net/linux/dl/pulseguard/pulseguard_0.1.0_amd64.deb>
  - `.deb` (`arm64`): <https://lafine.net/linux/dl/pulseguard/pulseguard_0.1.0_arm64.deb>
  - `.tar.gz` (`x86_64`): <https://lafine.net/linux/dl/pulseguard/pulseguard-0.1.0-linux-x86_64.tar.gz> （[SHA256](https://lafine.net/linux/dl/pulseguard/pulseguard-0.1.0-linux-x86_64.tar.gz.sha256)）
  - `.tar.gz` (`aarch64`): <https://lafine.net/linux/dl/pulseguard/pulseguard-0.1.0-linux-aarch64.tar.gz> （[SHA256](https://lafine.net/linux/dl/pulseguard/pulseguard-0.1.0-linux-aarch64.tar.gz.sha256)）
  - `latest.json`: <https://lafine.net/linux/dl/pulseguard/latest.json>
  - Arch Linux `PKGBUILD`: <https://lafine.net/linux/dl/pulseguard/PKGBUILD>
