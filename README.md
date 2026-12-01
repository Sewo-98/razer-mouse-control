# Razer Mouse Control

**Battery, sensitivity and polling rate — directly from the Windows 11 taskbar.**

Razer Mouse Control is a Windhawk mod that integrates a mouse battery indicator into the Windows 11 taskbar, adds on-screen notifications for DPI changes and low battery, and provides a compact control panel for supported hardware settings. It is designed to be useful without keeping the vendor configuration interface open.

**Current release candidate (pending fresh runtime tests):** 0.9.7.2 · **Tested device:** Razer DeathAdder V2 X HyperSpeed (2.4 GHz USB receiver) · **Platform:** Windows 11 x64; native ARM64 experimental

> Compatibility is intentionally limited to the tested mouse. Other Razer models and Bluetooth mode are not supported by this release. This is an independent community project, not an official Razer product.

## Contents

[Compatibility](#compatibility) · [Installation](#installation) · [Taskbar](#1-taskbar-indicator) · [Panel](#2-control-panel) · [OSD](#3-dpi-on-screen-display-osd) · [Appearance](#4-appearance-and-colors) · [DPI editing](#5-hardware-dpi-configuration) · [Polling rate](#6-polling-rate) · [Settings](#settings-reference) · [Troubleshooting](#troubleshooting) · [Development](#development--ai-assisted-coding)

## At a glance

- Native XAML taskbar indicator with automatic sizing, battery percentage, optional icon and optional current DPI.
- Click-to-open control panel with three layouts, seven themes and optional hardware controls.
- DPI change notification (OSD) with four layouts, adjustable size and position, optional stage markers and battery information.
- Automatic hardware DPI stage synchronization and verified editing of stored stages, with a manual read-only fallback list.
- Read and set polling rate: 125, 500 or 1000 Hz.
- Built-in low-battery warning OSD and customizable battery colors.
- Fifteen accent options (14 fixed colors and Follow Windows); separate themes for the panel and OSD.
- Local HID communication and no separate background application required beyond Windhawk.

![Razer Mouse Control — real interface](assets/hero.png)

*All UI images are actual captures from the author’s Windows 11 PC. The theme comparisons use a temporary screenshot-only build to show the panel and OSD simultaneously; the distributed source is the normal stable build. Display scaling, wallpaper and Windows composition can affect the appearance.*

## Compatibility

| Requirement | Supported / tested |
| --- | --- |
| Operating system | Windows 11 with the native XAML taskbar, x64; experimental native ARM64 |
| Device | Razer DeathAdder V2 X HyperSpeed |
| Connection | 2.4 GHz USB receiver, VID `1532`, PID `009C` |
| Other DeathAdder variants, other Razer mice | Not supported in this release |
| Bluetooth | Not supported |
| Windows 10 | Not supported |
| Windows 11 ARM64 | Experimental implementation; not hardware-tested |
| Razer Synapse | Not required for the implemented functions; avoid simultaneous hardware writes while testing |

The developer reports successful regression testing of v0.9.7.0 and successful retesting of the low-battery reconnect behavior in v0.9.7.1 on the supported physical mouse. Previously recorded test environment: Windows 11 Home 26H2 x64 (build 26300.10075), Windhawk 1.7.3. Compatibility with every Windows build, firmware revision, multi-monitor configuration and third-party taskbar modification has not been established. Additional device support is planned, not implemented. Version 0.9.7.2 adds a native ARM64 instruction decoder based on the referenced private taskbar layout. It fails closed on unknown patterns; hardware compatibility is unverified. Fresh v0.9.7.2 runtime tests are pending.

## Installation

### From the Windhawk catalog (after approval)

1. Install [Windhawk](https://windhawk.net/).
2. Open **Explore** or **Find mods**, then search for **Razer Mouse Control**.
3. Open the mod details and select **Install**.
4. Connect your mouse using its USB receiver. The indicator should appear when the device responds.
5. Click the indicator to open the control panel. Hover over it for a summary of the latest readings.
6. Open the mod's **Settings** tab to customize the appearance or turn hardware editing off.

The catalog installation method becomes available only once the official submission is accepted. Until then, use the manual method below.

### From source (before catalog publication or for development)

1. Download `razer-mouse-control.wh.cpp` from the project's release or source tree. Use a reviewed copy, not an unknown executable.
2. In Windhawk, select **Develop** and create a new mod (or load the source file directly if that option is available in your version).
3. Replace the entire editor content with the downloaded source and compile the mod.
4. Enable it and connect your USB receiver. Check the compilation output if the indicator does not appear.
5. If an earlier local copy is installed, disable it first rather than running two instances of the same mod.

**Mod ID:** `razer-mouse-control` (since v0.9.7.2). Settings associated with the previous development ID `razer-battery-indicator` do not migrate automatically. Record preferences and configure the new instance as needed; this does not reset hardware settings stored on the mouse.

For developer instructions see the [Windhawk mod creation guide](https://github.com/ramensoftware/windhawk/wiki/Creating-a-new-mod).

## 1. Taskbar indicator

![Taskbar indicator styles](assets/taskbar-styles.png)

![Current DPI, hover and tooltip](assets/taskbar-features.png)

The indicator is inserted into the native taskbar XAML layout. Its width is measured from the contents rather than set to a fixed number of pixels. A rounded highlight appears on hover. You can independently adjust the font, icon size, spacing and margins, without replacing the entire taskbar.

### Indicator styles

| Style | Display |
| --- | --- |
| Percentage | Battery percentage only |
| Battery icon + percentage | Battery outline with charge fill and numeric percentage |
| Mouse icon + percentage | Mouse icon and percentage side by side |
| Battery icon only | Battery outline with charge fill |

Optionally append current DPI, use bold text, and show or hide the percent sign. When the mouse is disconnected, choose between hiding the indicator, displaying text, or showing a crossed-out mouse icon.

### Placement

- **Before system tray** — default and fallback position.
- **Before quick settings** — near the system controls.
- **Before clock** — immediately before the notification/date and time area when the appropriate anchor is available.
- **After system tray** — at the end of the supported tray host.

Taskbar internals vary across Windows releases and other Windhawk mods. If a placement anchor cannot be resolved safely, the mod falls back to **Before system tray**. Positive vertical alignment offset moves the contents down; negative values move them up. Margins and spacing are in device-independent pixels (DIP).

### Tooltip and interaction

Hover to view the device name, battery level, current DPI (if monitoring and tooltip display are enabled), and actual polling rate. Unavailable readings are shown as unknown or `-- Hz`; a battery value under verification may be labeled last known. Click to open the control panel or click to refresh if the panel is disabled.

## 2. Control panel

![Modern, Compact and Dashboard](assets/panel-layouts.png)

Choose **Panel | Layout** to switch between:

| Layout | Arrangement |
| --- | --- |
| Modern | Battery and charge bar above a prominent sensitivity value |
| Compact | Battery and DPI side by side, with a smaller overall footprint |
| Dashboard | Separate battery and sensitivity cards |

Each layout shares the same controls and hardware state. The header includes an optional device name, a Refresh icon, and an Edit DPI stages icon when hardware editing is available. The battery, current sensitivity and polling rate remain readable even when the controls are hidden.

### Read-only or minimal mode

![Hardware controls, hidden controls and read-only mode](assets/hardware-controls.png)

- Disable **Panel | Allow hardware changes** to prevent hardware writes from the panel. Monitoring remains available.
- Disable **Panel | Show hardware controls** to hide the DPI buttons, edit icon and polling-rate buttons. Current battery, DPI, polling rate and Refresh remain visible.
- Disable **Panel | Show device name** to reduce the header; the action controls remain accessible.

The panel's theme may be selected independently or set to **Match OSD**. Its content width is adjustable between 260 and 420 DIP.

## 3. DPI on-screen display (OSD)

![Four DPI notification layouts](assets/osd-layouts.png)

The OSD appears when a change to the mouse's sensitivity is detected. It displays the latest validated reading, not an assumed next stage. DPI changes made through the control panel do not normally produce a duplicate OSD while that panel is open.

| Layout | Arrangement |
| --- | --- |
| Classic | Centered DPI value, stage markers and battery footer |
| Compact | DPI and optional battery on one row, with stage markers below |
| Fluent | System-style sensitivity label, large DPI value and a progress indicator |
| Minimal | Large numeric value, smaller unit label and dot-style stage markers |

Choose Compact, Normal or Large size independently of the layout. The OSD automatically fits its enabled content. Select Bottom center, Top center, Bottom right, Top right or Center; use **Vertical offset (DIP)** for finer positioning. A positive offset raises the notification; a negative offset lowers it. The OSD is placed within the work area of the monitor nearest the cursor and uses that monitor’s effective display DPI for scaling and the vertical offset.

The device name, mouse icon, battery icon and percentage, DPI stage markers, and stage number are independently configurable. Duration is adjustable from 1 to 10 seconds. Startup notification is optional. No fade or slide animations are used.

Glass themes use Windows composition and may render differently from the native XAML flyout. Glass OSD corners are intentionally not forced to round; solid presets are rounded. A solid fallback is used if the glass composition is unavailable.

## 4. Appearance and colors

[Compare all seven themes](assets/themes.png) · [Original screenshot gallery](docs/SCREENSHOTS.md)

![Tinted Glass theme](assets/screenshots/theme-tinted-glass.png)

The panel and OSD offer seven named themes: **Tinted Glass**, **Windows Acrylic**, **Fluent Dark**, **Minimal Dark**, **Dark Gray**, **Minimal Light** and **OLED Black**. The glass presets use a fixed, light tint; there is no separate tint-intensity control. Windows controls the actual blur and backdrop behavior. The two components use different rendering technologies, so their materials may not be pixel-identical.

Fourteen fixed accent colors: Razer green, White, Blue, Red, Orange, Amber, Yellow, Purple, Pink, Magenta, Cyan, Teal, Mint and Lavender. The accent is shared by the active DPI stage and polling-rate controls in the panel and stage markers in the OSD.

**Follow Windows** (the default) reads the current system accent as an exact RGB color, not a match to the fixed palette. It follows changes reported by Windows, including wallpaper-driven changes when applications such as Wallpaper Engine update the system accent. The mod uses UISettings color-change events and applies the new color through its existing worker. Text on selected controls uses adaptive black/white contrast. No direct Wallpaper Engine integration is needed.

Battery coloring is independent of the accent. Dynamic mode uses:

| Charge | Color |
| --- | --- |
| 26–100% | White (dark readable foreground on a light background) |
| 16–25% | Orange |
| 0–15% | Red |

Alternatively select White or Razer Green as a fixed battery color. Low-battery notifications have their own configurable threshold, independent of the dynamic color ranges.

## 5. Hardware DPI configuration

The mod reads current sensitivity and, when supported, the mouse's stored table of DPI stages. Up to five distinct, linked X/Y values from 100 to 14000 DPI are accepted. It can identify the active hardware stage and synchronize the stage display. If the hardware table cannot be read, it uses the configured fallback list (or retains the last confirmed table on a transient read failure). The fallback setting itself does not write to the mouse.

### Select a DPI value

1. Click the taskbar indicator to open the panel.
2. Ensure **Panel | Allow hardware changes**, **Panel | Show hardware controls** and **Device | Monitor DPI** are enabled.
3. Click the desired DPI button. The mod sends the request and verifies the actual reading.
4. If the change is not confirmed, use Refresh and check the actual value before trying again.

### Edit the stored hardware stages

![Hardware DPI stage editor with five editable stages, Save to mouse and polling rate controls](assets/screenshots/panel-edit-dpi.png)

*Actual hardware editor on the author’s mouse. The values shown are examples of the current device configuration, not required defaults.*

1. Enable **Device | Read DPI stages from mouse** and the hardware controls.
2. Click the pencil icon beside Refresh. It is shown only when the hardware stage table was successfully read, a valid active stage is available and editing is allowed.
3. Enter the desired values in the stage editor. Use distinct integers between 100 and 14000, with the same DPI for the X and Y axes.
4. Click **Save to mouse**. The mod rechecks the table before the write and verifies the complete table afterward.
5. Check the values again and test the physical DPI switch. Refresh if a write is not confirmed.

The editor preserves the existing number of stages and active stage during table writes; adding or deleting stages is not supported. Asymmetric X/Y and ambiguous tables are not edited. Saving Windhawk's general settings does not automatically write a new hardware table. Hardware writes are explicit and may persist in the mouse; record the original settings before experimenting. Do not edit the same table in Synapse at the same time. Disable the mod or hardware editing if you only want monitoring.

## 6. Polling rate

| Setting | Nominal report interval |
| --- | --- |
| 125 Hz | 8 ms |
| 500 Hz | 2 ms |
| 1000 Hz | 1 ms |

The panel and tooltip display the rate read from the receiver. To change it, enable hardware controls and click a supported rate in the panel. The mod verifies the change by reading the device again. If a rate cannot be read, the rate buttons are hidden and the current value is shown as `-- Hz`. No rate is forced on startup or settings save. A hardware polling-rate change may persist after disabling the mod; verify and restore the desired rate manually.

Mouse polling rate is the report frequency of the device. It is **not** the mod's own HID sensitivity-query interval and does not directly set the speed of the OSD.

## 7. Battery notifications and performance

![Low battery notification](assets/battery-notification.png)

*Real captures of the new warning OSD in Tinted Glass, Minimal Dark and Minimal Light. The warning at 33% was demonstrated with a custom threshold; the default is 15%.*

![Disconnected states](assets/disconnected.png)

The default battery refresh interval is 300 seconds. A configurable low-battery threshold (15% by default) triggers the mod's own on-screen warning at or below the threshold. It does not create a Windows toast sender or require Windows notification permissions. The warning uses the selected OSD theme, size and monitor scaling, appears at bottom center with the configured vertical offset, and is scheduled to disappear after six seconds. It uses the configured battery color mode. The DPI OSD and warning share a display surface, so subsequent DPI changes or opening the control panel may replace or dismiss the warning.

The warning is latched during the same low-battery episode. A confirmed level above the threshold re-arms it. A confirmed device removal or repeated failed battery queries can re-arm the warning on the next successful reconnection. Saving settings alone does not reset the latch. A single failed HID query does not re-arm it.

The HID worker retains one selected device handle for subsequent reads and explicit writes. Candidate HID paths are filtered by VID/PID before opening; device attributes and feature reports are still validated. A worker-owned message-only window listens for matching HID arrival/removal events to trigger immediate handling. While disconnected, the configured periodic retry remains active (default 3 seconds), including when the receiver is absent; this allows recovery when the receiver stays attached but the mouse sleeps or is switched off, and when notifications are unavailable. This is a reduced-scope fallback, not a fully event-only discovery mechanism.

DPI is normally queried every 200 ms by default and temporarily at up to 100 ms intervals for 1.5 seconds after a change (or the configured shorter interval). Adaptive DPI polling is enabled by default and slows polling to at least 750 ms after 30 seconds without DPI changes when the panel is closed. Explicit intervals within the same mod ID are retained, including 250 ms; the new ID starts with its own settings. Hardware stage-table reads are scheduled roughly every 30 seconds; polling-rate reads roughly every 30 seconds with the panel open and every 60 seconds when it is closed. Additional queries are deferred during rapid DPI activity and visible OSD. Windows accent updates use an event subscription and the existing worker. These are scheduling targets, not measured hardware response times; battery-life impact has not been measured.

## Settings reference

All names below refer to the English settings in version 0.9.7.2. Defaults are the declared Windhawk defaults; existing user settings may differ.

### Taskbar

| Setting | Default | Description |
| --- | --- | --- |
| Indicator style | Mouse icon + percentage | Four battery display variants |
| Position | Before system tray | Four positions, subject to available XAML anchors |
| Left margin (DIP) | 4 | Outer left spacing, 0–32 |
| Right margin (DIP) | 4 | Outer right spacing, 0–32 |
| Vertical alignment offset (DIP) | 0 | -8 to +8; positive moves down |
| Spacing between elements (DIP) | 4 | Inner spacing, 0–16 |
| Show current DPI | Off | Add sensitivity to indicator |
| Font size | 14 | 8–32 |
| Icon size | 18 | 10–32 |
| Bold text | On | Emphasize indicator text |
| Show percent sign | On | Display % with numeric battery |
| Show DPI in tooltip | On | Include sensitivity in tooltip when monitoring is active |

### Panel

| Setting | Default | Description |
| --- | --- | --- |
| Enable control panel | On | Click opens the flyout; if off, click refreshes |
| Layout | Modern | Modern, Compact or Dashboard |
| Theme | Match OSD | Match OSD or select one of seven themes |
| Width (DIP) | 300 | 260–420 |
| Show device name | On | Optional header title |
| Allow hardware changes | On | Permit explicit hardware writes; disable for read-only mode |
| Show hardware controls | On | Show stage buttons, edit icon and rate buttons where supported |

### OSD

| Setting | Default | Description |
| --- | --- | --- |
| Enable DPI notification | On | Show notification on DPI changes |
| Layout | Classic | Classic, Compact, Fluent or Minimal |
| Theme | Tinted Glass | Seven material presets |
| Size | Normal | Compact / Normal / Large (82 / 100 / 120% scale) |
| Position | Bottom center | Five screen locations |
| Vertical offset (DIP) | 0 | -2000 to +2000; positive raises OSD, clamped to work area |
| Duration (seconds) | 3 | 1–10 seconds |
| Accent color (OSD / Panel) | Follow Windows | 14 fixed colors or exact live system accent |
| Show device name | Off | Optional title |
| Show mouse icon | Off | Optional mouse graphic |
| Show battery icon and percentage | On | Show the last available battery reading |
| Show DPI stages | On | Show stage markers / progress |
| Show stage number | Off | Optional current stage text |
| Show DPI on startup | Off | Show notification when initialized |

### Battery

| Setting | Default | Description |
| --- | --- | --- |
| Indicator color | Dynamic | White / orange / red; fixed White or Razer Green optional |
| Low battery warning OSD | On | Enable the built-in warning |
| Low battery threshold (%) | 15 | 1–100% |
| Refresh interval (seconds) | 300 | 15–3600 seconds |

### Device

| Setting | Default | Description |
| --- | --- | --- |
| Disconnected device appearance | Hide indicator | Hide, show text, or show crossed-out mouse |
| Monitor DPI | On | Read current sensitivity and enable related functionality |
| Read DPI stages from mouse | On | Automatic hardware table synchronization |
| Fallback DPI stages | 400,800,1600,3200,6400 | Comma-separated fallback; not a stored-table write |

### Advanced

| Setting | Default | Description |
| --- | --- | --- |
| DPI read interval (ms) | 200 | 50–10000; explicitly configured values are retained |
| Adaptive DPI polling | On | Slows to at least 750 ms after 30 seconds without a DPI change when the panel is closed |
| Reconnection interval (seconds) | 3 | Disconnected retry/fallback, 1–30 seconds; HID events also trigger immediate handling |

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| No indicator | Confirm exact device model, USB receiver mode, mod enabled, and that the Windows 11 taskbar is supported. Wake the mouse and allow reconnection; disconnected appearance may be set to Hide. |
| Indicator is in the wrong position | Try Before system tray. Other tray customization mods or Windows builds can change anchors. |
| Battery shows last known value | Wait for verification or click Refresh. Check connection and battery. |
| DPI stage values do not match Synapse | Enable automatic reading and monitoring, click Refresh, and check fallback settings. Unsupported stage tables are not editable. |
| Edit icon or rate buttons missing | Check Show hardware controls, Allow hardware changes (for editing), connection, and whether hardware reading succeeded. |
| Write not confirmed | Refresh, confirm the real value, and close other device configuration tools before retrying. Do not assume the previous configuration was restored automatically. |
| OSD reacts slowly | Adaptive DPI can increase idle reaction time. If necessary, reduce the configured DPI read interval or disable adaptive polling; this increases HID traffic. |
| Glass looks different or flickers | Try a solid theme. Glass is dependent on Windows composition and the OSD intentionally uses square corners for glass. |
| No low-battery warning | Check Battery / Low battery warning OSD (in mod settings), threshold and a valid battery reading. The same episode is latched; a confirmed reconnect or charge recovery re-arms it. Windows toast settings are not used. |
| Explorer or taskbar becomes unstable | Disable the mod, restart Explorer if needed, and report reproduction steps. |

## Safety, privacy and limitations

This mod runs inside `explorer.exe`. It uses local Windows HID feature reports and changes device settings only through explicit hardware controls. The mod does not create, update or delete a notification identity in the registry. If you used a development version that registered a toast sender, you may remove only the old `HKCU\Software\Classes\AppUserModelId\Windhawk.RazerMouseControl` key manually after disabling that version. No migration is performed by v0.9.7.2. Disabling the mod does not undo settings already written to the mouse. The source has no apparent networking or telemetry implementation; this is a source-level observation, not an independent security audit.

For development builds only, if the old notification key still exists, run the following command after disabling the old mod (an absent key needs no action):

```cmd
reg delete "HKCU\Software\Classes\AppUserModelId\Windhawk.RazerMouseControl" /f
```

This is not a full replacement for Synapse. RGB effects, macro editing, button remapping, firmware upgrades and other unimplemented features are outside the scope of this version.

For bug reports, include the mod version, Windows version/build, device model and connection mode, DPI settings, whether Synapse is running, reproduction steps and relevant Windhawk logs. Remove personal data before sharing screenshots or logs.

## Development & AI-assisted coding

Razer Mouse Control is a personal **vibe coding** project created by [Sewo-98](https://github.com/Sewo-98) with ChatGPT and Codex as AI-assisted development tools. It began as a simple battery indicator and evolved through iterative feature requests, interface design, code generation, debugging and optimization. The author defines the requirements, makes design decisions and tests the mod on a real Razer DeathAdder V2 X HyperSpeed. AI-generated code is not a substitute for review or compatibility testing. Community code reviews, reports and contributions are welcome.

## Acknowledgements

- [Windhawk](https://github.com/ramensoftware/windhawk) and its modding community.
- [OpenRazer](https://github.com/openrazer/openrazer) — hardware protocol reference.
- [uncoil protocol documentation](https://uncoil.justinthevoid.com/docs/protocol/) — additional DPI stage protocol reference.
- [Taskbar Media Widget](https://github.com/ramensoftware/windhawk-mods/blob/main/mods/taskbar-media-widget.wh.cpp) — taskbar host discovery approach, as credited in the source.
- [Multirow taskbar for Windows 11 (m417z)](https://github.com/ramensoftware/windhawk-mods/blob/78f40bffb1abca521b5d833e58708df50bec028e/mods/taskbar-multirow.wh.cpp#L653-L681) — ARM64 instruction-layout reference (GPLv3).

Razer and DeathAdder are trademarks of their respective owner. This project is independent and is not affiliated with or endorsed by Razer.

## Development Roadmap

Razer Mouse Control is under active development. Future updates will focus on usability, customization, device compatibility and overall reliability.

### Planned improvements

- [ ] **Improved screenshots and project presentation** — improve the quality, consistency and presentation of screenshots in the GitHub README, release descriptions and Windhawk mod page.
- [ ] **Dedicated configuration window** — introduce an easily accessible settings window directly from the taskbar control panel, without requiring users to open the Windhawk interface. Configuration should remain synchronized with Windhawk mod settings.
- [ ] **Extended Razer device support** — expand compatibility to additional Razer mouse models, including automatic device detection and device-specific hardware capability detection.

### Continuous improvements

- Performance optimization and resource efficiency.
- Stability and Windows compatibility improvements.
- User interface and customization refinements.
- Community-driven features and bug fixes.

The roadmap is subject to change based on community feedback, hardware availability and technical feasibility. No fixed release dates are currently planned.

Feature requests and suggestions are welcome in [GitHub Issues](https://github.com/Sewo-98/razer-mouse-control/issues).

## License

Razer Mouse Control is licensed under the [GNU General Public License version 3 or later (GPL-3.0-or-later)](LICENSE). Copyright (C) 2026 Sewo-98 (project contributions). The software is provided without warranty. See [third-party notices](THIRD_PARTY_NOTICES.md) for upstream credits and licensing terms, and [release review](docs/RELEASE_REVIEW.md) for review history and remaining provenance limitations.
