# Add Razer Mouse Control v0.9.6.5

This mod integrates battery, sensitivity and polling-rate monitoring into the native Windows 11 taskbar for the Razer DeathAdder V2 X HyperSpeed connected via its 2.4 GHz USB receiver (VID 1532, PID 009C).

It includes a customizable XAML taskbar indicator, three control-panel layouts, four DPI OSD layouts, seven themes and fourteen fixed accent colors plus Follow Windows. It reads stored DPI stages, supports explicit verified hardware edits and supports polling rates of 125, 500 and 1000 Hz. Hardware writes can be disabled. Unsupported hardware is not intentionally targeted.

The mod runs in the x86-64 Explorer process. Device communication is local via HID. The panel and OSD have independent layout and appearance settings. A read-only mode and fallback stage list are provided. Glass composition uses a Windows-specific API and has a solid fallback.

## Testing

- Device: Razer DeathAdder V2 X HyperSpeed, USB receiver.
- Windows version/build: Windows 11 Home 26H2 x64 (26300.10075).
- Windhawk version: 1.7.3.
- Tested scenarios: compilation, battery monitoring, DPI switching and OSD, panel DPI controls, hardware DPI stage editing, polling rate changes, Windows accent synchronization, settings changes, device reconnection, repeated mod disable/enable and Explorer restart. Developer-reported regression tests passed.
- Other models and Bluetooth have not been tested or implemented in this release.

## Source and credits

Project repository: https://github.com/Sewo-98/razer-mouse-control

AI disclosure: the project was developed via vibe coding with ChatGPT and iterative real-hardware testing by Sewo-98.

Acknowledgements: OpenRazer and uncoil (HID protocol references) and Taskbar Media Widget by uMk0 (taskbar host discovery approach). Project license: GPL-3.0-or-later, explicitly declared in the mod metadata and source comments. See https://github.com/Sewo-98/razer-mouse-control/blob/main/THIRD_PARTY_NOTICES.md for upstream credits. **Do not submit until the remaining provenance review and testing are complete.**

This pull request contains a single mod source file, including its embedded documentation and settings.
