<p align="center">
  <img src="assets/banner.svg" alt="Wattbell — battery levels for your wireless gear on the Windows taskbar" width="100%">
</p>

<p align="center">
  <a href="https://github.com/frostyworld12/zaryad-releases/releases/latest"><img src="https://img.shields.io/github/v/release/frostyworld12/zaryad-releases?label=latest&include_prereleases&style=for-the-badge&color=5ec8ff" alt="Latest release"></a>
  <a href="https://github.com/frostyworld12/zaryad-releases/releases"><img src="https://img.shields.io/github/downloads/frostyworld12/zaryad-releases/total?style=for-the-badge&color=4ade80" alt="Total downloads"></a>
  <img src="https://img.shields.io/badge/platform-Windows%2011-1f6feb?style=for-the-badge" alt="Windows 11">
  <img src="https://img.shields.io/badge/made%20with-Rust-dea584?style=for-the-badge&logo=rust&logoColor=white" alt="Made with Rust">
</p>

<p align="center">
  <strong>Wattbell</strong> keeps the battery levels of your mouse, keyboard, headset and other wireless devices right on the Windows 11 taskbar.
</p>

---

## Download

Everything is published on the [Releases page](https://github.com/frostyworld12/zaryad-releases/releases).

| | Installer | Portable |
|---|---|---|
| File | **`Wattbell-Setup.exe`** | **`Wattbell-portable.zip`** |
| How to use | Run it and choose a folder | Extract anywhere and run `wattbell.exe` |
| Start menu and Apps list | Yes | No |
| Autostart and desktop shortcut | Checkboxes in the installer | Enable autostart in the widget menu |
| Update | Run a new installer or use built-in auto-update | Replace `wattbell.exe` or use built-in auto-update |
| Uninstall | Start menu → Uninstall Wattbell, or Settings → Apps | `wattbell.exe --uninstall` |

> **Requirements:** Windows 11. No administrator rights are required.
>
> The binaries are not code-signed yet, so Windows SmartScreen may show a warning on first launch.

## What it does

- **Taskbar widget** — one clean ring gauge per device with the battery percentage next to it. Green above 50%, yellow from 21%, red up to 20%, blue while charging. A sleeping device dims and keeps its last reading for up to 30 minutes.
- **Wide device support** — Compx/LAMZU mice, AULA F75 and compatible keyboards, Razer Barracuda X, Logitech HID++ receivers, Razer, SteelSeries, HyperX, Corsair, DualSense/DualShock, Xbox controllers via XInput, Bluetooth devices with the Windows battery property, standard HID battery reports, and USB phones in file-transfer mode.
- **Low battery alerts** — per-device threshold from 1% to 50% with a second warning at half the threshold, plus a “Fully charged” notification when the battery reaches 100% on the cable.
- **Usage and history** — charge, activity, daily and monthly history, records and comparison screens. Everything stays in local CSV files next to the app.
- **Make it yours** — three themes (Graphite, Acrylic, Glass), three gauge styles (Ring, Liquid, Battery), animation modes, Windows accent color, taskbar position, icon size, spacing and drag-to-reorder. Russian and English UI.
- **Lightweight** — one native executable, no .NET, no background services, no telemetry. In idle mode it uses around 6 MB of private memory.

## Installation

1. Download `Wattbell-Setup.exe` from the [latest release](https://github.com/frostyworld12/zaryad-releases/releases/latest).
2. Run it and pick an installation folder (the default is `%LOCALAPPDATA%\Programs\Wattbell`).
3. Wattbell starts and places its widget on the taskbar.

**Left-click** the widget to open the device card. **Right-click** to open the menu: place on the taskbar, percentages, autostart, notifications, taskbar options and updates.

`F5` refreshes the readings, `Esc` closes the card.

## Automatic updates

Open **Right-click → Taskbar and updates**, enable **Check daily** and Wattbell will:

1. Check the public release feed on this repository over HTTPS (no GitHub account or GitHub CLI needed).
2. Download `Wattbell-Setup.exe` when a newer version is available.
3. Install it silently in the background, keeping your settings and history, and restart itself.

Pre-releases with numeric tags are included. Updates are installed only when no Wattbell window is open and the desktop is idle.

## Where data lives

Wattbell keeps everything in one folder, so the app can be moved as a whole:

- `wattbell.ini` — settings;
- `history.csv` — charge history;
- `activity.csv` — aggregated activity minutes (no key names, no window titles, no audio);
- `wattbell-probe.txt` — optional device diagnostic report, created by `wattbell.exe --probe`.

The app only asks devices for their battery level and never changes device settings. Except for the optional update check, it does not use the network.

## Diagnostics

Run from PowerShell in the app folder:

```powershell
.\wattbell.exe --probe
```

`wattbell-probe.txt` will appear next to the executable with detected devices, drivers and readings.

You can also give a custom name to a device in `wattbell.ini`:

```ini
name.3554:fa09=My keyboard
```

## Disclaimer

Wattbell is an unofficial project. It is not affiliated with Razer, LAMZU, AULA, HECATE, Logitech, SteelSeries, HP (HyperX), Corsair or Sony. Product names and protocols are mentioned only for compatibility.
