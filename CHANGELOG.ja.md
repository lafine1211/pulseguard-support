# 変更履歴 (Changelog)

[English](CHANGELOG.md) | **日本語**

PulseGuard のユーザー向け変更履歴です。

---

## 0.2.36 (2026-12-21)

- ディスクの「読めない・代替済みの場所」が増えたとき、増えた時点から 24 時間は「増えた」と出し続けるようにしました。これまでは、直前の 24 時間の窓の終わりに増えると、短い間で表示が消えていました。
- SATA ディスクの「読めない・代替済みの場所」で、合計の横に内訳を出すようにしました。「1(代替済み 1、代替待ち 0、読めなかった 0)」の形で、SMART の 5・197・198 の値です。画面、`pulseguard` のコマンドの出力、PulseGuard Manager の Web の表に出ます。文は 10 言語で表示します。

## 0.2.35 (2026-12-20)

- メモリーの圧縮(zram)の案内を、状態に合わせて分けるようにしました。これまでは zram が動いているかだけを見ていたため、zram-tools を入れた直後で、まだ動き出していないときも「sudo apt install zram-tools で入ります」と案内していました。入っていて動いていないときは `sudo systemctl start zramswap`、有効になっていないときは `sudo systemctl enable --now zramswap`、入っていないときだけ入れ方を案内します。zram-generator を使っているときも、その状態に合うコマンドを案内します。ほかの方法で zram を設定しているときは、案内を出しません。
- ディスクの摩耗の案内でも、zram-tools が入っていて動いていないときのコマンドを示すようにしました。

## 0.2.34 (2026-12-20)

- `pulseguard manager-access` の表示を、シェルの言語に合わせて 10 言語で出すようにしました。`allow-settings` と `show` では、Manager が変えられる 6 項目のそれぞれに説明を付けます。
- `pulseguard manager-access show` が、設定の変更を許可しているときも「`pulseguard report --json` だけ」と表示していたのを直しました。許可していないときは「読むだけ」、許可しているときは「レポートを読み、下の設定だけを変えられる」と表示します。サービス `pulseguard-manager` とパッケージの説明からも、「読むだけ」の言い方を外しました。

## 0.2.33 (2026-12-20)

- PulseGuard Manager で、登録したマシンの名前、接続先、SSH のポート、タグを、マシンの画面から変えられるようにしました。接続先かポートを変えたときは、登録のときと同じく、新しい接続先の SSH の鍵を照らし合わせてから保存します。
- PulseGuard Manager のマシンの画面に、SMART の細目、カーネルの記録の数(ディスクの I/O エラー、USB の切断など)、自動の対策の状態、部品の一覧、再起動待ちとメモリーの検査、使用量を出すようにしました。再起動待ちは一覧のカードにも出ます。マシンが送った内容の全文(JSON)は表示しなくなりました。
- `pulseguard report` が、再起動待ち、メモリーの検査、使用量の報告も返すようにしました。Manager でこれらを見るには、各マシンの PulseGuard も 0.2.33 に上げてください。
- 各マシンの root が `sudo pulseguard manager-access allow-settings` で許したときだけ、PulseGuard Manager からそのマシンの 6 項目の設定を変えられるようにしました。変えられるのは、充電の上限(使うかどうかと 50〜100%)、熱いときの CPU の抑制、ディスクのスワップを止める設定、SMART を調べる間隔(5〜1440 分)、通知しない機器です。通知の宛先、緊急バックアップの保存先、言語などは変えられません。変更は、そのマシンの PulseGuard が確かめ直してから反映し、そのマシンの画面と記録に残します。止めるときは `sudo pulseguard manager-access deny-settings` を実行します。

## 0.2.32 (2026-12-20)

- `pulseguard-manager user add` で、パスワードの入力欄に必要な文字数(12 文字以上)を表示するようにしました。短いときは 1 回目の入力のすぐあとにエラーを出し、アカウントを作っていないことを書き添えます。2 回の入力が一致しないとき、アカウント名に使えない文字があるときも同じです。これらの文は、シェルの言語に合わせて 10 言語で表示します。

## 0.2.31 (2026-12-20)

- PulseGuard Manager に Chrome でログインできず、「管理の権限が要る操作か、ページを開いてから時間がたちすぎています」と表示していたのを直しました。ページの設定のため、Chrome が自分のページから送るフォームの送り元を空にしていて、Manager がそれを別のサイトからのフォームとして断っていました。これからは、自分のページからのフォームに送り元が付きます。別のサイトへ URL を渡さない点は変わりません。

## 0.2.30 (2026-12-19)

- `sudo pulseguard manager-access remove --user` で、アカウント `pgmon` を消しても、ホームのフォルダ `/var/lib/pgmon` が残り、「could not be removed」と表示していたのを直しました。アカウントを消したあとに、ホームのフォルダも消します(0.2.29 で、`pgmon` が自分の鍵を書き換えられないようホームを root のものにしたため、`userdel` がホームの削除を断っていました)。

## 0.2.29 (2026-12-19)

- 新しく **PulseGuard Manager**(パッケージ `pulseguard-manager`)を出しました。何台もの PC の PulseGuard を、1 つの Web ページで見られます。使い方はマニュアルの 9 章にあります。
  - 常に動いている Linux の PC 1 台に入れます。各 PC には SSH で問い合わせます。Manager の鍵で動かせるのは `pulseguard report` だけで、各 PC に新しい待ち受けは増えません。
  - マシン一覧は、自動で更新されるカードで表示します。状態、健康度とその 24 時間の推移、CPU とディスクの温度、ディスクの寿命と寿命の見通し、いちばん重い理由が出ます。各 PC の詳細、状態の変化のイベント、アカウント(管理者と閲覧だけ)の画面もあり、10 言語に対応しています。
  - 状態の変化は、PulseGuard 本体と同じ通知先(ntfy、Webhook、メール)と、Telegram、LINE に知らせます。
  - 画面は、既定では 127.0.0.1 だけで待ち受けます。ほかの PC から開くときは、`tailscale serve` か SSH のトンネルを使います。
- 本体に、Manager のための 2 つのコマンドを足しました。
  - `pulseguard report`: Manager が読む報告を出します。ドライブのシリアル番号は入れません。
  - `sudo pulseguard manager-access add|remove|show`: Manager の鍵を、報告を出すことしかできない形で登録、削除、確認します。
- 通知を送るとき、curl が設定を読む前に終わると、curl のプロセスが残ることがあったのを直しました。

## 0.2.28 (2026-12-18)

- `pulseguard status | head -3` のように、読む側が先に閉じるパイプへ出力したとき、「failed printing to stdout: Broken pipe」と panic していたのを直しました。ほかのコマンドと同じく、何も表示せずに終わります。

## 0.2.27 (2026-12-16)

- ntfy の URL に、問い合わせでテンプレート (tpl や template) を有効にした形を設定しているとき、Webhook の通知が ntfy に拒まれていました (http 400、"message body must be JSON if templating is enabled")。webhook_format が既定の auto のときは、こうした URL には JSON で送るようにしました。テンプレートを使わない ntfy の URL には、これまでどおり平文で送ります。

## 0.2.26 (2026-12-16)

- 同じ PC の RoamSwitch Server 2.8.22 以降と RoamSwitch Sensor 1.0.19 以降が、異常終了やゲートウェイの不通などを知らせるとき、PulseGuard がその少し前に記録したディスクとメモリの異常 (ファイルシステムの読み取り専用化、メモリのエラー、ディスクの読み書きのエラー) を、原因の候補として通知に並べられるようにしました。PulseGuard は、これらが新しく現れたときに、Server に入っている通知の調整役 (roamswitch-notify-hub) に記録します。通知の設定によらず記録し、調整役がないときは何もしません。

## 0.2.25 (2026-12-16)

- 同じ PC で RoamSwitch Server 2.8.21 以降が動いているとき、PulseGuard の通知を、Server の通知先 (Webhook、ntfy、Telegram、LINE) から送ってもらえるようにしました。Server の再送の仕組みも使われます。Server が送れない種類の通知先と E メールは、PulseGuard が自分で送ります。Server が止まっているときや古い版のときは、これまでどおり PulseGuard が自分で送ります。
- PulseGuard のグループ (pulseguard) の利用者が設定を読むとき、通知先のパスワード、トークン、Webhook の URL が、伏せずにそのまま返っていたのを直しました。root 以外には、URL は送り先のホスト名まで、パスワードとトークンは「***」で返します。
- ntfy に送る本文がちょうど上限の大きさのとき、添付ファイルを受け付けない ntfy サーバーに拒否されることがあったのを直しました。

## 0.2.24 (2026-12-16)

- 同じ PC で RoamSwitch Server 2.8.17 以降が動いているとき、同じディスクの故障の兆しと PulseGuard の状態の変化を、同じ種類の通知先へ 2 回送らないようにしました。送る前に、Server に入っている通知の調整役 (roamswitch-notify-hub) に、どちらが送るかを確かめます。調整役が動いていないときや答えないときは、これまでどおり PulseGuard が自分で送ります。

## 0.2.23 (2026-12-15)

- 同じ PC で RoamSwitch Server が動いているとき、PulseGuard が外部への通知を控えるのは、Server が通知先へ確かに届けると確かめられたときだけにしました。これまでは Server のプロセスがあるだけで控えていたため、Server に通知先がないときやメンテナンス期間中は、状態の変化が外部へ届きませんでした。Server にない種類の通知先へは、PulseGuard が送ります。確かめるには RoamSwitch Server 2.8.16 以降が要ります。それより前のバージョンの Server と同じ PC では、PulseGuard が自分で送ります。
- いまどちらが外部へ送っているかを、通知のページ、TUI の通知の設定、`pulseguard status` に 1 文で表示します。

## 0.2.22 (2026-12-14)

- 再起動でディスクの名前 (sda、sdb など) が入れ替わったとき、前から残っている代替セクタを「24 時間で増えた」と数え、点数を大きく下げることがあったのを直しました。いまは、型番とシリアル番号で同じディスクどうしを比べます。
- USB でつないだディスクで CRC エラーが増えたとき、SATA ケーブルではなく、ケースか変換アダプターを替えるように案内するようにしました。このエラーは、ケースの中のディスクと変換部分のあいだで起きます。

## 0.2.21 (2026-12-14)

- Webhook の形式に auto を足し、既定にしました。auto は、ntfy の URL には平文で、ほかの宛先には JSON で送ります。RoamSwitch Server と Sensor と同じ動きです。設定ファイルに書かれている json と text は、そのまま使います。

## 0.2.20 (2026-12-13)

- eMMC の残り寿命を、「残り寿命 90-100%」のように幅で表示するようにしました。eMMC は使った割合を 10% 刻みでしか返さないため、これまでは少ないほうの値だけを出していて、新品に近い eMMC でも「残り寿命 90%」と出ていました。点数と判定には、今までどおり少ないほうの値を使います。

## 0.2.19 (2026-12-13)

- 温度を返さないディスク (SD カードや eMMC) だけの機器で、要約の行に「最高 0°C」と出ていたのを直しました。CLI、TUI、GUI の要約の行は、ディスクの行と同じく「--」と表示します。

## 0.2.18 (2026-12-12)

- ディスクの空きの警告で、空きを 1 GiB 以上は GiB、1 TiB 以上は TiB (小数 1 桁) で表示するようにしました。これまでは「空き 10048 MB」のように MB で出ていて、空きが多いように見えました。1 GiB 未満は MB のままです。
- メモリが 8GB 以下の PC で、メモリの圧縮 (zram・zswap) を使っていないときに、zram を勧める注意を出します。点数は下げません。zram が使われるようになると、注意は自動で消えます。
- deb パッケージでは、zram-tools を推奨パッケージ (Recommends) にしました。apt で PulseGuard を入れると、zram-tools も一緒に入ります。すでに別の仕組み (systemd-zram-generator、zram-config) で zram を使っている PC には入れません。
- zram-tools が入っていても、カーネルに zram のモジュールがない PC (クラウド向けの最小のカーネルなど) では、zram が使えません。その場合は、足りないモジュールの入れ方 (linux-modules-extra) を示す注意を出します。
- zram-tools は、何も設定しないと zram の大きさを 256 MiB にします。deb パッケージは、/etc/default/zramswap で大きさが決められていないとき、zram をメモリの半分まで使えるようにします。zram が使うメモリは、実際に入れた分 (圧縮後) だけです。/etc/default/zramswap は書き換えず、すでに決めている大きさはそのまま使います。PulseGuard を外すと、zram-tools の元の大きさに戻ります。
- メモリが 8GB 以下の PC で、zram の大きさがメモリの 4 分の 1 より小さいときは、設定の変え方を示す注意を出します。

## 0.2.17 (2026-12-12)

- どのディスクにも寿命の値がないとき (HDD や Apple の SSD だけのとき)、要約の行に初期値の「残り寿命 100%」が出ていたのを直しました。CLI、TUI、GUI の要約の行は「寿命は読めません」と表示します。
- ディスクを 1 台も読めなかったときは、次の読み取り (通常は 1 時間後) を待たずに、1 分後に読み直します。更新の直後などに、ディスクが長い間「監視していない」と表示されることがなくなります。読めなかった理由はデーモンの記録に残します。
- 1 台のディスクの情報を読む処理が失敗しても、ほかのディスクの結果は残すようにしました。
- smartctl が使えるかを、デーモンの起動時だけでなく、ディスクを読むたびに確かめます。

## 0.2.16 (2026-12-12)

- Apple 製の SSD (APPLE SSD TS128E) が、0.2.15 でも寿命 0% と判定されていたのを直しました。Apple の SSD では、ほかの SSD が寿命を出す属性 (177、202、231、233) を寿命として読みません。寿命は「読めません」と表示し、代替を待っているセクタや訂正できなかった読み取りなどの劣化の兆しで判定します。
- smartctl が回転数を返さない古い HDD (TOSHIBA MK1034GSX など) に、SSD と同じ「寿命 100%」が出ていたのを直しました。回転数がないときは、カーネルの情報 (/sys/block/<ディスク>/queue/rotational) で HDD を見分けます。USB で接続したディスクには使いません。
- 寿命の値を一つも読めなかったディスクは、初期値の「寿命 100%」ではなく、寿命は「読めません」と表示します。
- 温度を返さないディスク (eMMC など) の温度を、CLI と TUI で 0°C ではなく「--」と表示します。

## 0.2.15 (2026-12-12)

- 設定ファイル /etc/pulseguard/config.toml を、deb パッケージの管理から外しました。更新のときに「設定ファイルを置き換えますか」という確認が出なくなり、設定は更新で書き換わりません。新しく入れたときは、説明つきの例 (/usr/share/doc/pulseguard/config.example.toml) から作ります。ファイルにない項目はプログラムの初期値で動きます。`apt purge` では、この設定ファイルも消えます。

## 0.2.14 (2026-12-12)

- Apple 製の SSD (APPLE SSD TS128E など) を寿命 0%・要交換と誤って判定していたのを直しました。この SSD は摩耗の値を属性 173 に持ち、属性 177 の値は常に 0 のため、177 を寿命と読んでいました。173 がある機器では 177 を寿命に使いません。
- HDD は寿命の値を読んでいないので、寿命の表示を出さないようにしました。これまでは初期値の「寿命 100%」が SSD と同じように出ていました (CLI、TUI、GUI のシステムのページ)。HDD の状態はこれまでどおり SMART の結果とエラーの数で見ます。
- ディスクの劣化の兆しを知らせるようにしました。代替を待っているセクタ (197)、訂正できなかったセクタ (198) と読み取り (187)、回転の立ち上げの再試行 (10) が 0 より大きいとき、代替したセクタ (5) が 4 以上のときに注意を出し、点数を 25 下げます。これまでは、これらが 24 時間のうちに増えたときだけ知らせていました。増えずに残っていても、故障の前に出やすい兆しなので知らせます。HDD と SSD の両方に当てます。兆しがなくても、故障しないとは限りません。
- SD カードと eMMC を見るようにしました。eMMC は、チップが報告する寿命を表示し、SSD と同じ基準で、使用量が 80% 以上なら注意、95% 以上なら重大にします。一般の SD カードは摩耗の値を出さないので、寿命は「読めません」と表示します。SD カードの読み書きの失敗 (カーネルログの mmcblk のエラー) は、ディスクの I/O エラーとして数えます。
- 表示機能の補助の機能 (例: 00:02.1) を、ドライバがないデバイスとして通知しないようにしました。同じスロットの機能 0 にドライバが当たっていれば、補助の機能にドライバは要りません。
- 更新したあとも、動いたままの pulseguard-app が古い版を表示し続けることがあったのを直しました。更新時に、動いている pulseguard-app を終了します。次の起動から新しい版になります。
- 動いていないデバイスの注意に、「この注意は劣化状態を評価しないため点数に含まれません」の説明を足しました。
- システムのページの USB の行に、同じ機器の 24 時間の切断回数を足しました。注意の基準は直近 1 時間のままです。間欠的な切断で注意が消えたあとも、回数が見えます。

## 0.2.13 (2026-12-12)

- 動いていないデバイスを通知するようにしました。対象はドライバが当たっていないデバイス、ドライバの初期化に失敗したデバイス、挿したのに認識されなかった USB のデバイスです。PCI・USB・i2c・HID・SDIO のデバイスを見ます。通知の根拠には対応するドライバの名前、エラー番号、読み込めなかったファームウェアを添えます。点数は下げません。
- 対応するドライバがあるのに読み込まれていないとき (Secure Boot で署名のないドライバが拒まれたときなど) も知らせます。どのドライバが対応するかは、動いているカーネルの modules.alias で調べます。
- 設定でドライバを止めたデバイス、読み込まれたドライバが使わなかったデバイス、指紋センサーのようにアプリが直接使うデバイスは通知せず、システムのページに灰色で出します。
- 直さないと決めたデバイスは通知から外せます。GUI のシステムのページの「通知しない」、`pulseguard device mute <キー>`、TUI の設定の「通知しないデバイス」で外し、同じ場所で戻せます。外したデバイスも一覧には残ります。
- 通知しないデバイスと読み込めなかったファームウェアを、`pulseguard status` と TUI にも出すようにしました。

## 0.2.12 (2026-12-11)

- USB の外付けディスクの読み書きエラーで、ディスク自身の SMART が健全なときは、「接続の側 (ケースの変換チップ・ケーブル・給電) の可能性が高い」と知らせるようにしました。ケーブル、差し込み口、ケースの順に確かめる手順を添えます。SMART にエラーがあるとき、ケース越しに SMART を読めないときは、これまでどおり「外付けのディスクに読み書きエラー」です。
- USB のディスクで UAS のドライバが中断とリセットを繰り返すと、一部の USB-SATA 変換チップで知られた相性として知らせるようにしました。根拠の行に、変換チップの USB ID と、`/etc/modprobe.d/` に書く `usb-storage` の quirks の行を出します。PulseGuard は設定を変えません。

## 0.2.11 (2026-12-10)

- ntfy に送る通知が、本文が長いと届かないことがあったのを直しました。ntfy は 4096 バイトを超える本文を添付ファイルとして扱い、添付を許さないサーバーでは受け付けず、ntfy.sh では本文がファイルとして届いていました。いまは 4096 バイトに収まる行まで送り、末尾に「…」を付けます。Webhook の形式を text にしたときも同じです。

## 0.2.10 (2026-12-10)

- Webhook を平文でも送れるようにしました。設定「Webhook の形式」で text を選ぶと、題名と理由、根拠の行だけを平文 (text/plain) で送ります。ntfy のように、受け取った本文をそのまま表示する宛先向けです。既定の json は、これまでどおり状態と理由を JSON で送ります。GUI の通知の設定、TUI、`pulseguard config set notify.webhook_format text` で選べます。

## 0.2.9 (2026-12-10)

- 出たり消えたりする理由を、そのたびに通知しないようにしました。消えてから 30 分以内にまた出た理由は、続いているものとして扱います。CPU が 95°C の前後を行き来しても、通知は最初の 1 回だけです。危険が続くあいだは、これまでどおり 1 時間ごとに知らせます。
- 危険が 30 分以内に出ていれば、同じ部品の注意は通知しないようにしました。CPU が 97°C と 90°C を行き来すると、危険と注意の通知が交互に届いていました。ドライブの温度と消耗、電池の温度も同じ扱いです。注意から危険に上がったときは、これまでどおり通知します。

## 0.2.8 (2026-12-10)

- 通知に、判断の根拠になった数値を添えるようにしました。メール、ntfy、webhook、デスクトップ通知、GUI、TUI、CLI のどれにも、理由ごとに「根拠」の行が付きます。中身は測定値、通知の基準、24 時間に増えた件数などです。
- CPU の温度と、熱による減速の通知には、CPU を多く使っていたプロセスを 3 つまで添えます。名前と、直前の測定からの CPU 使用率(100% が CPU 1 つ分)を出します。温度の通知には、CPU が自分で速度を落とす温度も添えます。
- 熱による減速の回数を数えすぎていたのを直しました。論理 CPU ごとに回数を足していて、ハイパースレッディングの CPU では共有の回数を重ねて数えていました。

## 0.2.7 (2026-12-09)

- GUI の「保護」の画面で、メールと ntfy の設定が、保存したあとも空欄のままになっていたのを直しました。GUI は設定のファイルを直接読んでいて、これらの設定がある `/etc/pulseguard/notify.toml` は root だけが読めるためでした。いまは TUI と同じく、設定を `pulseguardd` から読みます。`pulseguard` グループの人と管理者の画面には、保存した値が出ます。

## 0.2.6 (2026-12-09)

- 初めてインストールしたときに、インストールした人と、ログイン中の管理者 (`sudo`、`wheel`、`admin` のグループの人) を `pulseguard` グループに入れるようにしました。次にログインしたときから、パスワードなしで設定を変えられます。グループの人は緊急退避の実行やメモリの検査のための再起動もできるので、管理者でない人は入れません。更新では入れないので、すでに入れている PC では `sudo usermod -aG pulseguard ユーザー名` を実行してください。
- GUI の説明の文 (診断の直し方や、memtest86+ を入れるコマンドなど) を、マウスで選んでコピーできるようにしました。これまでは選べませんでした。

## 0.2.5 (2026-12-09)

- ログインしたあとにアプリのメニューから PulseGuard を開くと、ウィンドウが枠だけの真っ黒な表示になることがあったのを直しました。ログイン時にトレイだけで起動した PulseGuard が、隠していたウィンドウを中身を表示しないまま前に出していました。
- ログインの直後にデスクトップのトレイがまだ準備できていないと、トレイのアイコンが出ないままになっていたのを直しました。登録が失敗したら、5 秒おきに 12 回までやり直します。

## 0.2.4 (2026-12-09)

- `pulseguard` グループに入っていない人が GUI で設定を保存したり、退避先を確かめたりすると、「許可がありません (os error 13)」と出て失敗していたのを直しました。本来は管理者のパスワードを聞いて操作をやり直す作りですが、断られたかどうかを英語のエラー文で見分けていたため、英語以外の表示では見分けられませんでした。TUI とコマンドも同じ見分け方を直しました。
- 「ヘルプ・診断」の「pulseguard グループ」の行は、グループがあるだけで緑になっていました。いまは、画面を使っている人がグループに入っているかで判定し、入っていなければ、変更のたびにパスワードを聞くことと、パスワードなしで変える方法を出します。グループに入ったあとでログインし直していないときは、ログインし直すよう出します。

## 0.2.3 (2026-12-09)

- この PC の外への通知 (ntfy、メール、Webhook) の題名の頭に、送った PC の名前と IP アドレスを付けました。例: `[old-pc 192.168.1.41] PulseGuard: 危険 (30/100)`。これまでは Webhook の `host` 欄にしか PC の名前がなく、複数の PC に入れるとどの PC からの知らせか分かりませんでした。Webhook の JSON には `ip` 欄も足しました。

## 0.2.2 (2026-12-09)

#### 設定

- すべての設定を TUI と GUI から変えられるようにしました。TUI では `s` キーで設定の画面を開きます。GUI には、状態を調べる間隔と通知の言語の項目を足しました。
- 状態を調べる間隔を変えたとき、デーモンを再起動しなくても反映するようにしました。
- 設定の保存で自動の保護をオフにしたとき、変えていた充電上限と CPU ガバナーを元に戻すようにしました。

#### 新しい機能

- この PC の外への通知を足しました。注意と危険を ntfy、Webhook、メール (SMTP) へ送れます。画面のない PC (家庭のサーバーなど) 向けです。パスワードなどは、root だけが読める `/etc/pulseguard/notify.toml` に置きます。RoamSwitch Server が動いている PC では、状態の変化は RoamSwitch Server が送るので、PulseGuard からは送りません。`pulseguard notify test` でテストを送れます。
- ディスク自身の検査 (SMART の自己診断) を、週 1 回の短い検査として行います。月 1 回の長い検査も選べます。電池で動いているときは始めません。異常が見つかったら危険と判定します。`pulseguard selftest` で手動でも始められます。
- 次の起動で 1 回だけ memtest86+ を起動する予約ができます (GRUB を使う PC)。予約のため、デーモンが `/boot/grub` と `/boot/grub2` の GRUB の環境ファイルに書けるようにしました。CLI は `pulseguard memtest` です。
- パッケージの更新のあとで再起動が要るときに知らせます。apt と zypper の印、Fedora・RHEL の `needs-restarting -r`、新しいカーネルへの入れ替えを見ます。
- 使用状況のレポートを足しました。サービスとアプリごとの CPU とメモリの使い方を 7 日分記録し、PC に余裕があるかと、止めてよいサービスを示します。止めてよいと示すのは、プリンターのない PC の印刷サービスのように、使う機器や対象がないサービスです。止めるコマンドと戻すコマンドを添え、自動では止めません。CLI は `pulseguard usage` です。
- ディスクの空きが少ないときに注意を出します。
- SSD の寿命の見通しを、ドライブの通電時間と消耗から、入れた直後から出します。

#### 直した点

- `pulseguard tui` で、診断や緊急退避など、デーモンに問い合わせる操作をすると落ちていたのを直しました。
- RoamSwitch 連携の表示を、実際の動作に合わせました。RoamSwitch Server は PulseGuard の状態の変化を記録して通知します。新しい作業を止めることはしません。
- 緊急退避の画面に、ふだんのバックアップはバックアップ ツールで行う案内を足しました。

## 0.2.1 (2026-12-08)

- パッケージを更新したとき、動いているデーモンを再起動して新しい版に入れ替えるようにしました。これまでは更新しても、PC を再起動するまで古い版のデーモンが動き続けていました。止めてあるデーモンは止めたままにします。
- `pulseguard` グループに入っていないユーザーの診断で、CPU ガバナーを切り替えられる PC でも「CPU ガバナーを変えられない環境」と出ていたのを直しました。

## 0.2.0 (2026-12-08)

古い PC で起きやすい故障の兆しの検知と部品情報の画面を追加し、緊急退避と通知の不具合を直し、GUI を RoamSwitch Linux 版と同じ見た目にしました。

#### 古い PC 向けの故障の兆しの検知

- カーネルの記録からディスクの読み書きエラー、ファイルシステムの読み取り専用への切り替わり、SATA の接続のやり直しを、出たときに読み取り、次の確認 (30 秒ごと) で判定に入れます。内蔵ディスクで 24 時間に 5 回以上あると危険と判定し、緊急退避を始めます。USB の外付けディスクは注意だけにします。
- ext4・btrfs のエラー数、RAID (mdadm) の縮退、メモリのエラー (EDAC、Machine Check)、PCIe のエラー、熱による CPU の速度低下の回数、電圧センサーの警報、GPU の温度と ECC、USB の過電流と抜けの多発を見ます。
- 突然の電源断の回数 (30 日)、カーネルのクラッシュ記録、CMOS 電池切れ (起動時に時計が過去に戻っている)、電池の充放電回数と残量の急な低下を見ます。
- SMART 199 (ケーブルの通信エラー) を、ディスクの故障と分けて「ケーブルの交換」として知らせます。SSD は消耗の速さから寿命の残り日数を予測します。
- ドライバのないネットワーク・画面・音・ディスク・USB の部品と、読み込めなかったファームウェアを一覧にします。点数には入れません。
- 「パーツ情報」画面で、機種、CPU、メモリの種類と空きスロット、ディスクの接続と大きさ、電池の型番と設計容量をコピーできます。シリアル番号は含めません。

#### 見直した動作

- 緊急退避は、各ユーザーのホームを基準にフォルダを探すようにしました。これまでは root のホームを基準にしていたため、Documents などが見つかりませんでした。退避先が退避するファイルと同じディスクにあるときは止めます。
- 緊急退避は危険と判定したときに 1 回だけ実行し、失敗したときは 30 分後にもう一度試します。これまでは危険な状態が続く間、30 秒ごとに rsync を起動し直していました。
- デスクトップ通知を、ログインしているユーザーの画面へ届けるようにしました。新しい問題が出たときに知らせ、危険な状態が続くときは 1 時間ごとに知らせます。
- 回っていたファンが止まったときだけ異常にします。何もつないでいないファン端子の 0 RPM で危険と判定しなくなりました。
- 残量の少ない電池の電圧低下を異常にしなくなりました。マウスなど周辺機器の電池を除外し、USB-C 給電の AC 判定に対応しました。
- HDD の SMART 231 を SSD の寿命と読み違えないようにしました。SMART の総合判定、NVMe の警告、予備領域を見ます。
- 停止時に CPU ガバナーと充電上限を元に戻し、変更した状態は再起動後も保持します。充電上限をオフにすると元の値に戻します。
- 設定ファイルの書き間違いを既定値で黙って上書きせず、画面と `pulseguard doctor` に出します。
- 内蔵の SATA ディスクの SMART を読めていなかったのを直しました (`smartctl --scan` の "scsi" をそのまま渡していたため)。USB の外付けディスクも監視します。
- トレイの無いデスクトップ (AppIndicator 拡張の無い GNOME など) では、閉じるボタンで終了し、ログイン時の起動では何もしないようにしました。これまではウィンドウが隠れ、開き直せませんでした。

#### 画面とコマンド

- GUI を RoamSwitch Linux 版と同じ配色と画面構成にしました。アイコンも同じ盾の形にし、トレイでは状態ごとに色を変えます。
- 緊急退避の設定 (退避先、フォルダ、除外、対象ユーザー、SSH の鍵) を画面から変えられます。`pulseguard` グループに入っていない人は、管理者のパスワードで変えられます。
- `pulseguard config show`、`pulseguard config set <section.key> <値>`、`pulseguard evacuate --check` を追加しました。
- パッケージは `pulseguard` グループを作り、設定ファイルの例を緊急退避オフ・退避先なしにしました。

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
