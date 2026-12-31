# Changelog

**English** | [日本語](CHANGELOG.ja.md)

User-facing release notes for PulseGuard.

---

## 0.2.45 (2027-01-01)

- On machines whose CPU temperature cannot be read, it is now shown as "--" instead of 0°C, in the full-screen view (TUI), the command, the GUI and PulseGuard Manager. The Manager also no longer takes 0°C sent by older versions of PulseGuard as a temperature, and leaves it out of the graphs and the CSV file.
- On machines whose battery capacity cannot be read, the battery health is now shown as "--" instead of 100%. PulseGuard Manager shows this once PulseGuard on the machine is 0.2.45 or later.

## 0.2.44 (2026-12-31)

- The machine page of PulseGuard Manager now has graphs of the health score, remaining drive life, and CPU and drive temperatures, for the last 7, 30 or 90 days. Records kept from before the update are shown too.
- The machine list of PulseGuard Manager can be saved as a CSV file for spreadsheet programs.
- In PulseGuard Manager, you can pause the notifications about one machine for a set time while you replace parts or restart it. They come back by themselves when the time is up, and any problem not yet reported is reported then. Notifications sent by PulseGuard on the machine itself are not paused.
- PulseGuard itself works the same as before.

## 0.2.43 (2026-12-30)

- Charging can now always stop at the limit, even when the battery has no problem, to slow battery wear. Turn it on in the Protection page; it is off at first. The PC runs for a shorter time on battery.
- Added a "Charge to 100% this time" button. The limit comes back when you unplug the PC or after 24 hours.
- A new charge limit percentage takes effect at once. Before, changing it while the limit was in force had no effect.
- When the machine resets the limit, PulseGuard sets it again. When another program keeps changing it, PulseGuard stops and tells you.
- "Always stop charging at the limit" can also be changed from PulseGuard Manager, only on machines that allow settings to be changed. Machines that already allow it accept this setting too.
- Added support for laptops that only have a "long life" switch (such as Lenovo models other than ThinkPad).
- On Dell laptops, fixed the limit sometimes not working because the charge type did not match it.
- When a battery problem makes PulseGuard set a limit, it no longer raises a lower limit you had set.

## 0.2.42 (2026-12-27)

- Some SATA SSDs (such as Transcend drives with a Silicon Motion controller) showed 100% life although part of it had been used. The remaining life of SMART attribute 169 is now shown when it agrees with the erase counts.

## 0.2.41 (2026-12-27)

- Corrected the text shown while the hardware is in a critical state, which said that RoamSwitch is told not to accept new work. RoamSwitch Server only sends a notice about the state and does not stop any work.

## 0.2.40 (2026-12-27)

- Fixed the name of the PulseGuard Manager key, which did not include the name of the machine that runs Manager. Keys you have already registered keep working.
- Fingerprints and keys are now shown in a typeface that makes 0 and O, and 1, l and I, easier to tell apart. On the pages for adding and editing a machine, you can paste the output from the machine to see whether the fingerprint matches.
- When `manager-access add` creates the account `pgmon`, it now says so, and that software watching for file changes will report it.
- PulseGuard Manager no longer shows a life of 100% for drives whose life cannot be read, such as SD cards and hard disks. It now says that the life cannot be read.
- Read errors from the empty floppy drive of a virtual machine, or from an unreadable CD or DVD, no longer put the PC in the critical state as a sign of a failing disk.
- Fixed: the app could crash while a confirmation window was open.

## 0.2.39 (2026-12-22)

- Read/write errors caused by unplugging an external disk while it is in use are now told apart from a failing disk. PulseGuard also explains how to remove the disk and what to check the next time you connect it.

## 0.2.38 (2026-12-22)

- The CPU temperature that counts as critical is now set per CPU.
- Fixed laptops on battery not returning to the normal state after the temperature fell.
- While Critical or Degraded is still shown after the temperature has fallen, PulseGuard now says why.

## 0.2.37 (2026-12-22)

- An increase in the reads a drive could not correct (SMART 187) is now reported as critical.

## 0.2.29 to 0.2.36 (2026-12-19 to 2026-12-21)

#### PulseGuard Manager

- New: **PulseGuard Manager** (package `pulseguard-manager`) shows the state of many PCs on one web page. It asks each PC over SSH and sends notifications about state changes. See section 9 of the manual.
- Added the commands `pulseguard report` and `pulseguard manager-access` for the Manager.
- A registered machine's name, address and more can be changed on screen, and its page shows more information. To see the added information, update PulseGuard on each PC to 0.2.33 or later.
- The Manager can change some settings of a PC only when that PC's root allows it with `sudo pulseguard manager-access allow-settings`. These are the charge limit, slowing the CPU when hot, turning off swap on disk, how often SMART is read, and the devices not to notify about. Notification destinations, the emergency backup destination, the language and everything else cannot be changed. Run `sudo pulseguard manager-access deny-settings` to stop it.
- Fixed problems with logging in, adding and removing accounts, and messages.

#### PulseGuard itself

- The unreadable or reallocated sectors figure now shows its breakdown, and an increase stays on screen for a while.
- The memory compression (zram) advice now gives the command that matches the current state.

## 0.2.21 to 0.2.28 (2026-12-14 to 2026-12-18)

- Added integration with RoamSwitch Server on the same PC: sending through the Server's channels, avoiding duplicate notifications and suggesting possible causes of a problem. What is available depends on the Server version (sending through its channels needs 2.8.21 or later; possible causes need Server 2.8.22 or later or RoamSwitch Sensor 1.0.19 or later).
- Added the webhook format `auto` and made it the default: plain text to ntfy and JSON to other receivers. A `json` or `text` you have already set is kept.
- Notification passwords, tokens and the like are now hidden when anyone other than root reads the settings.
- Fixed problems with drive names swapping, advice for USB drives, sending to ntfy and command output.

## 0.2.8 to 0.2.20 (2026-12-10 to 2026-12-13)

#### Detection and display

- Devices that are not working are now reported. A device you decide to leave as it is can be taken out of the notifications.
- Signs of a failing drive are now reported, and SD cards and eMMC are checked too.
- Added advice for external USB drive errors that are likely caused by the connection.
- Notifications now show the numbers behind each reason, and the same reason is no longer sent repeatedly.
- The webhook can also send plain text.
- Fixed wrong displays of drive life, temperature and free space. A value that cannot be read is shown as such.

#### Installation and settings

- zram is suggested on PCs with little memory. The deb package recommends zram-tools and, when no size is set, lets it use more memory.
- Updating the deb package no longer replaces the settings file `/etc/pulseguard/config.toml`. `apt purge` removes it.

## 0.2.2 to 0.2.7 (2026-12-09)

- Every setting can be changed in the TUI and the GUI.
- Added notifications to ntfy, a webhook and e-mail. They include the sending PC's name and IP address.
- Added the drive self-test, booking memtest86+, a notice when a restart is needed, a usage report and a low disk space warning.
- A first installation adds the person installing and the administrators to the `pulseguard` group. If you were already using PulseGuard, run `sudo usermod -aG pulseguard USERNAME` and log in again.
- Fixed problems with showing and saving settings in the GUI, the window, the tray and the TUI.

## 0.1.0 to 0.2.1 (2026-12-07 to 2026-12-08)

- First release. PulseGuard watches drives, battery, temperature, fans and more, reports signs of failure, and protects the PC and runs an emergency evacuation according to the state. The evacuation never deletes files at the destination.
- The daemon, commands, TUI, GUI and tray icon are available in 10 languages.
- Published packages for deb, rpm, Arch Linux and others, with signed repositories.
- Added detection of failure signs from the kernel log and more, and a page with hardware information.
- The evacuation now covers each user's home. It does not run when the destination is on the same disk.
- The example settings in the packages have the evacuation off and no destination.
- Upgrading the package restarts a running daemon with the new version.
