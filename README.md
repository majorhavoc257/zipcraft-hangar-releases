# ZipCraft Hangar

**A free addon manager for Microsoft Flight Simulator 2020 and 2024 on Windows.**

Keep every addon once in a library folder and switch it on or off for each sim with one click. Install from zip, 7z or rar with a drag, a right-click or Ctrl+O. Find and fix conflicts before they break your flight. Save profiles for the kind of flying you're doing and start the sim with **Fly**.

### [⬇ Download the latest version](https://github.com/majorhavoc257/zipcraft-hangar-releases/releases/latest)

Get `ZipCraft-Hangar-Setup-<version>.exe` under **Assets**. Installed copies update themselves.

![ZipCraft Hangar](docs/images/screenshot-light.png)

## Features

- **Finds your sims**: MSFS 2020 and 2024, on Steam and the Microsoft Store, by reading each sim's `UserCfg.opt`. Any Community folder can also be added by hand.
- **One library, both sims**: each addon is stored once. Turning it on puts a link (a directory junction) in that sim's Community folder; turning it off removes only the link. On in 2020, 2024, or both.
- **Install from archives**: zip, 7z and rar. Drop files on the window, press Ctrl+O, or right-click in Explorer and choose **Install to MSFS with ZipCraft Hangar** (on the first menu in Windows 11). Finds every package inside, however it's nested, and offers **Update**, **Keep both** or **Skip** for ones you already have.
- **Respects installer-managed addons**: PMDG, Fenix, Orbx, Contrail, iniBuilds and FSLTL addons are never moved or deleted. Hangar only switches them on and off, so their own updaters keep working.
- **Conflicts**: the same package twice, two addons with the same files, two sceneries for one airport, missing dependencies, broken links, and folders MSFS can't load. Each conflict shows who made each addon and has one-click fixes, **Fix all safe ones**, and **Keep both** for clashes you know are fine.
- **Profiles and Fly**: save which addons are on, apply a profile in one click, or pick one and press **Fly** to apply it and start the sim.
- **Safe while flying**: changes made while MSFS is running are saved and applied when it closes.
- **Undo** for every change; deletes go to the Recycle Bin.
- **Addon updates** from GitHub releases, checked and installed for you, plus saved links for flightsim.to and other sites.
- **Liveries grouped** under their aircraft, **Official and Marketplace** packages listed for conflict checks.
- **Backup** profiles, settings and update sources to one file for a new PC.
- **ZipCraft's look**: light, sepia, dark, slate and OLED themes, accent colours, Mica and Acrylic on Windows 11.

<p>
  <img src="docs/images/screenshot-conflict-fixes.png" width="49%" alt="Conflicts with fix buttons">
  <img src="docs/images/screenshot-dark-welcome.png" width="49%" alt="First-run setup in dark mode">
</p>

## User guide

The full guide is in [docs/wiki](docs/wiki/Home.md):

- [Installing Hangar](docs/wiki/Installing-Hangar.md) and [first-run setup](docs/wiki/First-run-setup.md)
- [Installing addons](docs/wiki/Installing-addons.md) and [turning them on and off](docs/wiki/Turning-addons-on-and-off.md)
- [Profiles and Fly](docs/wiki/Profiles-and-Fly.md), [conflicts](docs/wiki/Conflicts.md), [addon updates](docs/wiki/Addon-updates.md)
- [Settings and backup](docs/wiki/Settings-and-backup.md), [keyboard shortcuts](docs/wiki/Keyboard-shortcuts.md)
- [How the library and links work](docs/wiki/How-the-library-works.md)
- [Troubleshooting](docs/wiki/Troubleshooting.md) and [FAQ](docs/wiki/FAQ.md)

## Requirements

Windows 10 or 11 (64-bit), MSFS 2020 and/or 2024 from Steam or the Microsoft Store, and an NTFS drive for the addon library.

## Feedback

Found a bug or want something added? [Open an issue](https://github.com/majorhavoc257/zipcraft-hangar-releases/issues).

This repository holds the installers and the user guide. The app's source code is private.

ZipCraft Hangar is not made by or affiliated with Microsoft or Asobo Studio. Microsoft Flight Simulator is a trademark of Microsoft Corporation.
