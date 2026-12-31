# PenBridge

<p>
  <img alt="Status: beta" src="https://img.shields.io/badge/status-beta-yellow">
  <a href="https://github.com/TechnikWeber/PenBridge/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/TechnikWeber/PenBridge?include_prereleases&label=download&color=2ea44f"></a>
  <a href="https://github.com/TechnikWeber/PenBridge/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/TechnikWeber/PenBridge/total?color=blue"></a>
  <a href="https://github.com/TechnikWeber/PenBridge/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/TechnikWeber/PenBridge?style=flat&color=yellow"></a>
  <a href="https://github.com/TechnikWeber/PenBridge/actions/workflows/ci.yml"><img alt="Build" src="https://img.shields.io/github/actions/workflow/status/TechnikWeber/PenBridge/ci.yml?branch=main&label=build"></a>
  <img alt="Platform: Linux" src="https://img.shields.io/badge/platform-Linux-blue">
  <img alt="UI: English | Deutsch" src="https://img.shields.io/badge/UI-English%20%7C%20Deutsch-informational">
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-green"></a>
  <a href="https://discord.gg/KsQeNTcgbB"><img alt="Join TechnikWeber on Discord" src="https://img.shields.io/badge/Discord-TechnikWeber-5865F2?logo=discord&amp;logoColor=white"></a>
</p>

<p>
  <a href="https://github.com/TechnikWeber/PenBridge/releases/latest/download/penbridge"><b>Download</b></a> &nbsp;·&nbsp;
  <a href="#install"><b>Install</b></a> &nbsp;·&nbsp;
  <a href="#troubleshooting"><b>Troubleshooting</b></a> &nbsp;·&nbsp;
  <a href="https://technikweber.github.io/2026/tiptoi-stift-unter-linux-verwalten/"><b>Blog post (German)</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/TechnikWeber/PenBridge/releases"><b>Releases</b></a>
</p>

Run the official **tiptoi® Manager** from Ravensburger on Linux – including
the part that usually fails: **recognising the pen over USB**, so you can load
books, games and updates onto it.

PenBridge is a single script with simple dialogs. It installs the Windows
version of the tiptoi Manager into its own Wine environment, adds a
*tiptoi® Manager* entry to your application menu, mounts the pen when you plug
it in and offers to eject it safely when you are done.

![tiptoi Manager 5.3 running on Fedora Linux with PenBridge – the pen is shown as connected with 2.02 GB free](docs/screenshot.png)

> tiptoi® is a registered trademark of Ravensburger AG. PenBridge is an
> independent community project, not affiliated with or endorsed by
> Ravensburger. It does not contain or redistribute any Ravensburger software –
> you download the tiptoi Manager yourself from Ravensburger.

## Why

The tiptoi Manager installs and starts fine under Wine, but it always says
*"Pen not connected"*, even when the pen is mounted. The reason is a
long-standing Wine limitation ([WineHQ bug 16091](https://bugs.winehq.org/show_bug.cgi?id=16091)):
Wine reports USB sticks as **fixed disks** (`DRIVE_FIXED`), and the tiptoi
Manager only looks at **removable drives** (`DRIVE_REMOVABLE`).

The bug was filed in November 2008 for an installer that would only write to a
removable drive and, just like the tiptoi Manager, never found the inserted USB
stick. Since then more applications have been added to it, such as the
navigation software AutoMapa, Garmin tools and the DJ software rekordbox, and
it is still open. We have
reported the tiptoi Manager there as well, together with the root cause in
Wine's mount manager and a proposed fix.

PenBridge works around this: it creates a separate drive `T:` of type
*removable* that always points at the mounted pen.

### Fixing it in Wine itself

We have also written and tested a small fix for Wine's mount manager:
[`docs/wine-16091-removable-drives.patch`](docs/wine-16091-removable-drives.patch).
With it, Wine reports udisks-mounted USB sticks as removable drives, and the
tiptoi Manager (and other affected programs) finds the pen without PenBridge's
workaround. It only changes `mountmgr.so` and applies to Wine 11.x.

The patch was written with the help of an AI assistant. WineHQ does not accept
LLM-generated code, so we have **not** submitted it to Wine; it is here for
people who build Wine themselves and as a pointer for Wine developers. The
analysis and test results are in
[bug 16091](https://bugs.winehq.org/show_bug.cgi?id=16091). Once Wine fixes
the bug, PenBridge's `T:` drive will simply be unnecessary.

## Install

1. **Download the tiptoi Manager for Windows** from Ravensburger:
   <https://www.ravensburger.de/de-DE/entdecken/tiptoi/tiptoi-manager>
   (choose the Windows version, `tiptoi_Manager_Installer.exe`, and leave it in
   your *Downloads* folder).
2. **Run PenBridge** – open a terminal and paste:

   ```bash
   curl -fsSL https://github.com/TechnikWeber/PenBridge/releases/latest/download/penbridge -o /tmp/penbridge && bash /tmp/penbridge
   ```

   Without a terminal: download [`penbridge`](https://github.com/TechnikWeber/PenBridge/releases/latest/download/penbridge),
   right-click it → *Properties* → allow *executing as program*, then
   double-click it (choose *Run* if your file manager asks).
3. Follow the dialogs. PenBridge finds the installer in your Downloads folder,
   installs Wine if it is missing (asks for your password) and installs the
   tiptoi Manager. This takes about a minute.

From then on, start **tiptoi® Manager** from your application menu.

## Using it

1. Connect the pen with a **data cable**. Many micro-USB cables can only charge –
   if nothing happens when you plug in the pen, try another cable.
2. Start *tiptoi® Manager* from the menu. PenBridge mounts the pen automatically,
   also when you plug it in while the manager is already open.
3. While a title is being written, PenBridge shows *"Writing to the pen … please
   do not unplug it"* and then *"Done"*. **Wait for "Done"** – under Linux the
   manager may already look finished while the pen is still being written.
4. When you close the manager, PenBridge asks whether to eject the pen safely.

Right-click the menu entry for **PenBridge diagnostics** and **Uninstall PenBridge**.

## Supported distributions

PenBridge needs Wine (version 9 or newer recommended), `udisks2` and `lsblk`,
which every common desktop distribution ships. If Wine is missing, PenBridge
offers to install it with:

| Distribution | Command PenBridge runs |
| --- | --- |
| Fedora, Nobara | `sudo dnf install wine` |
| Ubuntu, Linux Mint, Debian, Pop!_OS, elementary OS, Zorin OS | `sudo dpkg --add-architecture i386 && sudo apt update && sudo apt install wine wine64 wine32:i386` |
| Arch, Manjaro, EndeavourOS, CachyOS, Garuda | `sudo pacman -S wine` (needs the `multilib` repository) |
| openSUSE Tumbleweed / Leap | `sudo zypper install wine` |
| Solus | `sudo eopkg install wine` |
| Void Linux | `sudo xbps-install wine` |

Dialogs use `kdialog` on KDE Plasma and `zenity` elsewhere (GNOME, Cinnamon,
Xfce, MATE, …), with a plain terminal fallback. The language follows your
desktop: German or English.

**Tested on:** Fedora 45 KDE Plasma (Wayland), Wine 11.21 Staging, tiptoi Manager
5.3 – pen recognised, content downloaded and ejected. Other distributions should
work the same way but have not been tested yet; reports are very welcome.

**Not covered:** Flatpak-only systems without a native Wine (Fedora Silverblue,
Bazzite, SteamOS). There you can install Wine in a
[Distrobox](https://distrobox.it/) or via `rpm-ostree install wine` and run
PenBridge from there.

## Troubleshooting

Start **PenBridge diagnostics** from the menu (or `penbridge doctor` in a
terminal). It shows whether Wine, the tiptoi Manager and the pen are found.

| Problem | Fix |
| --- | --- |
| Nothing happens when plugging in the pen, it does not appear in the file manager | Charge-only cable – use a data cable. Try another USB port, avoid hubs. Check the batteries. |
| *"Pen not connected"* although the pen is plugged in | Make sure you started the manager from the *tiptoi® Manager* menu entry (PenBridge), not from a Wine menu entry. Run the diagnostics: the pen must be listed with a mount point. |
| The pen was mounted at an unusual place | PenBridge follows the pen wherever it is mounted (`/run/media/…`, `/media/…`), no action needed. |
| Black or empty window | Your Wine lacks working Direct3D 11. Install DXVK, e.g. `winetricks dxvk` with `WINEPREFIX=~/.local/share/penbridge/prefix`, or update Wine. |
| *"Upps, die Datei ist nicht vorhanden"* – the manager said the transfer worked, but the pen does not know the title | The pen was unplugged before the transfer had finished, a `NAME.temp` was left on the pen. Plug it in, start and close the manager: PenBridge renames the `.temp` to `.gme` if it is identical to the manager's download, otherwise it asks you to transfer the title again. |
| Installation hangs or fails | Look at `~/.local/share/penbridge/penbridge.log`. Remove everything with *Uninstall PenBridge* and try again. |

## How it works

* The tiptoi Manager is a Unity application. It enumerates drives with
  `GetLogicalDrives`/`GetDriveTypeA`, keeps only `DRIVE_REMOVABLE` ones and then
  looks for the pen's files.
* Wine's mount manager adds udisks-mounted USB sticks with an unknown device
  type, which `GetDriveType` reports as `DRIVE_FIXED`. A registry override
  (`HKLM\Software\Wine\Drives`) is reset by Wine for these drives.
* PenBridge therefore adds a **static** drive: `dosdevices/t:` →
  `~/.local/share/penbridge/pen` with `HKLM\Software\Wine\Drives "t:"="floppy"`,
  which Wine reports as `DRIVE_REMOVABLE`.
* While the manager runs, a small loop watches `lsblk` for a drive labelled
  `tiptoi` (or USB vendor *Tiptoi*), mounts it with `udisksctl` and points
  `~/.local/share/penbridge/pen` at its mount point.
* The manager writes a title as `NAME.temp` and renames it to `NAME.gme` at the
  end. Linux buffers the data, so the rename comes 10–20 s after the manager
  looks finished. The loop reports when a `.temp` appears and disappears, and
  warns if the pen is unplugged in between. Before starting and after closing
  the manager PenBridge renames leftover `.temp` files that are byte-identical
  to the manager's download (`…/LocalLow/Ravensburger AG/tiptoi® Manager/game_files`).

Files PenBridge creates (all removed by *Uninstall PenBridge*):

```
~/.local/share/penbridge/            Wine prefix, script copy, icon, log
~/.local/share/applications/penbridge.desktop
~/.local/bin/penbridge               link to the script
```

## Command line

```
penbridge                 first start: install, afterwards: start the manager
penbridge install [FILE]  install / reinstall from tiptoi_Manager_Installer.exe
penbridge run             start the tiptoi Manager
penbridge doctor          show diagnostics
penbridge uninstall       remove everything again
```

Set `PENBRIDGE_UI=tty`, `zenity` or `kdialog` to force a dialog style.

## License

[MIT](LICENSE) for PenBridge itself. The tiptoi Manager is proprietary software
by Ravensburger AG and subject to its own terms.
