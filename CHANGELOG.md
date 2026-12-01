# Changelog

## 0.9.7.2 — Code Cleanup

- Rename the mod ID to `razer-mouse-control` and source file to `razer-mouse-control.wh.cpp` before catalog publication. Previous development settings are not automatically migrated.
- Remove legacy AUMID registry cleanup, obsolete theme migration, redundant comments and window-class version suffixes.
- Release the backing storage of XAML vectors on the taskbar UI thread; retain `no_destroy` for process exit safety.
- Use Windhawk SDK RAII string settings and remove unused shell32 and registry library dependencies.
- Identify the supported mouse in the mod description.
- Add a native ARM64 taskbar instruction decoder and enable `x86-64` architecture metadata. Unsupported private layouts fail closed; ARM64 runtime is untested.
- Refresh publication documentation and attribution. Fresh runtime tests for this version are pending.

## 0.9.7.1 — Low-battery reconnect fix

- Re-arm the low-battery warning after confirmed HID removal or repeated battery query failures, upon a valid reconnect sample. Preserve the existing episode latch across settings changes and isolated failures.
- Developer reports successful retesting of the warning on reconnect.

## 0.9.7.0 — Review & stability update

- Replace Windows toast notifications with a built-in low-battery OSD; remove the exact legacy AUMID key at initialization without registering a new sender.
- Change default DPI query interval to 200 ms and enable adaptive DPI polling; remove the forced 250-to-75 ms migration. Use a 100 ms temporary fast interval when the configured interval is longer.
- Retain the selected HID handle in the worker, prefilter supported VID/PID paths before opening, and keep attribute/report validation.
- Register HID device notifications on a worker-owned message-only window; keep periodic disconnected retries as fallback (3 s by default).
- Register OSD and notification classes with the mod's own module handle and reject registration failures instead of reusing stale classes.
- Calculate OSD dimensions and vertical offset using the target monitor's effective DPI.
- Keep amd64-only metadata; native ARM64 decoding has not been verified or implemented. Preserve existing settings keys and hardware controls.
- Developer-reported regression tests passed except for the low-battery reconnect issue corrected in 0.9.7.1. Battery-life impact remains unmeasured.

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
