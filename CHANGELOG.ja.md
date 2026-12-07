# 変更履歴 (Changelog)

[English](CHANGELOG.md) | **日本語**

PulseGuard のユーザー向け変更履歴です（RoamSwitch とは別シリーズ）。
パッケージ配布先: <https://lafine.net/linux/dl/pulseguard/>

---

## 0.1.0 (2026-12-07)

初回リリースです。Linux PC（再生 PC・日常利用マシン・自宅サーバー）向けのハードウェア予知保全・自律データ退避マイクロデーモン（`pulseguardd`）および CUI / TUI（`pulseguard` / `pulseguard-tui`）・GTK3 GUI ＋トレイアプリ（`pulseguard-app`）を公開しました。

- **追加: ハードウェア予知保全デーモン (`pulseguardd`)。** NVMe / SATA ストレージの SMART 寿命消耗率・24 時間ローリングのメディアエラー増分（`/var/lib/pulseguard/history.json`）・温度、バッテリー健康度・電圧降下・AC 電源断、CPU 温度・冷却ファン停止（`fan*_input` の 0 RPM）を監視し、減点式 `HealthScore`（0〜100、3 分間継続判定・10 分間ヒステリシス復帰）で評価します。
- **追加: 自律保護と緊急データ退避。** `DEGRADED` 時はバッテリー充電上限 80% ロックと CPU ガバナー `powersave` 切替（復帰時自動復元）、`CRITICAL` 時は非 zram スワップの `swapoff` と `rsync` による重要ディレクトリの緊急退避（`--delete` 禁止・追記更新のみ）を実行します。D-Bus ネイティブ通知（`notify-send` フォールバック）および `org.pulseguard.Daemon.StateChanged` シグナルにも対応しています。
- **追加: RoamSwitch 疎結合連携仕様。** `/run/pulseguard/status.json`（tmpfs 上のアトミック置換・`0644`・`schema_version: "1.0"`）により、同一ノード上の RoamSwitch と連携して Node Admission Control（並列数制限・受付停止）を行います。
- **追加: 3 モード UI・10 言語対応・更新確認。** ヘッドレス環境向けの CUI / TUI（`ratatui`、`SO_PEERCRED` 認可の `/run/pulseguard/control.sock`）、RoamSwitch Linux 版準拠の GTK 3.24 ウィンドウ（9 タブ＋ `ksni` トレイ）、`system` 自動追従を含む 10 言語（`ja`, `en`, `zh-Hans`, `zh-Hant`, `ko`, `de`, `fr`, `es`, `it`, `pt-PT`）、`https://lafine.net/linux/dl/pulseguard/latest.json` を参照する手動更新チェックに対応しました。
- **配布**: Debian 12 (`bookworm`, `glibc >= 2.34`) 環境でビルドした `amd64` / `arm64` の `.deb` および `.tar.gz`（`.sha256` 付き）、AUR `PKGBUILD` を <https://lafine.net/linux/dl/pulseguard/> で配布しています。
