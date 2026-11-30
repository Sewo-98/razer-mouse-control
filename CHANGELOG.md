# Changelog

## 0.9.6.5 — Security & stability release candidate

- Accept only internally registered taskbar dispatch requests, matching token, thread and window; no message-supplied pointers.
- Isolate taskbar UI settings from the HID/OSD worker settings.
- Service synchronous messages while waiting for worker shutdown.
- Validate HID payload length, report type, packet count and CRC; report transaction echo mismatches diagnostically.
- Preserve stage record indices and trailing record bytes when writing DPI stages.
- Add taskbar COM pointer/vtable checks before QueryInterface.
- No UI, settings or compatibility changes intended. Developer regression testing passed on Windows 11 Home 26H2 (build 26300.10075) with Windhawk 1.7.3.
- Selected GPL-3.0-or-later; added license text, explicit source declaration and third-party notices. Historical source provenance review is still pending.

## 0.9.6.4 — Initial public release candidate

- Native XAML taskbar battery indicator with four display styles, automatic sizing, four placement choices, configurable margins, optional DPI and hover tooltip.
- Three control-panel layouts with optional hardware controls, battery, DPI and polling rate; edit and refresh actions.
- Four DPI OSD layouts with configurable size, position, duration and visible content.
- Seven shared material presets, fourteen fixed accent colors and Follow Windows (live system accent) and independent dynamic battery warning colors.
- Automatic reading of stored DPI stages, fallback configuration and explicit verified DPI stage writes.
- Read and set polling rate (125, 500, 1000 Hz), also shown in the tooltip.
- Low-battery notifications with a per-episode latch and configurable threshold.
- Background HID polling with fast DPI response and deferred secondary queries.

Compatibility: Windows 11 x86-64, Razer DeathAdder V2 X HyperSpeed via 2.4 GHz USB receiver (1532:009C). Other devices and Bluetooth are outside this release's scope. Public release is pending final metadata, licensing and review.
