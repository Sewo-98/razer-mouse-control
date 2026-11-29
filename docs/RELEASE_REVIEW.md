# Release review — private draft, v0.9.6.5

## Changes and verification

Based on the source in the v0.9.6.4 final GitHub archive. The Windhawk settings block is byte-identical. All 28 real screenshots remain applicable if Windows regression tests pass. No screenshot-build behavior was included.

- UI messages use an internally registered request, matching token, window and thread. The message carries no pointer to callable memory. Duplicate or stale requests are ignored.
- Worker and taskbar UI use separate settings copies. The copy is installed on the taskbar thread during attachment/rebuild.
- Shutdown waits for worker completion while servicing synchronous messages on the waiting thread. This mitigates one deadlock path; it does not guarantee liveness if a HID driver or another component hangs. No forced thread termination.
- HID validation rejects impossible payload lengths and unsupported packet/protocol types. Transaction echo mismatches are logged once but remain accepted when existing status/class/command/CRC validation passes; strict matching is intentionally deferred because upstream OpenRazer does not enforce it in this path. This is not a guarantee of safe concurrent access with Synapse.
- Stage writes preserve the freshly read record index base and trailing record bytes. Hardware write behavior must be verified; readback is not a rollback guarantee.
- Extra taskbar process, alignment, memory and vtable checks reduce risk. They cannot establish private COM object lifetime or ABI compatibility across Windows builds.

## Executed tests (Linux C++17 mock harnesses)

Extracted actual HID report and stage-table read functions: 16 scenarios passed, including bad length, packet/protocol fields, CRC, command/status, stop state, both index bases and invalid indices. Transaction mismatch compatibility case passed. Extracted UI dispatcher: valid, wrong token, wrong HWND, wrong thread, invalid LPARAM, duplicate and stale cases passed. These are mocked inputs and do not test Windows hooks, XAML, timing, HID hardware writes or actual unload behavior. Settings block compared exactly against v0.9.6.4.

## Licensing — publication blocker

Source credits Taskbar Media Widget by uMk0, OpenRazer and uncoil. Upstream OpenRazer mouse driver is GPL-2.0-or-later: https://github.com/openrazer/openrazer/blob/master/driver/razermouse_driver.c . Taskbar reference: https://github.com/ramensoftware/windhawk-mods/blob/main/mods/taskbar-media-widget.wh.cpp . Protocol reference: https://uncoil.justinthevoid.com/docs/protocol/ . Identify exact revisions and any copied/adapted copyrightable code, check all applicable terms and retain required notices. GPL-3.0-or-later is a candidate, not an established license for this project. No LICENSE file added until provenance is confirmed. Do not submit to Windhawk with default MIT metadata.

## Release gates

- [x] Actual DPI editor screenshot added in v0.9.6.4 final package.
- [x] Targeted source hardening and mock tests for the specified paths.
- [ ] Compile full mod in Windhawk and record Windows build/Windhawk version.
- [ ] Verify battery, DPI/OSD, polling rate and one DPI-stage edit/readback, restore original stage afterward.
- [ ] Test repeated settings changes, Follow Windows, disable/enable, disconnect/reconnect, Explorer restart and sleep/resume.
- [ ] Inspect Windhawk logs for HID transaction echo mismatch and widget attachment errors.
- [ ] Verify unload behavior, including a stalled driver; remaining private ABI risks and third-party mod interactions.
- [ ] Confirm licensing, provenance and notices; add LICENSE and explicit source license declaration.
- [ ] Review image crops for personal data before public release.
- [ ] Create public release only after release gates are satisfied.
