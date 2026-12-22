# Changelog

**English** | [日本語](CHANGELOG.ja.md)

User-facing release notes for PulseGuard.

---

## 0.2.39 (2026-12-22)

- Read/write errors that appear when an external disk is unplugged while it is in use are now told apart from a failing disk. Before, a disk that had been unplugged was treated as an internal disk, the advice was "the disk is starting to become unreadable; replace the disk", and the score went down. PulseGuard now remembers which disks were external, and errors that the kernel log shows were caused by the unplugging are reported as "the disk was removed while it was in use". The advice says this is not a sign of a failing disk, to use "safely remove" before unplugging, and, if it was being written to, to check the file system the next time it is connected. The score and the state are not changed, and no notification is sent. Errors that the unplugging does not explain are reported as before. The text is shown in 10 languages.

## 0.2.38 (2026-12-22)

- The CPU temperature that counts as critical is now set per CPU: 5°C below the temperature at which the CPU slows itself down, when that is known, and 95°C as before when it is not. Before, it was 95°C on every machine, so a CPU that slows itself down at 105°C was reported as critical during any long heavy job.
- Fixed laptops on battery that stayed at Critical or Degraded after the temperature fell: the condition for going back included being on AC power. Now the state goes back after the CPU has been below 80°C, the drives below 60°C and the battery below 40°C for 10 minutes, whatever the power source.
- While the state is kept at Critical or Degraded after the readings have fallen, PulseGuard now says so and why: the state the current readings alone would give, how many minutes are left, and which readings are still too high. It is shown in the window, in `pulseguard status` and in the terminal screen, in 10 languages.

## 0.2.37 (2026-12-22)

- When a drive's count of reads it could not correct (SMART 187) increases, PulseGuard now reports it as critical for 24 hours from the moment it rose. Before, a value above 0 only produced the "signs of wear" warning, and an increase was not reported. 187 counts the reads the drive could not fix even with its error correction. An increase is handled like an increase of the unreadable or reallocated places (SMART 5, 197 and 198): it is notified as a failing disk, and swap is moved off the disk. The display of the unreadable or reallocated places and its breakdown are unchanged. The text is shown in 10 languages.

## 0.2.36 (2026-12-21)

- When the count of unreadable or reallocated sectors on a disk rises, PulseGuard now keeps reporting the rise for 24 hours from the moment it was seen. Before, a rise seen near the end of the previous 24-hour window disappeared from the report within minutes.
- For SATA disks, the unreadable or reallocated sectors figure now shows its breakdown next to the total, for example "1 (remapped 1, pending 0, unreadable 0)". These are the SMART 5, 197 and 198 values. It appears on the screen, in the output of the `pulseguard` command, and in the PulseGuard Manager web table. The text is shown in 10 languages.

## 0.2.35 (2026-12-20)

- The memory compression (zram) advice now follows the actual state. It used to look only at whether zram was running, so right after installing zram-tools, before it had started, it still said "install it with sudo apt install zram-tools". Now it says `sudo systemctl start zramswap` when it is installed but not running, `sudo systemctl enable --now zramswap` when it is not enabled, and gives the install command only when it is not installed. With zram-generator it gives the matching commands too. When zram is set up some other way, no advice is shown.
- The disk wear advice also gives the command for zram-tools that is installed but not running.

## 0.2.34 (2026-12-20)

- `pulseguard manager-access` now prints its messages in the shell's language, in 10 languages. `allow-settings` and `show` describe each of the six settings the Manager can change.
- Fixed `pulseguard manager-access show` saying "`pulseguard report --json` only" even when settings changes are allowed. It now says "read only" when they are not allowed, and "reads the report and changes only the settings below" when they are. The descriptions of the `pulseguard-manager` service and package no longer say "read only".

## 0.2.33 (2026-12-20)

- PulseGuard Manager: a machine's name, address, SSH port and tags can now be changed on its page. When the address or the port changes, the SSH keys of the new address are compared first, as when adding a machine.
- PulseGuard Manager: a machine's page now shows the SMART details, kernel log counts (disk I/O errors, USB disconnects and more), the state of the automatic measures, the hardware list, a pending restart and the memory test, and usage. A pending restart is also shown on the card in the list. The full content a machine sent (JSON) is no longer shown.
- `pulseguard report` now also returns a pending restart, the memory test and the usage report. To see them in the Manager, update PulseGuard on each machine to 0.2.33.
- PulseGuard Manager can now change six settings of a machine, only when that machine's root allows it with `sudo pulseguard manager-access allow-settings`: the charge limit (on or off, and 50 to 100%), slowing the CPU when hot, turning off swap on disk, how often SMART is read (5 to 1440 minutes), and the devices not to notify about. Notification destinations, the emergency backup destination, the language and everything else cannot be changed. The machine's own PulseGuard checks each change again before applying it, and shows and records it on that machine. Run `sudo pulseguard manager-access deny-settings` to stop it.

## 0.2.32 (2026-12-20)

- `pulseguard-manager user add` now shows the required length (at least 12 characters) at the password prompt. A password that is too short is refused right after the first entry, and the message says that no account was created. The same goes for two entries that differ and for an account name with characters that cannot be used. These messages follow the shell's language, in 10 languages.

## 0.2.31 (2026-12-20)

- Fixed PulseGuard Manager refusing to log in from Chrome with "This needs an admin account, or the page was open too long". Because of the page's referrer setting, Chrome sent forms from the page itself with an empty origin, and the manager refused them as forms from another site. Forms from the page now carry their origin. The page still sends no URL to other sites.

## 0.2.30 (2026-12-19)

- Fixed `sudo pulseguard manager-access remove --user` leaving the home folder `/var/lib/pgmon` behind and saying "could not be removed". The home folder is now removed after the account. (Since 0.2.29 the home belongs to root, so that `pgmon` cannot change its own key, and `userdel` refused to remove it.)

## 0.2.29 (2026-12-19)

- New: **PulseGuard Manager** (package `pulseguard-manager`) shows the PulseGuard of many PCs on one web page. See section 9 of the manual.
  - Install it on one Linux PC that is always on. It asks each PC over SSH with a key that can run `pulseguard report` only; no PC gets a new listening port.
  - The machine list is a set of cards that refresh themselves: the state, the health score and its last 24 hours, CPU and disk temperatures, the disk life and its outlook, and the heaviest reason. Each PC has a detail page; there are also state-change events and accounts (admin and read-only). The page comes in 10 languages.
  - State changes are sent to the same channels as PulseGuard itself (ntfy, a webhook, e-mail), and to Telegram and LINE.
  - By default the page listens on 127.0.0.1 only. To open it from another PC, use `tailscale serve` or an SSH tunnel.
- PulseGuard has two new commands for the Manager:
  - `pulseguard report` prints the report the Manager reads. It leaves out the drive serial numbers.
  - `sudo pulseguard manager-access add|remove|show` registers, removes or shows the Manager's key, limited to printing the report.
- Fixed a curl process that could be left behind when curl ended before reading its settings while sending a notification.

## 0.2.28 (2026-12-18)

- Fixed a panic ("failed printing to stdout: Broken pipe") when the output goes into a pipe whose reader closes first, as in `pulseguard status | head -3`. The command now ends quietly, like other commands.

## 0.2.27 (2026-12-16)

- When the ntfy URL turned templating on in its query (tpl or template), ntfy refused the webhook notifications (http 400, "message body must be JSON if templating is enabled"). With webhook_format at its default, auto, such a URL now gets JSON. An ntfy URL without templating still gets plain text.

## 0.2.26 (2026-12-16)

- When RoamSwitch Server 2.8.22 or later or RoamSwitch Sensor 1.0.19 or later on the same PC reports an abnormal exit, an unreachable gateway or similar, its notice can now list the disk and memory problems PulseGuard recorded shortly before (a file system that became read-only, memory errors, disk read/write errors) as possible causes. PulseGuard records them with the notification coordinator that comes with the Server (roamswitch-notify-hub) when they newly appear, whatever the notification settings; without the coordinator it does nothing.

## 0.2.25 (2026-12-16)

- With RoamSwitch Server 2.8.21 or later on the same PC, PulseGuard's alerts can be sent through the Server's channels (webhook, ntfy, Telegram, LINE), including the Server's retries. Channel kinds the Server cannot send, and email, are still sent by PulseGuard. When the Server is stopped or older, PulseGuard sends everything itself, as before.
- Reading the settings as a member of the pulseguard group no longer returns the notification password, tokens and webhook URL in the clear. Callers other than root get URLs down to the destination host and "***" for passwords and tokens.
- A message to ntfy whose body was exactly at the size limit could be refused by an ntfy server that does not accept attachments. Fixed.

## 0.2.24 (2026-12-16)

- With RoamSwitch Server 2.8.17 or later on the same PC, the same disk failure warning and the same PulseGuard state change are no longer sent twice to the same kind of channel. Before sending, PulseGuard asks the notification coordinator that comes with the Server (roamswitch-notify-hub) which of the two sends it. When the coordinator is not running or does not answer, PulseGuard sends them itself, as before.

## 0.2.23 (2026-12-15)

- When RoamSwitch Server runs on the same PC, PulseGuard now holds back its own external notifications only when it can confirm that the Server will deliver them to its channels. Before, the Server process merely running was enough, so when the Server had no channel or was in a maintenance window, state changes reached no external channel. Channel kinds the Server lacks are still sent by PulseGuard. The check needs RoamSwitch Server 2.8.16 or later; next to an older Server, PulseGuard sends them itself.
- The notifications page, the TUI notification settings and `pulseguard status` show in one sentence which of the two is sending externally right now.

## 0.2.22 (2026-12-14)

- When a restart gave the drives each other's names (sda, sdb and so on), sectors reallocated long before could be counted as "increased in 24 hours" and pull the score down hard. Counts are now compared with the same drive's earlier ones, by model and serial number.
- When CRC errors rise on a drive connected over USB, the advice is now to replace the case or the USB adapter instead of a SATA cable. These errors happen between the disk and the adapter inside its case.

## 0.2.21 (2026-12-14)

- Webhook format has a new value, auto, which is now the default: plain text to an ntfy URL and JSON to every other receiver, as RoamSwitch Server and Sensor do. A json or text already in the settings file is kept.

## 0.2.20 (2026-12-13)

- The life left on an eMMC chip is now shown as a range, such as "90-100% life left". An eMMC chip reports how much it has been used only in 10% steps, and PulseGuard showed only the lower value, so even a nearly new chip showed "90% life left". The score and the judgment still use the lower value.

## 0.2.19 (2026-12-13)

- On a device whose only drives report no temperature (SD cards or eMMC), the summary line showed "max 0°C". The summary line in the CLI, TUI and GUI now shows "--", as the drive rows do.

## 0.2.18 (2026-12-12)

- The low disk space notice now shows free space in GiB from 1 GiB and in TiB from 1 TiB, with one decimal. It used to show MB, such as "10048 MB free", which looked like plenty of room. Below 1 GiB it still shows MB.
- On a PC with 8 GB of memory or less that does not use memory compression (zram or zswap), PulseGuard now suggests zram in a notice. The score is not lowered. Once zram is in use, the notice goes away by itself.
- The deb package now recommends zram-tools (Recommends). Installing PulseGuard with apt installs zram-tools too. It is not installed on a PC that already uses zram another way (systemd-zram-generator, zram-config).
- On a PC whose kernel has no zram module (a minimal cloud kernel, for example), zram cannot be used even with zram-tools installed. PulseGuard then shows a notice that says how to install the missing modules (linux-modules-extra).
- zram-tools makes a zram of only 256 MiB unless told otherwise. When /etc/default/zramswap sets no size, the deb package lets zram use up to half of the memory. zram uses memory only for what it holds, compressed. /etc/default/zramswap is not changed, and a size you have already set is used as it is. Removing PulseGuard returns zram to zram-tools' own size.
- On a PC with 8 GB of memory or less, when zram is smaller than a quarter of the memory, PulseGuard shows a notice that says how to change the setting.

## 0.2.17 (2026-12-12)

- When no drive has a life value (only hard disks or Apple SSDs), the summary line showed the default "100% life left". The summary line in the CLI, TUI and GUI now says the life cannot be read.
- When no drive could be read at all, PulseGuard now reads them again a minute later instead of waiting for the next reading (usually an hour later). Drives no longer stay "not monitored" for a long time, for example right after an update. The reason is written to the daemon's log.
- When reading one drive fails, the results of the other drives are kept.
- Whether smartctl can be used is now checked every time the drives are read, not only when the daemon starts.

## 0.2.16 (2026-12-12)

- Apple SSDs (APPLE SSD TS128E) were still reported as 0% life left in 0.2.15. On an Apple SSD, the attributes other SSDs use for life (177, 202, 231 and 233) are no longer read as life. Its life is shown as "cannot be read", and the drive is judged by signs such as sectors waiting to be reallocated and reads it could not correct.
- Old hard disks for which smartctl reports no rotation rate (such as the TOSHIBA MK1034GSX) showed "100% life left" like an SSD. When there is no rotation rate, PulseGuard now tells a hard disk by the kernel's flag (/sys/block/<disk>/queue/rotational). This is not used for disks attached over USB.
- A drive from which no life value could be read now shows its life as "cannot be read" instead of the default "100% life left".
- For drives that report no temperature (such as eMMC), the CLI and TUI now show "--" instead of 0°C.

## 0.2.15 (2026-12-12)

- The settings file /etc/pulseguard/config.toml is no longer managed as a configuration file of the deb package. An update no longer asks whether to replace it and never changes it. A fresh install creates it from the documented example (/usr/share/doc/pulseguard/config.example.toml). Settings that are not in the file use the program's defaults. `apt purge` removes the file too.

## 0.2.14 (2026-12-12)

- Apple SSDs (such as the APPLE SSD TS128E) were wrongly reported as 0% life left and in need of replacement. These drives keep their wear count in attribute 173, and the value of attribute 177 is always 0, which was read as life. Where attribute 173 exists, attribute 177 is no longer read as life.
- PulseGuard does not read a life value from a hard disk, so the life line is no longer shown for it. It used to show the default "100% life left" like an SSD (CLI, TUI and the GUI's System page). A hard disk is still judged by its SMART result and its error counts.
- Signs of a failing drive are now reported. When sectors waiting to be reallocated (197), sectors the drive could not correct (198), reads it could not correct (187) or spin-up retries (10) are above 0, or reallocated sectors (5) reach 4, PulseGuard shows a notice and lowers the score by 25. Until now it told you only when these rose within 24 hours; it now also tells you when they stay, because they often appear before a failure. This applies to both HDDs and SSDs. No signs does not mean the drive will not fail.
- SD cards and eMMC are now checked. For eMMC, PulseGuard shows the life the chip reports, with a notice at 80% used and a critical state at 95%, the same limits as an SSD. A plain SD card reports no wear value, so its life is shown as "cannot be read". Read and write failures of an SD card (mmcblk errors in the kernel log) are counted as disk I/O errors.
- The companion function of a graphics chip (for example 00:02.1) is no longer reported as a device without a driver. When function 0 of the same slot has its driver, the companion function needs none.
- After an update, a pulseguard-app that was left running could keep showing the old version. An update now closes the running pulseguard-app, and the next start runs the new version.
- Notices for devices that are not working now say "This notice does not assess wear or condition, so it is not counted in the score."
- The USB line on the System page now also shows the most disconnects of one device in 24 hours. The notice still follows the last hour only, so a recurring disconnect stays visible after the notice has gone.

## 0.2.13 (2026-12-12)

- Devices that are not working are now notified: devices with no driver, devices whose driver failed to start, and USB devices that were plugged in but could not be recognized. PCI, USB, i2c, HID and SDIO devices are checked. Details name the matching driver, the error number and any firmware that could not be loaded. The score is not lowered.
- A device whose matching driver exists but is not loaded (for example, an unsigned driver refused by Secure Boot) is also reported. The matching driver is looked up in the running kernel's modules.alias.
- Devices whose driver you turned off, devices a loaded driver did not take, and devices that apps use directly, such as fingerprint sensors, are not notified; they are shown in gray on the System page.
- A device you decide to leave as it is can be taken out of the notifications with Don't notify on the GUI's System page, `pulseguard device mute <key>`, or Devices not notified in the TUI settings, and put back the same way. It stays in the list.
- `pulseguard status` and the TUI now also list the devices that are not notified and firmware that could not be loaded.

## 0.2.12 (2026-12-11)

- Read/write errors on an external USB drive whose own SMART is healthy are now reported as "the connection (the case's bridge chip, the cable or the power) is the more likely cause", with steps to check the cable, the port and the case in that order. With SMART errors, or when SMART cannot be read through the case, the notice stays "an external drive reports read/write errors".
- When the UAS driver keeps aborting and resetting a USB drive, it is now reported as a known incompatibility of some USB-SATA bridge chips. Details show the bridge's USB ID and the `usb-storage` quirks line to write under `/etc/modprobe.d/`. PulseGuard does not change the setting.

## 0.2.11 (2026-12-10)

- Fixed ntfy notifications that did not arrive when the text was long. ntfy treats a message over 4096 bytes as an attachment: a server without attachments refused it, and ntfy.sh delivered the text as a file. Now the lines that fit in 4096 bytes are sent, followed by "…". The same applies to the webhook with Webhook format set to text.

## 0.2.10 (2026-12-10)

- The webhook can now send plain text. With Webhook format set to text, only the title, the reasons and their Details lines are sent as plain text (text/plain), for a receiver that shows the body as it is, such as ntfy. The default, json, still sends the state and reasons as JSON. Choose it in the GUI's notification settings, in the TUI, or with `pulseguard config set notify.webhook_format text`.

## 0.2.9 (2026-12-10)

- A reason that comes and goes is no longer announced each time it reappears. A reason that returns within 30 minutes of going away counts as still present, so a CPU moving around 95°C gives one notification. A critical reason that lasts is still announced again every hour.
- A warning is no longer announced while the critical reason for the same part was present in the last 30 minutes. A CPU moving between 97°C and 90°C used to send critical and warning notifications in turn. Drive temperature and wear and battery temperature are handled the same way. Going up from a warning to critical is still announced.

## 0.2.8 (2026-12-10)

- Notifications now show the numbers behind each reason. Every reason gets a "Details" line in e-mail, ntfy, the webhook, desktop notifications, the GUI, the TUI and the CLI: the reading, the alert threshold, the increase in 24 hours and so on.
- CPU temperature and thermal slowdown notifications name up to three processes using the most CPU, with their CPU use since the previous reading (100% is one CPU). Temperature notifications also give the temperature at which the CPU slows itself down.
- Fixed thermal slowdown events being counted several times. The counters were added up per logical CPU, so on CPUs with hyper-threading the shared counters were counted more than once.

## 0.2.7 (2026-12-09)

- Fixed the mail and ntfy settings on the GUI's Protection page staying empty even after they were saved. The GUI read the settings files directly, and `/etc/pulseguard/notify.toml`, which holds these settings, can be read only by root. The GUI now reads the settings from `pulseguardd`, as the TUI does, so the saved values appear for members of the `pulseguard` group and administrators.

## 0.2.6 (2026-12-09)

- A first installation now adds the person who installed PulseGuard and the logged-in administrators (members of `sudo`, `wheel` or `admin`) to the `pulseguard` group. From their next login they change settings without a password. Members of the group can also start an evacuation and book a memory test, which reboots the PC, so people who are not administrators are not added. Upgrades add no one: on a PC where PulseGuard is already installed, run `sudo usermod -aG pulseguard USERNAME`.
- The explanations in the GUI (the fixes in the diagnosis, the command that installs memtest86+, and so on) can now be selected and copied with the mouse. They could not be selected before.

## 0.2.5 (2026-12-09)

- Fixed the window sometimes opening as an empty black frame when PulseGuard was opened from the application menu after logging in. The copy started in the tray at login brought its hidden window forward without showing its contents.
- Fixed the tray icon never appearing when the desktop's tray was not ready yet right after login. A failed registration is now retried every 5 seconds, up to 12 times.

## 0.2.4 (2026-12-09)

- Fixed saving settings or checking the evacuation destination in the GUI failing with "Permission denied (os error 13)" (shown translated) for people who are not in the `pulseguard` group. The GUI is meant to ask for the administrator password and retry, but it recognized the refusal by the English error text, so it missed it in every other display language. The TUI and the command line had the same check and are fixed too.
- In Help & Diagnostics, the "pulseguard group" row was green whenever the group existed. It now checks whether the person using the screen is in the group. If not, it says that each change asks for the password and how to change settings without one. If they joined the group but have not logged in again, it asks them to log in again.

## 0.2.3 (2026-12-09)

- Notifications off this PC (ntfy, e-mail, webhook) now start their title with the sending PC's name and IP address, for example `[old-pc 192.168.1.41] PulseGuard: Critical (30/100)`. Before, only the webhook's `host` field named the PC, so with several PCs it was not clear which one a notice came from. The webhook JSON also gained an `ip` field.

## 0.2.2 (2026-12-09)

#### Settings

- Every setting can now be changed in the TUI and the GUI. In the TUI, press `s` for the settings screen. The GUI gained the check intervals and the notification language.
- A new check interval applies without restarting the daemon.
- Turning an automatic protection off when saving the settings now puts back the charge limit and CPU governor it had changed.

#### New

- Notifications off this PC: warnings and critical states can be sent to ntfy, a webhook or e-mail (SMTP), for PCs without a screen (a home server, say). Passwords and the like are kept in `/etc/pulseguard/notify.toml`, readable by root only. On a PC where RoamSwitch Server runs, state changes are left to RoamSwitch Server, which already sends them. `pulseguard notify test` sends a test.
- The drives' own test (SMART self-test) runs as a short test every week; a long test every month can be chosen too. Nothing starts on battery power. A fault found by the test is critical. `pulseguard selftest` starts one by hand.
- memtest86+ can be booked for the next start-up only (PCs that use GRUB). For this, the daemon may now write the GRUB environment file in `/boot/grub` and `/boot/grub2`. On the command line: `pulseguard memtest`.
- A notice when a restart is needed after package updates: the apt and zypper markers, `needs-restarting -r` on Fedora and RHEL, and a change to a newer kernel are checked.
- Usage report: CPU and memory use per service and application is recorded for 7 days, to show whether the PC has room to spare and which services can be turned off. Only services whose device or target is missing are named, such as the print service on a PC without a printer. The command to turn each off and the one to turn it back on are given; nothing is turned off automatically. On the command line: `pulseguard usage`.
- A warning when a disk is running out of free space.
- The SSD life outlook is shown from the first reading, worked out from the drive's power-on hours and wear.

#### Fixed

- `pulseguard tui` crashed on any action that asks the daemon, such as the diagnosis or an evacuation.
- The RoamSwitch page now matches what happens: RoamSwitch Server records PulseGuard's state changes and sends notifications about them. It does not stop new work.
- The evacuation page now points to backup tools for regular backups.

## 0.2.1 (2026-12-08)

- Upgrading the package now restarts a running daemon so the new version takes over. Before, the old daemon kept running until the PC was restarted. A stopped daemon stays stopped.
- The diagnosis run by a user outside the `pulseguard` group no longer says the CPU governor cannot be changed on PCs where it can.

## 0.2.0 (2026-12-08)

Adds checks for the signs of failure old PCs show and a Parts page, fixes emergency evacuation and notifications, and gives the GUI the RoamSwitch for Linux look.

#### Signs of failure on old PCs

- Read/write errors, file systems switched to read-only and SATA link resets are read from the kernel log as they happen and judged at the next check (every 30 seconds). 5 or more errors in 24 hours on an internal disk are critical and starts the evacuation; external USB disks only warn.
- New checks: ext4/btrfs error counts, degraded RAID (mdadm), memory errors (EDAC, machine check), PCIe errors, CPU thermal throttling, voltage alarms, GPU temperature and ECC, USB over-current and repeated disconnects.
- Unexpected power-offs (30 days), kernel crash records, a flat CMOS battery (clock found in the past at start-up), battery cycle count and sudden charge drops.
- SMART 199 (cable CRC errors) is reported as a cable to replace, separately from disk failure. The SSD's remaining life is forecast from its wear rate.
- Network, display, audio, storage and USB parts without a driver, and firmware that failed to load, are listed (they do not lower the score).
- New Parts page with the model, CPU, memory type and free slots, drive interface and size, battery model and design capacity, ready to copy. Serial numbers are left out.

#### Changed behaviour

- Evacuation now looks for the folders in each user's home (before, in root's home, so Documents and the like were not found) and refuses a destination on the same disk as the files.
- Evacuation runs once when the state turns critical and retries after 30 minutes if it failed (before, rsync was started again every 30 seconds while critical).
- Desktop notifications now reach the logged-in users; a new problem is shown once and a lasting critical one every hour.
- A fan is stalled only if it was seen spinning before (an empty fan header no longer reads as critical).
- A low-charge battery's voltage is no longer an alarm; peripheral batteries are ignored; USB-C charging counts as AC.
- SMART 231 on hard disks is no longer read as SSD life; the SMART verdict, NVMe warnings and spare area are checked.
- The CPU governor and charge limit are put back when the daemon stops, and what was changed survives a restart. Switching the charge limit off restores the previous value.
- A config file with a syntax error is reported (GUI and `pulseguard doctor`) instead of silently falling back to defaults.
- Internal SATA disks were not read by SMART (the "scsi" type from `smartctl --scan` was passed on); fixed. USB disks are monitored too.
- On desktops without a tray (GNOME without the AppIndicator extension), closing the window quits and the login start does nothing; before, the window was hidden with no way to reopen it.

#### GUI and commands

- The GUI uses the RoamSwitch for Linux look and layout; the icons share its shield, and the tray icon changes colour with the state.
- Evacuation settings (destination, folders, exclusions, users, SSH key) can be changed in the GUI; users outside the `pulseguard` group are asked for an administrator password.
- New: `pulseguard config show`, `pulseguard config set <section.key> <value>`, `pulseguard evacuate --check`.
- Packages create the `pulseguard` group; the example config ships with evacuation off and no destination.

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
