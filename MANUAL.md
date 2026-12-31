# PulseGuard User Manual

**English** | [日本語](MANUAL.ja.md)

This manual matches the screens and commands of PulseGuard 0.2.0.

---

## 1. Requirements & Supported Distributions

- **Architectures**: `amd64` (`x86_64`) / `arm64` (`aarch64`)
- **Supported OS** (`glibc >= 2.34`):
  - Ubuntu 22.04 / 24.04+, Debian 12+, Linux Mint, Raspberry Pi OS (64-bit)
  - Fedora, RHEL 9+ / AlmaLinux 9+ / Rocky Linux 9+
  - openSUSE Leap 15.6+ / Tumbleweed
  - Arch Linux / Manjaro / EndeavourOS
- **Required tools**: `smartmontools` (drive health), `rsync` (emergency evacuation)
- **Optional**:
  - `libnotify-bin` / `libnotify`: desktop notifications
  - GTK3 (`libgtk-3-0` / `gtk3`): the GUI
  - `dmidecode`: memory modules on the Parts page
  - `pci.ids` / `hwdata`: device names
  - `pkexec` (polkit): changing settings from the GUI with the administrator password

---

## 2. Installation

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

### Add the people who change settings to the group

Installing creates the `pulseguard` group. Its members change settings from the GUI or the `pulseguard` command without a password; everyone else is asked for the administrator password at each change.

From 0.2.6, a first installation adds these people to the group. The membership takes effect at their next login.

- the person who installed it (with `sudo` or `pkexec`)
- the users logged in at that time who are in an administrators group (`sudo`, `wheel` or `admin`)

Members of the group can also start an evacuation and book a memory test, which reboots the PC, so people who are not administrators are never added automatically. To add someone else:

```bash
sudo usermod -aG pulseguard USERNAME   # then that person logs in again
```

---

## 3. Daemon Management (`pulseguardd`)

Monitoring, protection and emergency evacuation are done by `pulseguardd`, a service that runs as root. On systems with `systemd` it is enabled and started at installation.

```bash
# Check status
sudo systemctl status pulseguard

# Start and enable by hand (if needed)
sudo systemctl enable --now pulseguard

# Read the configuration file again (no restart)
sudo systemctl reload pulseguard

# Follow the log
sudo journalctl -u pulseguard -f
```

When `pulseguardd` stops, it puts back the CPU governor and charge limit it changed. What it changed is kept in `/var/lib/pulseguard`, so it can still be put back after a restart. With "Always stop charging at the limit" on, the charge limit stays when the PC is shut down or restarted.

---

## 4. Using the GUI (`pulseguard-app`)

Open **PulseGuard** from the application menu, or run `pulseguard-app`. At login it starts by itself and goes to the tray (task bar).

```bash
pulseguard-app                  # open the window
pulseguard-app --minimized      # tray only (as at login)
pulseguard-app --page parts     # open a given page
```

### 4.1 Reading the state

PulseGuard shows a score from 0 to 100 and one of three states. The tray icon changes colour with the state.

| State | Tray colour | Meaning | What PulseGuard does by itself |
| :--- | :--- | :--- | :--- |
| Healthy | Green | No problems found | Nothing |
| Warning | Yellow | Wear, heat or something else to keep an eye on | Battery charge limit, CPU powersave (per the Protection page) |
| Critical | Red | Hardware failure is likely | Emergency evacuation, turning off swap on a failing disk |

The icon is blue while an evacuation runs and grey while `pulseguardd` is not running. From the tray menu you can open pages, start an evacuation, switch protections and change the language.

On desktops without a tray (GNOME without the AppIndicator extension, for example), closing the window quits the app and the login start shows nothing. Notifications come from `pulseguardd`, so they still arrive. To get the tray on GNOME, install the AppIndicator extension (`gnome-shell-extension-appindicator` on Ubuntu).

### 4.2 Pages

1. **Dashboard**: score and state, what needs attention and what to do, protection applied, components
2. **Storage**: per drive: life left, temperature, bad sectors, SMART result, power-on time, life forecast and outlook, cable errors, the drive's own test (self-test) result and buttons to start one
3. **Power & Thermal**: battery charge, health, temperature and cycles, AC power, CPU temperature, fan speeds, CPU governor
4. **PC-wide checks**: drive errors in the kernel log, file systems and free space, RAID, memory, PCIe, CPU thermal throttling, GPU, power cuts, voltage, the clock battery, USB, devices that are not working, booking the memory test (memtest86+)
5. **Usage**: CPU and memory use per service and application, room to spare, services that can be turned off (4.9)
6. **Protection**: automatic protections and what is applied now, check intervals, the drives' self-test schedule, notifications off this PC (4.7)
7. **Evacuation**: state, destination check, test run, Evacuate Now, settings
8. **Parts**: model numbers and specs for replacement parts (copyable)
9. **RoamSwitch**: whether RoamSwitch Server is told the state is normal or critical
10. **Help & Diagnostics**: environment diagnosis and fixes, open the TUI, open this manual
11. **Language**: display language (follow the system, or one of 10 languages) and the notification language
12. **Upgrade**: check for and install the latest version (checked only when you press the button)
13. **About PulseGuard**: versions, license, privacy

When a restart is needed after package updates, a notice appears at the top of the Dashboard.

### 4.3 What PulseGuard watches

- **Drives**: SMART every hour (every 5 minutes while something is wrong): SSD life left, bad sectors, temperature, the SMART verdict, NVMe warnings and spare area. Signs of a failing HDD or SSD (sectors waiting to be reallocated, sectors or reads the drive could not correct, and the like). USB drives are watched too. For SD cards and eMMC, the life an eMMC chip reports (shown as a range such as "90-100% life left", because the chip reports it in 10% steps) and read/write errors; a plain SD card does not report its life. A drive that reports no life value (such as an Apple SSD) is shown with its life as "cannot be read" and is judged by its signs of failure.
- **Kernel log**: drive read/write errors, file systems switched to read-only, SATA link resets, UAS aborts and resets of USB drives, CPU/memory hardware errors, USB over-current, firmware that failed to load, drivers that failed to start, USB devices that could not be recognized. Read as they happen and judged at the next check (every 30 seconds).
- **Power and temperature** (every 30 seconds): battery charge, health, temperature and voltage, AC power, CPU and GPU temperatures, fan speeds, CPU thermal throttle events, voltage alarms.
- **Memory compression** (every 30 seconds): on a PC with 8 GB of memory or less, whether zram or zswap is used and whether zram is too small. If not, a notice says how to set it up (the score is not lowered). The deb package recommends zram-tools and, when no size is set, lets zram use up to half of the memory.
- **History**: unexpected power-offs (30 days), SSD life forecast, growing cable errors (SMART 199), sudden battery drops.
- **At start-up**: whether the motherboard clock went back in time (flat CMOS battery).
- **The drives' own test**: a short test every week (4.8).
- **Free space**: on file systems of writable disks (every 30 seconds).
- **Restart needed** (every 10 minutes): the apt and zypper markers, `needs-restarting -r` on Fedora and RHEL, a change to a newer kernel.

Devices that are not working are notified but do not lower the score: devices with no driver, devices whose driver failed to start, and USB devices that were plugged in but could not be recognized. PCI, USB, i2c, HID and SDIO devices are checked every 30 seconds; Details show the matching driver, the error number and any firmware that could not be loaded.

Devices whose driver you turned off, devices a loaded driver did not take, and devices that apps use directly, such as fingerprint sensors, are not notified; they are shown in gray on the PC-wide checks page. A device you decide to leave as it is can be taken out of the notifications with **Don't notify** on the PC-wide checks page, `pulseguard device mute <key>`, or Devices not notified in the TUI settings. The key is an ID such as `138a:003f` (vendor:product), or the USB port of a device that could not be recognized (`usb 1-4`). It stays in the list, and **Notify again** puts it back.

### 4.4 Setting up emergency evacuation

In the critical state, emergency evacuation copies important folders with `rsync` to another disk or over SSH. It is off at first.

1. On the Evacuation page, enter a folder on another disk as the **Destination**, or use **Choose folder**. Examples: `/media/<user>/USBDRIVE/backup`, `user@nas:/srv/evac`
2. Write the **Folders to copy**, one per line. A name such as `Documents` is looked up in each login user's home; a path starting with `/` is copied as it is.
3. Switch **Use emergency evacuation** on and press **Save**.
4. **Check destination** tells whether the copy can be made.
5. **Dry Run** tries it without copying anything.

Copies go into `<PC name>/<user>/` folders at the destination. A folder on the same disk as the files is refused, because a failing disk would take both with it; the empty mount folder of an unplugged USB drive counts as the same disk too.

The copy runs once by itself when the state turns critical and again after 30 minutes if it failed. `rsync` never uses `--delete`: it only adds and updates, so nothing at the destination is removed.

Under **Advanced** you can change what is skipped (`.cache`, `node_modules`, ...), which users are included, and the SSH private key. For an SSH destination, give a key root can read (`pulseguardd` runs as root) and connect once with `sudo ssh user@host` to record the host key.

Emergency evacuation is a last resort in the critical state. For regular backups, use a backup tool such as Déjà Dup ("Backups") or Back In Time to save to another disk on a schedule.

### 4.5 Switching protections

The Protection page switches these automatic protections. Switching one off puts back what it changed.

- **Set a battery charge limit automatically**: when the battery is worn, hot or shows a voltage fault while on AC power, charging stops at the limit (80% by default). Only on supported laptops (ThinkPad, ASUS, Dell, Framework and others).
- **Always stop charging at the limit**: charging stops at the limit even when the battery has no problem, to slow battery wear. Off at first. The PC runs for a shorter time on battery while it is on. The limit can be 50 to 100%. When you need a full battery, for example before going out, press **Charge to 100% this time**; the limit comes back when you unplug the PC or after 24 hours. On laptops that only have a "long life" switch, the model decides the percentage.
- **Switch the CPU to powersave when hot**: at 85°C or more for 3 minutes the CPU governor is set to `powersave`, and back once things are normal.
- **Stop swap on a failing drive**: when a drive gains bad sectors and the like, swap on that disk is turned off, only if the data fits in memory.
- **Desktop notifications**: logged-in users are told about a new problem; a lasting critical one is repeated every hour.

The Protection page also sets the check intervals (power and temperature in seconds, SMART in minutes); a change applies at once.

### 4.6 Replacing parts

The Parts page shows the model, CPU, memory type, free slots and maximum, drive interface and size, battery model and design capacity, graphics and network. **Copy** puts the list on the clipboard. Serial numbers are left out.

The Dashboard's advice also says what to look at when replacing. Growing cable errors, for example, point to a SATA cable, not the disk (on a drive connected over USB, to its case or USB adapter); a clock that goes back points to the motherboard's coin cell (usually a CR2032).

For external USB drives, a failing drive and a bad connection are told apart. When a drive reports read/write errors but its own SMART is healthy, the notice says the connection (the case's bridge chip, the cable or the power) is the more likely cause, with steps to check the cable, the port and the case in that order. When the UAS driver keeps aborting and resetting a drive, it is reported as a known incompatibility of some USB-SATA bridge chips; Details show the bridge's USB ID and the line to write to `/etc/modprobe.d/disable-uas.conf` (`options usb-storage quirks=<USB ID>:u`). Rebuild the initramfs and reboot afterwards. PulseGuard does not change the setting.

### 4.7 Notifications off this PC

On a PC without a screen (a home server, say), desktop notifications reach nobody. Under **Notifications off this PC** on the Protection page, warnings and critical states can be sent to the channels below, when a new reason appears and every hour while a critical state lasts. Each title starts with the sending PC's name and IP address (for example `[old-pc 192.168.1.41] PulseGuard: Critical (30/100)`).

- **ntfy**: the topic URL (for example `https://ntfy.sh/a-name-hard-to-guess`). Subscribe to the same topic in the ntfy app on your phone. A protected topic also needs its access token.
- **Webhook**: the state and reasons are POSTed. With **Webhook format** set to auto (the default) they are sent as plain text to an ntfy URL and as JSON to every other receiver, except that an ntfy URL that turns templating on in its query (tpl or template) gets JSON, because ntfy then refuses plain text; with json they are sent as JSON; with text, only the title and the reasons are sent as plain text.
- **E-mail**: the SMTP server (`smtps://server:465` or `smtp://server:587`), from and to addresses, user name and password. Nothing is sent to a server that cannot encrypt.

**What to send** chooses warning and critical, or critical only. **Send a test** checks the channels (as does `pulseguard notify test`). Passwords and URLs are kept in `/etc/pulseguard/notify.toml`, readable by root only, never in `config.toml`. Users outside the `pulseguard` group do not see the current values. Members of the group see passwords and tokens as "***" and URLs only down to the destination host; only root can read them in full. enter only what you want to change and save, and the rest stays as it is.

On a PC where RoamSwitch Server (2.8.16 or later) runs and PulseGuard can confirm that the Server will deliver, state changes arrive through RoamSwitch Server's channels, so PulseGuard does not send them to channels of the same kind. Channel kinds the Server lacks, the hourly reminders while a critical state lasts, restart notices and tests are still sent by PulseGuard. When the Server has no channel, is in a maintenance window, or its state cannot be confirmed, PulseGuard sends them itself. Which of the two is sending right now is shown on this page, in the TUI notification settings and by `pulseguard status`.

With RoamSwitch Server 2.8.17 or later, PulseGuard asks the notification coordinator that comes with the Server (roamswitch-notify-hub) which of the two sends, before sending. The same disk failure warning and the same state change then arrive only once per kind of channel. When the coordinator is not running or does not answer, PulseGuard sends them itself.

With RoamSwitch Server 2.8.21 or later, PulseGuard's alerts can be sent through the Server's channels (webhook, ntfy, Telegram, LINE). When one does not arrive, the Server's retry mechanism sends it again. Channel kinds the Server cannot send, and email, are sent by PulseGuard itself. When the Server is stopped or is 2.8.20 or earlier, PulseGuard sends everything itself, as before.

When RoamSwitch Server 2.8.22 or later or RoamSwitch Sensor 1.0.19 or later reports an abnormal exit, an unreachable gateway or similar, its notice lists the disk and memory problems PulseGuard recorded shortly before (a file system that became read-only, memory errors, disk read/write errors) as possible causes. PulseGuard records them with the coordinator when they newly appear, whatever the notification settings. Without the coordinator nothing is recorded.

### 4.8 Testing the drives and memory

**The drives' own test (SMART self-test)**: the drive reads its own surface. By default a short test (1-2 minutes) runs every week; the Protection page can add a long test every month. A long test takes hours on a large hard disk and slows it a little meanwhile. Nothing starts on battery power. A fault found by the test is critical. Start one by hand with the buttons on the Storage page or `pulseguard selftest /dev/sda`. Some drives do not support self-tests.

**Memory test (memtest86+)**: the PC-wide checks page books memtest86+ for the next start-up only, restarts now to begin, or cancels the booking. It checks the whole memory, including the part the system uses, and the PC cannot be used for tens of minutes to hours. The result is shown on the memtest86+ screen only; if one pass finishes with 0 errors, the memory is fine. Press Esc to finish; the PC restarts into the usual system. Available on PCs that boot with GRUB and have memtest86+ installed (`sudo apt install memtest86+` on Ubuntu and Debian). It cannot start while Secure Boot is on.

### 4.9 Usage

The Usage page records CPU and memory use per service and application every minute and, from 7 days of summaries, shows the following. Services that can be turned off are shown once 24 hours have been recorded.

- Whether the PC has room to spare (waits for memory and CPU, free memory, swap)
- What uses the most memory and CPU
- Services that can be turned off: ones that ran while their device or target is missing (the print service on a PC with no printer set up and nothing printed, Bluetooth with no adapter, ModemManager with no modem, snapd with no Snap applications, file search indexing that uses CPU time)

Each comes with the command to turn it off and the one to turn it back on. PulseGuard never turns anything off by itself. Memory figures are approximate: memory shared between processes is counted for each of them.

---

## 5. Using the TUI (`pulseguard tui` / `pulseguard-tui`)

On an SSH session or a server without a screen, an interactive dashboard runs in the terminal.

```bash
pulseguard tui
pulseguard-tui --no-color --lang en
```

### Keys

| Key | Action |
| :--- | :--- |
| `e` | Start the emergency evacuation (press `y` to confirm) |
| `m` | Undo protection (CPU governor and charge limit) |
| `f` | Charge to 100% this time (press again to cancel) |
| `r` | Read the configuration file again |
| `d` | Show the environment diagnosis |
| `s` | Settings (every key; `↑`/`↓` to select, `Enter` to change, `s` to save, `t` to send a test, `Esc` to close) |
| `t` | Book the memory test (memtest86+) |
| `u` | Usage report |
| `l` | Choose the language (`↑`/`↓` or `j`/`k`, `Enter` to choose, `Esc` to close) |
| `q` / `Esc` | Quit the TUI |

The screen refreshes every 2 seconds.

---

## 6. CUI (`pulseguard`) Command Reference

Commands that change settings need root or membership of the `pulseguard` group.

```bash
# State, per-drive values, what needs attention (--json for JSON)
pulseguard status [--json]

# Print the state every few seconds (default 5)
pulseguard watch [--interval 5]

# Environment diagnosis and fixes
pulseguard doctor [--json]

# Evacuation: now / test run / check the destination
pulseguard evacuate
pulseguard evacuate --dry-run
pulseguard evacuate --check

# Show and change settings
pulseguard config show [--json]
pulseguard config set evacuation.destination /media/backup
pulseguard config set evacuation.enabled true
pulseguard config set evacuation.watch_paths '["Documents","Pictures"]'
pulseguard config set-json '{"mitigation":{"charge_limit_pct":70}}'
pulseguard config reload
pulseguard config lang <system|ja|en|zh-Hans|zh-Hant|ko|de|fr|es|it|pt-PT>

# Protections
pulseguard mitigate status
pulseguard mitigate charge-limit on|off
pulseguard mitigate charge-always on|off  # always stop charging at the limit
pulseguard mitigate charge-full on|off    # charge to 100% this time, or cancel it
pulseguard mitigate thermal on|off
pulseguard mitigate restore        # put back the CPU governor and charge limit

# The drives' own test, memory test, notification test, usage
pulseguard selftest /dev/sda [short|long]
pulseguard memtest [status|schedule|reboot|cancel]
pulseguard notify test
pulseguard usage [--json]

# The report and key for PulseGuard Manager (section 9)
pulseguard report
sudo pulseguard manager-access add '<the key the Manager shows>'
sudo pulseguard manager-access remove [--user]
sudo pulseguard manager-access show

# Update check and versions
pulseguard update check [--json]
pulseguard --version
```

`pulseguard status` exits with `0` when healthy, `2` on a warning, and `3` when critical or while evacuating.

---

## 7. Configuration File (`/etc/pulseguard/config.toml`)

PulseGuard runs with default values when the file does not exist. A package update does not replace this file and does not ask about it (the deb, from 0.2.15). Changes made in the GUI or with `pulseguard config set` are saved to this file. After editing it by hand, run `sudo systemctl reload pulseguard`. A file with a syntax error leaves the previous settings in use, and the GUI and `pulseguard doctor` show the line.

```toml
[general]
language = "system"            # system | ja | en | zh-Hans | zh-Hant | ko | de | fr | es | it | pt-PT
poll_interval_sec = 30         # power/temperature checks and status.json updates (seconds)
smart_interval_min = 60        # SMART reading interval (minutes); 5 while something is wrong
notify_desktop = true          # desktop notifications to logged-in users

[storage]
selftest = "short_weekly"      # off | short_weekly | short_weekly_long_monthly

[mitigation]
auto_battery_charge_limit = true   # charge limit when the battery has a problem and AC is connected
always_charge_limit = false        # always stop at the limit, even when the battery has no problem
charge_limit_pct = 80              # charge limit (50-100)
auto_thermal_throttle = true       # powersave after 3 minutes at 85°C or more
auto_disable_disk_swap = true      # turn off swap on a failing disk

[evacuation]
enabled = false                    # set destination before switching it on
watch_paths = ["Documents", "Desktop", "projects"]
destination = ""                   # e.g. "/media/backup/pc-evacuation" / "backup@nas.local:/srv/evac"
trigger_on_critical = true         # copy once by itself in the critical state
users = []                         # empty = every login user (UID 1000 and up)
exclude = [".cache", "node_modules", "target", ".local/share/Trash"]
# ssh_identity = "/root/.ssh/id_ed25519"
```

Settings for notifications off this PC (4.7) are kept separately in `/etc/pulseguard/notify.toml`, readable by root only.

---

## 8. RoamSwitch Integration

When RoamSwitch Server Edition (`roamswitch-server-daemon`) runs on the same PC, the two work together through `/run/pulseguard/status.json`. When the state changes to warning, critical or evacuating, and when it returns to normal, RoamSwitch Server records the event and sends it to RoamSwitch's notification channels (notification history, Webhook, Telegram, Slack, Email, etc.).

If `status.json` has not been updated for more than three check intervals (90 seconds by default; `pulseguardd` stopped), RoamSwitch Server reports that PulseGuard is not responding. On PCs without PulseGuard, RoamSwitch Server sends nothing about it.

---

## 9. Many PCs on one page (PulseGuard Manager)

PulseGuard Manager is a separate package that shows the PulseGuard of many PCs on one web page. Install it on one Linux PC that is always on. Each PC you want to see needs PulseGuard 0.2.29 or later and sshd.

### Install

From the repositories of section 2:

```bash
sudo apt install pulseguard-manager      # Ubuntu / Debian
sudo dnf install pulseguard-manager      # Fedora / RHEL / Alma
sudo zypper install pulseguard-manager   # openSUSE
sudo pacman -S pulseguard-manager        # Arch Linux
```

The service `pulseguard-manager` starts and the page listens on `http://127.0.0.1:8740`.

### Getting started

```bash
# 1. Make an account for the page (the password is asked twice)
sudo -u pulseguard-manager pulseguard-manager user add admin

# 2. Show the line to run on each PC (also shown on the page under "Add a machine")
sudo -u pulseguard-manager pulseguard-manager access
#    Run the line it shows once on each PC:
#    sudo pulseguard manager-access add 'ssh-ed25519 AAAA... pulseguard-manager@...'
```

3. On the page, under "Add a machine", enter each PC's name, address and SSH port. Check that the key fingerprint shown is the same as `sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` on that PC, then add it.

### Opening it from another PC

By default the page listens inside this PC only (127.0.0.1). To open it from a browser on another PC, use one of these:

```bash
# With Tailscale (once, on this PC)
sudo tailscale serve --bg --https=443 http://127.0.0.1:8740

# With an SSH tunnel (on the PC you open it from)
ssh -N -L 8740:127.0.0.1:8740 <the Manager PC>
#   then open http://localhost:8740 in the browser
```

### What it does

- **Machine list**: one card per PC, refreshed automatically: the state, the health score and its last 24 hours, CPU and disk temperatures, the disk life and its outlook, and the heaviest reason. It can also be shown as a table.
- **Details**: each PC's reasons and what to do, storage (with the SMART details), power, temperature, evacuation state, kernel log counts (disk I/O errors, USB disconnects and more), the state of the automatic measures, the hardware list, a pending restart and the memory test, and usage. A pending restart is also shown on the card in the list (a pending restart, the memory test and usage need PulseGuard 0.2.33 or later on each PC).
- **Graphs**: each PC's page shows the health score, the remaining disk life, and CPU and disk temperatures over the last 7, 30 or 90 days. The daily values can also be shown as a table.
- **CSV**: "Save as CSV" on the list saves a file for spreadsheet programs.
- **Pausing notifications during work**: while you replace parts or restart a PC, its page can pause the Manager's notifications about it for a set time. States and events are still recorded. The notifications come back by themselves when the time is up, and any problem not yet reported is reported then. Notifications sent by PulseGuard on the PC itself are not paused.
- **Changing a registration**: on each PC's page, change its name, address, SSH port and tags. When the address or the port changes, the key fingerprint of the new address is checked first, as when adding a machine.
- **Events**: when each state changed.
- **Notifications**: when a PC gets worse, recovers, stops answering, or its SSH key changes. The channels are the same as PulseGuard's own (ntfy, a webhook, e-mail), plus Telegram and LINE. Enter them under Settings and try them with "Send a test".
- **Accounts**: admin (adds machines and changes settings) and read-only. Add, change and remove them under Settings.

### Changing a PC's settings from the Manager

Seven of a PC's settings can be changed from the Manager's page, only when that PC's root allows it. Each PC needs PulseGuard 0.2.33 or later (0.2.43 or later for "Always stop charging at the limit").

```bash
# On each PC, allow it (deny-settings to stop)
sudo pulseguard manager-access allow-settings
```

- Only these seven can be changed: the charge limit (used when the battery has a problem, always used, and 50 to 100%), slowing the CPU when hot, turning off swap on disk, how often SMART is read (5 to 1440 minutes), and the devices not to notify about.
- Notification destinations, the emergency backup destination, the language and everything else cannot be changed. Even a Manager taken over cannot redirect a destination to send information out.
- The PC's own PulseGuard checks each change again before applying it, and shows and records it on that PC.

### Safety by design

- The Manager logs in to each PC over SSH as the account `pgmon` with its key. That key can run `pulseguard report` only: no shell, no terminal, no forwarding. On a PC that allows settings changes, `pgmon` still cannot write the settings file; it can only leave a change request. `pgmon`'s home and key file belong to root, so `pgmon` cannot change them.
- No PC gets a new listening port, and no PC sends anything new out.
- The Manager's page answers only when opened by an IP address, localhost, a Tailscale name, this PC's name, or the page address set in its settings.

### Stopping

```bash
# On each PC: remove the Manager's key (--user also removes the pgmon account)
sudo pulseguard manager-access remove --user

# On the Manager PC
sudo apt remove pulseguard-manager       # the history and key stay in /var/lib/pulseguard-manager
```

---

## 10. Updating & Uninstalling

### Updating
- **Ubuntu / Debian**: `sudo apt update && sudo apt install --only-upgrade pulseguard`
- **Fedora / RHEL / Alma**: `sudo dnf upgrade pulseguard`
- **openSUSE**: `sudo zypper refresh && sudo zypper update pulseguard`
- **Arch Linux**: `sudo pacman -Syu pulseguard`
- **GUI**: check and apply from the Upgrade page.

### Uninstalling
```bash
# Ubuntu / Debian
sudo apt remove pulseguard       # keep /etc/pulseguard/config.toml
sudo apt purge pulseguard        # remove the configuration too

# Fedora / RHEL / Alma
sudo dnf remove pulseguard

# Arch Linux
sudo pacman -R pulseguard
```

---

## 11. Troubleshooting

- **"pulseguardd is not running"**: run `sudo systemctl enable --now pulseguard`; `sudo journalctl -u pulseguard` shows why it stopped.
- **"Drive health is not being read"** on the Storage page: install `smartmontools`. Virtual machines have no SMART data.
- **"The kernel log cannot be read"** on the PC-wide checks page: run `pulseguardd` as root (the packaged `pulseguard.service` does).
- **Asked for a password at every change**: join the `pulseguard` group (section 2).
- What is missing and how to fix it: the diagnosis on the Help & Diagnostics page, or `pulseguard doctor`.
