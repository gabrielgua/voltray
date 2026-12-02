<p align="center">
  <img src="assets/voltray-256.png" width="96" alt="Voltray icon">
</p>

<h1 align="center">Voltray</h1>

<p align="center">
  <b>The battery of every wireless mouse, keyboard, headset and controller, right on your Windows taskbar.</b><br>
  A tiny native app. No vendor software, no accounts, no telemetry.
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/gabrielgua/voltray?label=download&color=16a34a" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/Windows-10%202004%2B%20%7C%2011-0078d4" alt="Windows 10 2004+ and 11">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/gabrielgua/voltray?color=6b7280" alt="MIT license"></a>
</p>

<p align="center">
  <img src="docs/images/hero.png" alt="The Voltray window and the quick panel with six devices">
</p>

> **Early days (v0.1).** Logitech receivers and Titorion keyboards are tested on real hardware; Bluetooth is implemented but still waiting for a real-device report ([help wanted](#device-support)). The interface is in Brazilian Portuguese for now; English is on the [roadmap](#roadmap).

## Highlights

### A window where the card *is* the battery

Every device gets a card whose background fills up to its battery level: green, yellow, orange, red. Time remaining is estimated from the device's own drain history, disconnected devices fade out, and a click opens the device's options (tray icon, notifications, category). Light and dark, following Windows.

<p align="center"><img src="docs/images/window.png" alt="The compact window in dark and light themes"></p>

### Charging, animated

While a device charges its card comes alive. Pick the animation you like in the settings; Windows' "reduce animations" setting is respected.

<p align="center"><img src="docs/images/charging.gif" alt="The three charging animations: Stream, Bubbles and Sparks"></p>

### Quick panel, one click away

Click the Voltray icon (or just hover the taskbar text) and a panel slides up above the tray with every connected device, each tile filled to its level. It is drawn by the background app itself with Direct2D on a blurred acrylic backdrop, so it opens instantly.

<p align="center"><img src="docs/images/panel.png" alt="The quick panel in dark and light themes"></p>

### On the taskbar, or in the tray

Show the batteries **written on the taskbar** next to the tray, in three styles, the way the clock is: same font, same crispness, and gone whenever the taskbar is (auto-hide, full-screen games and videos).

<p align="center"><img src="docs/images/taskbar.png" alt="The three taskbar styles: icon and number, with a level bar, and compact"></p>

Or keep classic **tray icons**: one per device category or one per device, in four styles that stay readable at 16 px, with 22 symbols to choose from.

<p align="center"><img src="docs/images/tray-icons.png" alt="The four tray icon styles in the tray: bar, vertical bar, colored and number"></p>

### Settings you can see

Every appearance option is shown as a picture drawn by the real renderer. Low-battery alerts are rules you write: as many as you want, each with its own limit, message and priority, plus a test button. They warn once per discharge, never while charging, and respect Do Not Disturb (including the automatic one during games).

<p align="center"><img src="docs/images/settings.png" alt="Appearance settings and low-battery alert rules"></p>

### Light on your PC

The background app is a ~7 MB native executable that idles at **~10 MB of memory and ~0 % CPU**. The settings window is a separate process that only runs while it is open. Logitech devices are read directly over HID++, with or without G HUB running.

## Device support

Voltray only shows what a device reports. Some devices never report their battery to the PC, and no software can read it from them.

| Source | Status | Notes |
|---|---|---|
| Logitech LIGHTSPEED / Unifying / Bolt receivers (HID++ 2.0) | ✅ Working | Exact percentage on newer devices (feature 0x1004), estimated from voltage on older ones. Charging detected when the cable is plugged in. Tested: PRO X Superlight 2. |
| Titorion 2.4 GHz keyboards (receiver 056D:C077 / C088) | ✅ Working | Exact percentage and charging state, with the same read-only query as the vendor's web app. |
| Bluetooth Classic headsets (HFP) | 🧪 Implemented, untested | The level Windows shows in Settings, pushed on change. |
| Bluetooth LE | 🧪 Implemented, untested | The level Windows reads, or the GATT Battery Service with notifications as fallback. |
| Xbox controllers (GameInput) | 🗓 Planned | |
| DualSense / DualShock | 🗓 Planned | |
| Razer, SteelSeries, HyperX, Corsair | 🔬 Needs research | Proprietary protocols, one provider per vendor. |
| 8BitDo Ultimate 2 | ❌ Not for now | Its 2.4 GHz receiver does not expose the battery in XInput mode; even the official software hides it. |
| Generic 2.4 GHz dongles | ❌ Not possible | They do not send battery information. |

Your device is not detected? Run `HidppProbe.exe --list` (Logitech) or `BluetoothProbe.exe` (Bluetooth) and open a [device support issue](../../issues/new?template=device-support.yml). Bluetooth reports are especially welcome.

## Install

Download the latest version from [**Releases**](../../releases/latest):

- **Voltray-x.y.z-setup.exe**: the installer. Installs for your user only (no admin rights), adds a Start menu entry and can start Voltray with Windows. Updating keeps your settings.
- **Voltray-x.y.z-portable.zip**: no installation. Extract anywhere and run `Voltray.exe` (keep the `settings` folder next to it).

Requires 64-bit Windows 10 version 2004 or later. Windows 11 recommended (acrylic, rounded corners).

<details>
<summary><b>Windows says "Windows protected your PC"</b></summary>

The files are not code-signed yet, so SmartScreen warns the first time. Click **More info → Run anyway**. The release files are built from this repository by [GitHub Actions](.github/workflows/release.yml).
</details>

<details>
<summary><b>My tray icon is hidden</b></summary>

New tray icons go to the overflow (^) area by default; Windows leaves that choice to you. To pin one, open **Settings → Personalization → Taskbar → Other system tray icons** and turn Voltray on. Each Voltray icon (each category, or each device) has its own entry. Or switch to the taskbar text in Voltray's settings.
</details>

<details>
<summary><b>How does the taskbar text work?</b></summary>

Windows 11 has no API for adding things to the taskbar, so Voltray does what tools like TrafficMonitor do: it attaches a small transparent window to the taskbar, just left of the tray. It moves with the tray, follows the light/dark theme and the display scale, and hides with the taskbar. The tray keeps one Voltray icon as a way back in case a Windows update changes the taskbar.
</details>

## Build from source

```bash
git clone https://github.com/gabrielgua/voltray
cd voltray
dotnet publish src/Voltray -c Release -r win-x64 -o artifacts/publish/Voltray
dotnet publish src/Voltray.Settings -c Release -o artifacts/publish/Voltray/settings
```

Run `artifacts/publish/Voltray/Voltray.exe`; the `settings` folder must stay next to it. Requirements: the [.NET 10 SDK](https://dotnet.microsoft.com/download) and the Visual Studio C++ build tools (for NativeAOT). The installer is built with [Inno Setup](https://jrsoftware.org/isinfo.php) from [installer/voltray.iss](installer/voltray.iss); pushing a `v*` tag builds and publishes a release.

Handy flags for screenshots and testing: `Voltray.exe --panel-preview x,y [dark|light]`, `Voltray.exe --taskbar-preview <IconNumber|IconNumberBar|Compact> [count]`, and `Voltray.Settings.exe --demo [Stream|Bubbles|Sparks] --theme dark|light`.

## Architecture

```
Voltray.exe (background, Win32 + NativeAOT, ~7 MB)
 ├─ Providers ── Logitech HID++ · Titorion · Bluetooth · ...   report devices + readings
 ├─ DeviceRegistry ── classification, user overrides, last-known state
 ├─ BatteryAlerts / HistoryStore ── alert rules, drain history and time remaining
 ├─ TrayManager ── icons per category or per device, tooltips, menus
 ├─ TrayPanel ── quick panel, Direct2D on an acrylic backdrop
 └─ TaskbarWidget ── devices written on the taskbar next to the tray (optional)
      └─ Voltray.Rendering ── tray icons, taskbar text (Direct2D/DirectWrite), shared with the window

Voltray.Settings.exe (WinUI 3, started on demand, exits when closed) ◄── named pipe ──► Voltray.exe
```

The window runs as a separate process because WinUI 3 keeps ~100 MB in memory after its window closes. See [docs/architecture.md](docs/architecture.md) and the [phase 0 measurements](docs/phase0.md).

## Roadmap

- **Done:** Logitech HID++ and Titorion providers, Bluetooth HFP + BLE (untested on hardware), tray icons in four styles, taskbar text in three styles, quick panel, compact window with charging animations, alert rules and native notifications, battery history with time remaining, installer and portable releases.
- **Next:** winget, a 7-day history chart, English interface, code signing.
- **Later:** Xbox / PlayStation controllers, Razer, SteelSeries, HyperX and Corsair receivers.

## Contributing

Contributions are welcome, especially new device providers and device reports. Read [CONTRIBUTING.md](CONTRIBUTING.md) and [docs/adding-a-provider.md](docs/adding-a-provider.md).

## License

[MIT](LICENSE). Icons from the [Hugeicons](https://hugeicons.com) free set, MIT ([license](assets/icons/LICENSE-hugeicons.md)). Voltray is not affiliated with Logitech, Titorion or any other device manufacturer. Product names are trademarks of their owners.
