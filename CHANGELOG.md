# Changelog

## 0.1.0 – 2026-11-29

First public beta.

* Installs the tiptoi® Manager for Windows into its own Wine prefix
  (`~/.local/share/penbridge/prefix`) and adds a menu entry.
* Works around WineHQ bug 16091: a static removable drive `T:` follows the
  mounted pen, so the tiptoi Manager recognises it over USB.
* Mounts the pen automatically, also when plugged in while the manager is open,
  and offers to eject it safely afterwards.
* Finds the installer in the Downloads folder, offers to install Wine on
  Fedora, Ubuntu/Debian/Mint, Arch, openSUSE, Solus and Void.
* Dialogs with kdialog (KDE) or zenity (GNOME, Cinnamon, Xfce, …), terminal
  fallback; German and English.
* `penbridge doctor` diagnostics and `penbridge uninstall`.
