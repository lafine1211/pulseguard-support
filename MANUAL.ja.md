# PulseGuard ユーザーマニュアル (日本語)

[English](MANUAL.md) | **日本語**

この説明書は PulseGuard 0.2.0 の画面とコマンドに合わせています。

---

## 1. 動作要件・対応ディストリビューション

- **アーキテクチャ**: `amd64` (`x86_64`) / `arm64` (`aarch64`)
- **対応 OS**（`glibc >= 2.34` 環境）:
  - Ubuntu 22.04 / 24.04+、Debian 12+、Linux Mint、Raspberry Pi OS (64-bit)
  - Fedora、RHEL 9+ / AlmaLinux 9+ / Rocky Linux 9+
  - openSUSE Leap 15.6+ / Tumbleweed
  - Arch Linux / Manjaro / EndeavourOS
- **必須のツール**: `smartmontools`（ディスクの状態）、`rsync`（緊急退避）
- **あると使えるもの**:
  - `libnotify-bin` / `libnotify`: デスクトップ通知
  - GTK3（`libgtk-3-0` / `gtk3`）: GUI
  - `dmidecode`: 「パーツ情報」のメモリ
  - `pci.ids` / `hwdata`: デバイスの名前
  - `pkexec`（polkit）: GUI から管理者のパスワードで設定を変えるとき

---

## 2. インストール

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
# /etc/pacman.conf に以下を追記:
# [pulseguard]
# SigLevel = Required DatabaseRequired
# Server = https://lafine.net/linux/dl/pulseguard/arch/$arch
sudo pacman -Sy pulseguard
```

### 設定を変える人をグループに入れる

インストールすると `pulseguard` グループができます。このグループの人は、パスワードなしで GUI や `pulseguard` コマンドから設定を変えられます。グループに入っていない人は、変更のたびに管理者のパスワードを聞かれます。

0.2.6 から、初めてインストールしたときに、次の人をこのグループに入れます。グループに入ったことは、次にログインしたときから効きます。

- インストールした人 (`sudo` や `pkexec` で入れた人)
- そのときログインしている人のうち、管理者のグループ (`sudo`、`wheel`、`admin`) に入っている人

このグループの人は、緊急退避の実行や、メモリの検査のための再起動もできます。そのため、管理者でない人は自動では入れません。ほかの人を入れるときは、次のコマンドを実行します。

```bash
sudo usermod -aG pulseguard ユーザー名   # 実行後、その人がログインし直します
```

---

## 3. デーモン管理 (`pulseguardd`)

監視と保護と緊急退避は、root で動く常駐サービス `pulseguardd` が行います。`systemd` が動いている環境では、インストール時に自動で有効になり、起動します。

```bash
# 稼働状態の確認
sudo systemctl status pulseguard

# 手動での起動・有効化（必要な場合）
sudo systemctl enable --now pulseguard

# 設定ファイルを読み直す（再起動しない）
sudo systemctl reload pulseguard

# ログの確認
sudo journalctl -u pulseguard -f
```

`pulseguardd` を止めると、PulseGuard が変えた CPU ガバナーと充電上限を元に戻します。変えた状態は `/var/lib/pulseguard` に残すため、途中で再起動しても元に戻せます。「いつも充電を上限で止める」がオンのときは、PC を終了・再起動しても充電の上限を残します。

---

## 4. GUI (`pulseguard-app`) の使い方

アプリケーションメニューの **PulseGuard** か、端末の `pulseguard-app` で開きます。ログインすると自動で起動し、トレイ（タスクバー）に入ります。

```bash
pulseguard-app                  # ウィンドウを開いて起動
pulseguard-app --minimized      # トレイだけで起動（ログイン時と同じ）
pulseguard-app --page parts     # 指定したページを開いて起動
```

### 4.1 状態の見方

PulseGuard は 0 から 100 の点数と、次の 3 つの状態で表します。トレイのアイコンは状態に合わせて色が変わります。

| 状態 | トレイの色 | 意味 | PulseGuard が自動で行うこと |
| :--- | :--- | :--- | :--- |
| 正常 | 緑 | 問題は見つかっていません | なし |
| 注意 | 黄 | 劣化や高温など、気をつけたいことがあります | 電池の充電上限、CPU の省電力（「保護」の設定による） |
| 危険 | 赤 | 故障の恐れがあります | 緊急退避、壊れかけたディスクのスワップ停止 |

緊急退避の実行中は青、`pulseguardd` が動いていないときは灰色になります。トレイのメニューでは、ページを開く・緊急退避を実行する・保護を切り替える・言語を変える、の操作ができます。

トレイが表示されないデスクトップ（AppIndicator 拡張の無い GNOME など）では、ウィンドウを閉じると終了し、ログイン時の自動起動では何も表示しません。通知は `pulseguardd` が出すので、トレイが無くても届きます。GNOME でトレイを使うには、AppIndicator 拡張（Ubuntu では `gnome-shell-extension-appindicator`）を入れます。

### 4.2 ページ

1. **ダッシュボード**: 点数と状態、対応が必要なことと対処の方法、PulseGuard が行った保護、各部の状態
2. **ストレージ**: ディスクごとの残り寿命、温度、読めない場所の数、SMART の判定、使用時間、寿命の予測と見通し、ケーブルの通信エラー、ディスク自身の検査 (自己診断) の結果と、検査を始めるボタン
3. **電源・サーマル**: 電池の残量・劣化度・温度・充放電の回数、AC 電源、CPU の温度、ファンの回転数、CPU ガバナー
4. **PC 全体の記録**: カーネルの記録に出たディスクのエラー、ファイルシステムと空き容量、RAID、メモリ、PCIe、熱による CPU の速度低下、GPU、突然の電源断、電圧、時計の電池、USB、動いていないデバイス、メモリの検査 (memtest86+) の予約
5. **使用状況**: サービスとアプリごとの CPU とメモリの使い方、この PC の余裕、止めてよいサービス（4.9）
6. **保護**: 自動で行う保護の切り替えと、いま適用している保護、調べる間隔、ディスク自身の検査の予定、この PC の外への通知（4.7）
7. **緊急退避**: 退避の状態、退避先の確認、事前テスト、今すぐ緊急退避を実行、退避の設定
8. **パーツ情報**: 部品を交換するときの型番と規格（コピーできます）
9. **RoamSwitch連携**: RoamSwitch Server に正常と伝えているか、危険と伝えているか
10. **ヘルプ・診断**: 動作環境の診断と直し方、TUI を開く、説明書を開く
11. **言語設定**: 表示する言語（システムに従う ＋ 10 言語）と、通知の言語
12. **アップデート**: 最新版の確認と更新（ボタンを押したときだけ確認します）
13. **PulseGuardについて**: バージョン、ライセンス、プライバシー

パッケージの更新のあとで再起動が要るときは、ダッシュボードの上に知らせが出ます。

### 4.3 PulseGuard が見ているもの

- **ディスク**: SMART（1 時間ごと、異常があるときは 5 分ごと）。SSD の残り寿命、読めない場所の数、温度、SMART の総合判定、NVMe の警告と予備領域。代替を待っているセクタ、訂正できなかったセクタや読み取りなど、HDD と SSD の劣化の兆し。USB の外付けディスクも見ます。SD カードと eMMC は、eMMC の寿命と、読み書きのエラーを見ます。eMMC の寿命は 10% 刻みで返るので、「残り寿命 90-100%」のように幅で表示します。一般の SD カードは寿命を読めません。寿命の値を出さないディスク (Apple の SSD など) も、寿命は「読めません」と表示し、劣化の兆しで判定します。
- **カーネルの記録**: ディスクの読み書きエラー、ファイルシステムの読み取り専用への切り替わり、SATA の接続のやり直し、USB のディスクの UAS の中断とリセット、CPU・メモリのハードウェアエラー、USB の過電流、読み込めなかったファームウェア、ドライバの初期化の失敗、認識できなかった USB のデバイス。出たときに読み取り、次の確認（30 秒ごと）で判定に入れます。
- **電源と温度**（30 秒ごと）: 電池の残量・劣化度・温度・電圧、AC 電源、CPU と GPU の温度、ファンの回転数、熱による CPU の速度低下の回数、電圧センサーの警報。
- **メモリの圧縮**（30 秒ごと）: メモリが 8GB 以下の PC で、zram や zswap を使っているか、zram が小さすぎないか。使っていないときは、入れ方を示す注意を出します (点数は下げません)。deb パッケージは zram-tools を推奨パッケージにしていて、大きさが決められていないときは zram をメモリの半分まで使えるようにします。
- **記録の積み重ね**: 突然の電源断の回数（30 日）、SSD の寿命の予測、ケーブルの通信エラー（SMART 199）の増加、電池の残量の急な低下。
- **起動時**: マザーボードの時計が過去に戻っていないか（CMOS 電池切れ）。
- **ディスク自身の検査**: 短い検査を週 1 回（4.8）。
- **空き容量**: 書き込めるディスクのファイルシステムの空き（30 秒ごと）。
- **再起動が要るか**（10 分ごと）: apt と zypper の印、Fedora・RHEL の `needs-restarting -r`、新しいカーネルへの入れ替え。

動いていないデバイスは通知しますが、点数には入れません。対象はドライバが当たっていないデバイス、ドライバの初期化に失敗したデバイス、挿したのに認識されなかった USB のデバイスです。PCI・USB・i2c・HID・SDIO のデバイスを 30 秒ごとに調べ、根拠の行に対応するドライバの名前、エラー番号、読み込めなかったファームウェアを出します。

設定でドライバを止めたデバイス、読み込まれたドライバが使わなかったデバイス、指紋センサーのようにアプリが直接使うデバイスは通知せず、「PC 全体の記録」に灰色で出します。直さないと決めたデバイスは「PC 全体の記録」の **通知しない**、`pulseguard device mute <キー>`、TUI の設定の「通知しないデバイス」で通知から外せます。キーは `138a:003f` のような ID（メーカー:製品）か、認識できなかった USB の差し込み口（`usb 1-4`）です。外したデバイスも一覧には残り、**通知に戻す** で戻せます。

### 4.4 緊急退避を設定する

緊急退避は危険と判定したときに、大事なフォルダを別のディスクか SSH の先へ `rsync` で写します。最初はオフです。

1. 「緊急退避」ページの **退避先** に、別のディスクにあるフォルダを入れます。**フォルダを選ぶ** で選べます。例: `/media/<ユーザー名>/USBドライブ/backup`、`user@nas:/srv/evac`
2. **退避するフォルダ** を 1 行に 1 つ書きます。`Documents` のような名前は、ログインできる各ユーザーのホームの中で探します。`/` で始まるパスはそのまま写します。
3. **緊急退避を使う** をオンにして、**保存** を押します。
4. **退避先を確かめる** で、写せるかを確かめます。
5. **事前テスト (Dry Run)** で、何も写さずに試せます。

退避先には `<PC 名>/<ユーザー名>/` のフォルダを作って、その中へ写します。退避するファイルと同じディスクにあるフォルダは使えません。そのディスクが壊れると両方なくなるためです。USB ドライブをつないでいないときのマウント先のフォルダも、同じディスクとして断ります。

危険と判定したときに 1 回だけ自動で実行し、失敗したときは 30 分後にもう一度試します。`rsync` は `--delete` を使わず、追加と更新だけを行うので、退避先のファイルを消すことはありません。

**詳しい設定** では写さないもの（`.cache`、`node_modules` など）、対象のユーザー、SSH の秘密鍵を変えられます。SSH の退避先を使うときは、`pulseguardd` が root で動くため、root が読める鍵を指定します。最初に一度 `sudo ssh user@host` でつないで、相手のホスト鍵を登録してください。

緊急退避は危険と判定したときに写す最後の手段です。ふだんのバックアップには Déjà Dup（「バックアップ」）や Back In Time などのバックアップ ツールで、別のディスクへ定期的に保存してください。

### 4.5 保護を切り替える

「保護」ページで、次の自動の保護をオン・オフできます。オフにすると、その保護で変えた設定を元に戻します。

- **電池の充電上限を自動で設定**: 電池の劣化・高温・電圧の異常があり、AC 電源につながっているとき、充電を上限（既定 80%）で止めます。対応機種（ThinkPad、ASUS、Dell、Framework など）だけで使えます。
- **いつも充電を上限で止める**: 電池に異常がなくても、充電を上限で止めて電池の劣化を遅らせます。最初はオフです。オンにすると、電池で使える時間は短くなります。上限は 50〜100% で変えられます。外出の前などに満充電にしたいときは **今回だけ 100% まで充電** を押します。電源を抜くか、24 時間たつと、上限に戻ります。上限の % を選べず「長持ち」の切り替えだけがある機種では、止まる % は機種が決めます。
- **高温のとき CPU を省電力にする**: CPU が 85°C 以上を 3 分続けたとき、CPU ガバナーを `powersave` にします。正常に戻ると元に戻します。
- **壊れかけたディスクのスワップを止める**: ディスクに読めない場所が増えたときなど、ディスク上のスワップを止めます。メモリに収まる場合だけ止めます。
- **デスクトップに通知する**: 新しい問題が見つかったときに、ログインしている人の画面へ知らせます。危険な状態が続くときは 1 時間ごとに知らせます。

「保護」ページでは状態を調べる間隔（電源・温度は秒、SMART は分）も変えられます。変えるとすぐに反映します。

### 4.6 部品を交換する

「パーツ情報」ページに、機種、CPU、メモリの種類と空きスロットと最大容量、ディスクの接続と大きさ、電池の型番と設計容量、グラフィックス、ネットワークが出ます。**コピー** で一覧をクリップボードに写せます。シリアル番号は含めません。

ダッシュボードの対処の方法にも交換するときに見るとよい項目を書いています。例えば、ケーブルの通信エラーが増えたときはディスクではなく SATA ケーブルの交換を (USB でつないだディスクでは、ケースか変換アダプターの交換を)、時計が過去に戻るときはボタン電池（多くは CR2032）の交換を案内します。

USB の外付けディスクでは、ディスクの故障と接続の問題を分けて知らせます。読み書きエラーが出ていても、ディスク自身の SMART が健全なら、接続の側（ケースの変換チップ・ケーブル・給電）の可能性が高いと知らせ、ケーブル、差し込み口、ケースの順に確かめる手順を出します。UAS のドライバが中断とリセットを繰り返すときは、一部の USB-SATA 変換チップで知られた相性として知らせ、根拠の行に変換チップの USB ID と、`/etc/modprobe.d/disable-uas.conf` に書く行（`options usb-storage quirks=<USB ID>:u`）を出します。書いたあとは initramfs を作り直して再起動します。PulseGuard は設定を変えません。

### 4.7 この PC の外へ知らせる

画面のない PC（家庭のサーバーなど）では、デスクトップ通知が誰にも届きません。「保護」ページの **この PC の外への通知** で、注意と危険を次の先へ送れます。新しい理由が出たときと、危険が続くあいだは 1 時間ごとに送ります。題名の頭には、送った PC の名前と IP アドレスが付きます（例: `[old-pc 192.168.1.41] PulseGuard: 危険 (30/100)`）。

- **ntfy**: トピックの URL（例: `https://ntfy.sh/推測されにくい名前`）。スマートフォンの ntfy アプリで同じトピックを購読すると届きます。保護したトピックはアクセストークンも入れます。
- **Webhook**: 状態や理由を POST します。**Webhook の形式** が auto (既定) なら、ntfy の URL には平文で、ほかの宛先には JSON で送ります。ただし、問い合わせ (tpl や template) でテンプレートを有効にした ntfy の URL には JSON で送ります (ntfy はそのとき平文を受け付けません)。json なら JSON で、text なら題名と理由だけを平文で送ります。
- **メール**: SMTP サーバー（`smtps://サーバー:465` か `smtp://サーバー:587`）、送信元と送信先、ユーザー名とパスワード。暗号化できないサーバーには送りません。

**送る内容** で「注意と危険」か「危険だけ」を選びます。**テスト送信** で届くかを確かめられます（`pulseguard notify test` も同じ）。パスワードや URL は root だけが読める `/etc/pulseguard/notify.toml` に置き、`config.toml` には書きません。`pulseguard` グループに入っていない人の画面では、今の値は出ません。グループの人の画面でも、パスワードとトークンは「***」、URL は送り先のホスト名までで表示し、全体は root だけが読めます。変えたい項目だけを入力して保存すると、ほかの項目は今の値のまま残ります。

RoamSwitch Server (2.8.16 以降) が動いている PC で、Server が通知先へ確かに届けると確かめられたときは、状態の変化は RoamSwitch Server の通知先から届くので、同じ種類の通知先へは PulseGuard から送りません。Server にない種類の通知先、重大な状態が続くときの 1 時間ごとの再通知、再起動の知らせとテストは、PulseGuard が送ります。Server に通知先がない、メンテナンス期間中、Server の状況を確かめられないときは、PulseGuard が自分で送ります。いまどちらが送っているかは、このページ、TUI の通知の設定、`pulseguard status` に表示されます。

RoamSwitch Server 2.8.17 以降では、Server に入っている通知の調整役 (roamswitch-notify-hub) に、送る前にどちらが送るかを確かめます。同じディスクの故障の兆しと状態の変化は、同じ種類の通知先へ 1 回だけ届きます。調整役が動いていないときや答えないときは、PulseGuard が自分で送ります。

RoamSwitch Server 2.8.21 以降では、PulseGuard の通知を、Server の通知先 (Webhook、ntfy、Telegram、LINE) から送ってもらえます。届かなかったときは、Server の再送の仕組みで送り直します。Server が送れない種類の通知先と E メールは、PulseGuard が自分で送ります。Server が止まっているときや、2.8.20 以前のときは、これまでどおり PulseGuard がすべて自分で送ります。

RoamSwitch Server 2.8.22 以降と RoamSwitch Sensor 1.0.19 以降は、異常終了やゲートウェイの不通などを知らせるとき、PulseGuard がその少し前に記録したディスクとメモリの異常 (ファイルシステムの読み取り専用化、メモリのエラー、ディスクの読み書きのエラー) を、原因の候補として通知に並べます。PulseGuard は、これらが新しく現れたときに、通知の設定によらず調整役に記録します。調整役がないときは記録しません。

### 4.8 ディスクとメモリを検査する

**ディスク自身の検査（SMART の自己診断）**: ディスクが自分の表面を読んで確かめます。既定では短い検査（1〜2 分）を週 1 回行い、「保護」ページで月 1 回の長い検査も選べます。長い検査は大きなハードディスクで数時間かかり、その間は読み書きが少し遅くなります。電池で動いているときは始めず、異常が見つかったら危険と判定します。「ストレージ」ページのボタンか `pulseguard selftest /dev/sda` で、手動でも始められます。自己診断に対応していないディスクもあります。

**メモリの検査（memtest86+）**: 「PC 全体の記録」ページで、次の起動で 1 回だけ memtest86+ を起動するよう予約できます。今すぐ再起動して始めることも、予約を取り消すこともできます。OS が使っている部分も含めてメモリ全体を調べ、数十分から数時間、PC を使えません。結果は memtest86+ の画面にだけ出ます。1 周（Pass）終わってエラー（Errors）が 0 なら問題ありません。Esc キーで終えると再起動し、いつもの OS が起動します。GRUB を使う PC で、memtest86+ が入っているときに使えます（Ubuntu・Debian では `sudo apt install memtest86+`）。セキュアブートが有効なときは起動できません。

### 4.9 使用状況を見る

「使用状況」ページはサービスとアプリごとの CPU とメモリの使い方を 1 分ごとに記録し、7 日分の要約から次のことを示します。24 時間分たまると、止めてよいサービスを示します。

- この PC に余裕があるか（メモリと CPU の待ち、空きメモリ、スワップ）
- メモリと CPU を多く使っているもの
- 止めてよいサービス: 動いていて、使う機器や対象がないもの（プリンターの設定も印刷の記録もない PC の印刷サービス、アダプターのない Bluetooth、モデムのない ModemManager、Snap のアプリのない snapd、CPU を使っているファイル検索の索引作り）

それぞれに、止めるコマンドと元に戻すコマンドを添えます。PulseGuard が自動で止めることはありません。メモリはおおよその値です（複数のプロセスで共有している分を重ねて数えています）。

---

## 5. TUI (`pulseguard tui` / `pulseguard-tui`) の使い方

SSH の接続先や画面のないサーバーでは、端末で対話型の画面を使えます。

```bash
pulseguard tui
pulseguard-tui --no-color --lang ja
```

### キー操作

| キー | 動作 |
| :--- | :--- |
| `e` | 緊急退避を実行（確認で `y` を押すと実行） |
| `m` | 保護を元に戻す（CPU ガバナーと充電上限） |
| `f` | 今回だけ 100% まで充電（もう一度押すとやめる） |
| `r` | 設定ファイルを読み直す |
| `d` | 動作環境の診断を表示 |
| `s` | 設定（すべての項目。`↑`/`↓` で選び、`Enter` で変え、`s` で保存、`t` でテスト送信、`Esc` で閉じる） |
| `t` | メモリの検査（memtest86+）の予約 |
| `u` | 使用状況のレポート |
| `l` | 表示言語を選ぶ（`↑`/`↓` か `j`/`k` で選び、`Enter` で決定、`Esc` で閉じる） |
| `q` / `Esc` | TUI を終了 |

画面は 2 秒ごとに新しくなります。

---

## 6. CUI (`pulseguard`) コマンドリファレンス

設定を変えるコマンドは、root か `pulseguard` グループの人が実行できます。

```bash
# 状態、ディスクごとの値、対応が必要なこと（--json で JSON）
pulseguard status [--json]

# 状態を定期的に表示（既定 5 秒）
pulseguard watch [--interval 5]

# 動作環境の診断と直し方
pulseguard doctor [--json]

# 緊急退避: 今すぐ実行 / 試しに実行 / 退避先の確認
pulseguard evacuate
pulseguard evacuate --dry-run
pulseguard evacuate --check

# 設定の表示と変更
pulseguard config show [--json]
pulseguard config set evacuation.destination /media/backup
pulseguard config set evacuation.enabled true
pulseguard config set evacuation.watch_paths '["Documents","Pictures"]'
pulseguard config set-json '{"mitigation":{"charge_limit_pct":70}}'
pulseguard config reload
pulseguard config lang <system|ja|en|zh-Hans|zh-Hant|ko|de|fr|es|it|pt-PT>

# 保護の切り替え
pulseguard mitigate status
pulseguard mitigate charge-limit on|off
pulseguard mitigate charge-always on|off  # いつも充電を上限で止める
pulseguard mitigate charge-full on|off    # 今回だけ 100% まで充電する、またはやめる
pulseguard mitigate thermal on|off
pulseguard mitigate restore        # CPU ガバナーと充電上限を元に戻す

# ディスク自身の検査、メモリの検査、外への通知のテスト、使用状況
pulseguard selftest /dev/sda [short|long]
pulseguard memtest [status|schedule|reboot|cancel]
pulseguard notify test
pulseguard usage [--json]

# PulseGuard Manager のための報告と鍵(9 章)
pulseguard report
sudo pulseguard manager-access add '<Manager が表示する鍵>'
sudo pulseguard manager-access remove [--user]
sudo pulseguard manager-access show

# アップデート確認・バージョン表示
pulseguard update check [--json]
pulseguard --version
```

`pulseguard status` の終了コードは、正常が `0`、注意が `2`、危険または退避中が `3` です。

---

## 7. 設定ファイル (`/etc/pulseguard/config.toml`)

設定ファイルがなくても既定の値で動きます。パッケージの更新で、このファイルが置き換わることはなく、置き換えの確認も出ません (deb は 0.2.15 から)。GUI と `pulseguard config set` で変えた内容はこのファイルに保存されます。手で書き換えたときは `sudo systemctl reload pulseguard` で読み直します。書き間違いがあると、前の設定のまま動き、GUI と `pulseguard doctor` にその行を出します。

```toml
[general]
language = "system"            # system | ja | en | zh-Hans | zh-Hant | ko | de | fr | es | it | pt-PT
poll_interval_sec = 30         # 電源・温度の確認と status.json の更新の間隔（秒）
smart_interval_min = 60        # SMART を読む間隔（分）。異常時は 5 分
notify_desktop = true          # ログインしている人へデスクトップ通知

[storage]
selftest = "short_weekly"      # off | short_weekly | short_weekly_long_monthly

[mitigation]
auto_battery_charge_limit = true   # 電池に異常があり AC 接続中なら充電上限を設定
always_charge_limit = false        # 電池に異常がなくても、いつも充電を上限で止める
charge_limit_pct = 80              # 充電上限（50〜100）
auto_thermal_throttle = true       # 85°C 以上が 3 分続いたら powersave
auto_disable_disk_swap = true      # 壊れかけたディスクのスワップを止める

[evacuation]
enabled = false                    # 使うときは destination を必ず設定
watch_paths = ["Documents", "Desktop", "projects"]
destination = ""                   # 例: "/media/backup/pc-evacuation" / "backup@nas.local:/srv/evac"
trigger_on_critical = true         # 危険と判定したら自動で 1 回退避
users = []                         # 空 = UID 1000 以上のログインできる全員
exclude = [".cache", "node_modules", "target", ".local/share/Trash"]
# ssh_identity = "/root/.ssh/id_ed25519"
```

この PC の外への通知の設定（4.7）は、root だけが読める `/etc/pulseguard/notify.toml` に分けて保存します。

---

## 8. RoamSwitch 連携

同じ PC に RoamSwitch Server Edition (`roamswitch-server-daemon`) が入っていると、`/run/pulseguard/status.json` を通じて連携します。状態が注意・危険・退避中に変わったときと正常に戻ったときに、RoamSwitch Server が出来事の記録に残し、RoamSwitch の通知経路（通知履歴・Webhook・Telegram・Slack・Email 等）へ知らせます。

`status.json` の更新が調べる間隔の 3 倍（標準で 90 秒）を超えて止まったとき（`pulseguardd` が止まったとき）は、RoamSwitch Server は PulseGuard が応答しないものとして知らせます。PulseGuard が入っていない PC では、RoamSwitch Server は何も知らせません。

---

## 9. 複数の PC を 1 画面で見る (PulseGuard Manager)

PulseGuard Manager は、何台もの PC の PulseGuard を 1 つの Web ページで見るための別のパッケージです。常に動いている Linux の PC 1 台に入れます。見たい各 PC には PulseGuard 0.2.29 以降と sshd が要ります。

### 入れる

2 章のリポジトリから入れます。

```bash
sudo apt install pulseguard-manager      # Ubuntu / Debian
sudo dnf install pulseguard-manager      # Fedora / RHEL / Alma
sudo zypper install pulseguard-manager   # openSUSE
sudo pacman -S pulseguard-manager        # Arch Linux
```

入れるとサービス `pulseguard-manager` が動き、画面が `http://127.0.0.1:8740` で待ち受けます。

### 使い始める

```bash
# 1. 画面に入るアカウントを作る(パスワードは 2 回たずねられます)
sudo -u pulseguard-manager pulseguard-manager user add admin

# 2. 見たい各 PC で動かす 1 行を表示する(画面の「マシンの登録」にも出ます)
sudo -u pulseguard-manager pulseguard-manager access
#    表示された行を、各 PC で 1 回実行します:
#    sudo pulseguard manager-access add 'ssh-ed25519 AAAA... pulseguard-manager@...'
```

3. 画面の「マシンの登録」で、各 PC の名前、アドレス、SSH のポートを入れます。表示された鍵の指紋が、その PC の `sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` と同じことを確かめてから登録します。

### ほかの PC から開く

画面は、既定ではこの PC の中(127.0.0.1)だけで待ち受けます。ほかの PC のブラウザから開くときは、次のどちらかを使います。

```bash
# Tailscale を使うとき(この PC で 1 回)
sudo tailscale serve --bg --https=443 http://127.0.0.1:8740

# SSH のトンネルを使うとき(開く側の PC で)
ssh -N -L 8740:127.0.0.1:8740 <Manager の PC>
#   → ブラウザで http://localhost:8740 を開く
```

### できること

- **マシン一覧**: 1 台ずつカードで表示し、自動で更新します。状態、健康度とその 24 時間の推移、CPU とディスクの温度、ディスクの寿命と寿命の見通し、いちばん重い理由が出ます。表の表示にも切り替えられます。
- **詳細**: 各 PC の理由と対処、ストレージ(SMART の細目を含む)、電源、温度、退避の状態、カーネルの記録の数(ディスクの I/O エラー、USB の切断など)、自動の対策の状態、部品の一覧、再起動待ちとメモリーの検査、使用量。再起動待ちは一覧のカードにも出ます(再起動待ち、メモリーの検査、使用量は、各 PC の PulseGuard 0.2.33 以降で出ます)。
- **推移のグラフ**: 各 PC の画面で、健康度、ディスクの残り寿命、CPU とディスクの温度を、7 日、30 日、90 日のグラフで見られます。日ごとの値は表でも見られます。
- **CSV**: 一覧の「CSV で保存」で、表計算ソフトで開けるファイルを保存します。
- **作業中の通知の停止**: 部品の交換や再起動の間、各 PC の画面で時間を決めて、その PC についての Manager の通知を止められます。状態とイベントの記録は続きます。時間が来ると自動で元に戻り、まだ知らせていない異常があれば知らせます。PC の PulseGuard が自分で出す通知は止まりません。
- **登録内容の変更**: 各 PC の画面で、名前、アドレス、SSH のポート、タグを変えられます。アドレスかポートを変えたときは、登録と同じく、新しい接続先の鍵の指紋を確かめてから保存します。
- **イベント**: 状態が変わった日時の一覧。
- **通知**: 状態が悪くなったとき、戻ったとき、応答がなくなったとき、SSH の鍵が変わったときに知らせます。通知先は PulseGuard 本体と同じ ntfy、Webhook、メールと、Telegram、LINE です。「設定」で入力して「試しに送る」で確かめられます。
- **アカウント**: 管理者(マシンの登録と設定の変更ができる)と閲覧だけ。「設定」で足す、変える、消すことができます。

### 各 PC の設定を Manager から変える

各 PC の設定のうち 7 項目は、その PC の root が許したときだけ、Manager の PC の画面から変えられます。各 PC に PulseGuard 0.2.33 以降が要ります（「いつも充電を上限で止める」は 0.2.43 以降）。

```bash
# 各 PC で許す(やめるときは deny-settings)
sudo pulseguard manager-access allow-settings
```

- 変えられるのは、充電の上限(電池に異常があるときに使うか、いつも使うか、50〜100%)、熱いときの CPU の抑制、ディスクのスワップを止める設定、SMART を調べる間隔(5〜1440 分)、通知しない機器の 7 項目だけです。
- 通知の宛先、緊急バックアップの保存先、言語などは変えられません。Manager が乗っ取られても、宛先を書き換えて情報を外へ送ることはできません。
- 変更は、その PC の PulseGuard が確かめ直してから反映し、その PC の画面と記録に残します。

### 安全の設計

- 各 PC には、Manager の鍵でアカウント `pgmon` として SSH で入ります。この鍵で動かせるのは `pulseguard report` だけで、シェル、端末、転送はできません。設定の変更を許した PC でも、`pgmon` は設定ファイルに書けず、変更の依頼を置くことだけができます。`pgmon` のホームと鍵のファイルは root のもので、`pgmon` は書き換えられません。
- 各 PC に新しい待ち受けは増えず、各 PC から外へ送るものも増えません。
- Manager の画面は、IP アドレス、localhost、Tailscale の名前、この PC の名前、設定した画面のアドレスで開いたときだけ応えます。

### やめる

```bash
# 各 PC で、Manager の鍵を外す(--user で pgmon のアカウントも消す)
sudo pulseguard manager-access remove --user

# Manager の PC で
sudo apt remove pulseguard-manager       # 記録と鍵は /var/lib/pulseguard-manager に残ります
```

---

## 10. アップデート・アンインストール

### アップデート
- **Ubuntu / Debian**: `sudo apt update && sudo apt install --only-upgrade pulseguard`
- **Fedora / RHEL / Alma**: `sudo dnf upgrade pulseguard`
- **openSUSE**: `sudo zypper refresh && sudo zypper update pulseguard`
- **Arch Linux**: `sudo pacman -Syu pulseguard`
- **GUI**: 「アップデート」ページから確認・適用できます。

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

---

## 11. 困ったときは

- **画面に「pulseguardd が動いていません」と出る**: `sudo systemctl enable --now pulseguard` を実行します。理由は `sudo journalctl -u pulseguard` で見られます。
- **ストレージに「ディスクの状態を読めていません」と出る**: `smartmontools` を入れます。仮想マシンではディスクの SMART は読めません。
- **「PC 全体の記録」に「カーネルの記録を読めません」と出る**: `pulseguardd` を root で動かしてください（パッケージの `pulseguard.service` は root で動きます）。
- **設定を変えるたびにパスワードを聞かれる**: 2 章のとおり `pulseguard` グループに入ります。
- 足りないものと直し方は「ヘルプ・診断」ページの診断か `pulseguard doctor` で確かめられます。
