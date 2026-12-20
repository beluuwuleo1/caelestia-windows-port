# Caelestia on Windows

> **Unofficial Port Notice:** This is an independent, community-driven Windows 10/11 port of the **Caelestia** desktop shell powered natively by Qt 6 / QML via [quickshell-windows](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fnunreasonable%2Fquickshell-windows). It is **not** affiliated with or supported by the upstream Linux/Hyprland or KDE Plasma maintainers. Please open Windows-specific issues here rather than on upstream repositories.

Caelestia is known on Linux for its fluid, morphing desktop shell—edge-integrated bars, animated drawers, dynamic wallpaper-driven theming, dashboards, and launchers. By pairing the original QML design language with `quickshell-windows` (which replaces Wayland/Hyprland backends with Win32, COM, WinRT, and Direct3D 11), Caelestia can run **natively** on Windows without WSL, a VM, or an Electron rewrite.

## How It Works

Instead of rebuilding a desktop engine from scratch, this project sits on top of [quickshell-windows](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fnunreasonable%2Fquickshell-windows):

- **Qt 6 + Direct3D 11 Rendering:** Runs frameless, translucent, hardware-accelerated QML panels directly on Windows 10/11 (`qs.exe` for console debugging, `qsw.exe` for headless background launch).
- **Native Shell Integration:** Maps `PanelWindow` / exclusive zones to Windows `SHAppBarMessage` appbars, virtual desktops to workspaces, Explorer tray icons to `Services.SystemTray`, and toast notifications to `UserNotificationListener`.
- **Hot Reload:** Save changes to `.qml` files and see the UI update live.

## Quick Start

### 1. Install `quickshell-windows`

Review the installer first if you prefer, then run in PowerShell:

```powershell
irm https://raw.githubusercontent.com/nunreasonable/quickshell-windows/main/windows/install.ps1 | iex
```

### 2. Clone the Caelestia QML shell

```powershell
git clone https://github.com/caelestia-dots/shell.git "$HOME\.config\quickshell\caelestia"
```

### 3. Run in debug mode (recommended first launch)

```powershell
qs.exe -p "$HOME\.config\quickshell\caelestia"
```

Use **`qs.exe`** while testing so QML warnings and missing module errors print straight to your terminal. Once everything loads cleanly, switch to **`qsw.exe`** so no console window stays open.

## Current Compatibility & Known Gaps

Because upstream Caelestia was built for Arch/Hyprland (and KDE Plasma 6 in `caelestia-kde`), several Linux-specific pieces require Windows stand-ins or stubs as this port progresses:

| Area | Status on Windows |
| --- | --- |
| Qt 6 / QML layout, bars, drawers & animations | Runs natively via `quickshell-windows` (Direct3D 11) |
| AppBar edge reservation & multi-monitor placement | Supported via `SHAppBarMessage` |
| Virtual desktops as workspaces | Supported (`VirtualDesktopAccessor` / registry fallback) |
| Notification mirroring & system tray | Supported via WinRT / Explorer notification area |
| Custom C++ QML plugins (`libcava`, PipeWire) | Needs Windows replacements or optional stubs |
| `caelestia-cli`, `ddcutil`, `brightnessctl`, `power-profiles-daemon` | Linux-only; requires Windows CLI/WinRT equivalents |
| Windows lock screen replacement (`LogonUI.exe`) | Out of scope (OS security restriction) |
| Reserved `Win+*` shortcuts (`Win+L`, `Win+Tab`, `Win+V`) | Not overridden; remap to safe chords (`Alt+Space`, `Ctrl+Alt+*`) |

## Contributing

Right now the highest-impact contributions are:
1. Running `qs.exe -p ...` on Windows 10/11 and filing logs of missing QML imports or broken services.
2. Replacing Linux-only helper commands (`ddcutil`, `brightnessctl`, `caelestia wallpaper`, etc.) with clean Windows equivalents.
3. Testing multi-monitor DPI scaling and refresh-rate behavior.

## Credits & License

- **Design Language & Original Shell:** [`caelestia-dots/shell`](https://github.com/caelestia-dots/shell) by `@soramanew`
- **KDE Plasma 6 Port:** [`caelestia-kde/caelestia`](https://github.com/caelestia-kde/caelestia) (`ladybug-me`, `0xSolanaceae`, and contributors)
- **Windows Quickshell Runtime:** [nunreasonable/quickshell-windows](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fnunreasonable%2Fquickshell-windows)

Licensed under **GPL-3.0-or-later** to stay compatible with upstream Caelestia.
