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

## Licensing — selected; provenance verification remains a release gate

Sewo-98 selected GPL-3.0-or-later on 2026-11-29. LICENSE contains the full GPL v3 text; the source declares the "or later" option through SPDX, Windhawk metadata and the license notice. THIRD_PARTY_NOTICES.md and source comments document the known upstream attributions. Public upstream sources consulted on 2026-11-29 indicate MIT for Taskbar Media Widget by uMk0, GPL-2.0-or-later for the OpenRazer mouse driver, and GPL-3.0-or-later for uncoil. These licenses are generally compatible with GPLv3 subject to their terms. Exact historical revisions, original notices and any copied/adapted copyrightable material are not fully established. Do not interpret this selection as full legal clearance or submit under Windhawk's default MIT license.

## Follow-up provenance review — 2026-11-29

- The archived v0.4.3 source already credits Taskbar Media Widget and OpenRazer. The current source also credits uncoil.
- Taskbar Media Widget initial published commit `919085cc24243abf840904675e9d8507f027c8f8` (November 6, 2026; PR #4642) explicitly declares MIT and uMk0. No separate copyright line was found in the raw source at that revision. Its taskbar symbol discovery uses the same private taskbar symbols as our implementation; the exact revision originally consulted remains unconfirmed.
- OpenRazer `razercommon.c` and `razercommon.h` declare GPL-2.0-or-later and credit Tim Theede and Terri Cain. Their notices are now included alongside the existing mouse-driver attribution.
- uncoil contributing documentation explicitly declares GPL-3.0-or-later and documents its upstream protocol references.
- This follow-up improves attribution but does not establish a complete historical code lineage, nor confirm permission for unidentified third-party material. The provenance gate remains open. No Windows runtime or hardware tests were performed in this review.

## Release gates

- [x] Actual DPI editor screenshot added in v0.9.6.4 final package.
- [x] Targeted source hardening and mock tests for the specified paths.
- [x] Compile full mod in Windhawk. Tested environment: Windows 11 Home 26H2 x64, build 26300.10075; Windhawk 1.7.3.
- [x] Developer-reported regression tests: battery, DPI/OSD, polling rate and DPI-stage editing with restoration of original settings.
- [x] Developer-reported regression tests: settings changes, Follow Windows, disable/enable, disconnect/reconnect and Explorer restart.
- [ ] Additional sleep/resume testing.
- [ ] Inspect Windhawk logs for HID transaction echo mismatch and widget attachment errors.
- [ ] Verify unload behavior, including a stalled driver; remaining private ABI risks and third-party mod interactions.
- [x] Select GPL-3.0-or-later and add LICENSE, explicit source license declaration and documented third-party notices.
- [ ] Verify historical upstream revisions, all copied/adapted portions and required original notices before public distribution.
- [ ] Review image crops for personal data before public release.
- [ ] Create public release only after release gates are satisfied.
