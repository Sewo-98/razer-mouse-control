# Release review — v0.9.7.2 candidate and historical reviews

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

## Historical v0.9.6.5 release gates (recorded before publication)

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

## v0.9.7.1 review follow-up (2026-12-01)

PR: https://github.com/ramensoftware/windhawk-mods/pull/8172

| AI reviewer finding | Source inspection of v0.9.7.1 |
| --- | --- |
| Persistent notification identity | Addressed: `ShowLowBatteryOSD`, `CleanupLegacyNotificationIdentity`; no toast registration, only deletion of exact old key at initialization and unload. |
| Polling and enumeration | Partially addressed: 200 ms default, adaptive enabled, no 250 ms migration, 100 ms fast interval, worker-owned handle, VID/PID prefilter and device notifications. Periodic disconnected retries remain enabled even with the receiver absent; this differs from the requested event-only approach. |
| Window classes | Addressed in source: own module via GetModuleHandleExW, registration failure is rejected, cleanup attempts logged. Runtime lifetime guarantees are not established. |
| ARM64 | Not addressed: metadata remains amd64 and the private FrameHeight decoder remains x64-specific. No independently verified ARM64 implementation or device testing. |
| Monitor scaling | Addressed in source: GetDpiForMonitor with MDT_EFFECTIVE_DPI and target-monitor fallback; both DPI and battery OSD use it. |

Additional fix: warning latch is re-armed after confirmed removal or repeated failed battery reads and the next valid reconnect sample. A single failed read is insufficient. The battery warning is scheduled for six seconds, uses the shared OSD surface, and may be dismissed/replaced by other UI activity.

### Verification and limitations

- Developer reports all requested v0.9.7.0 regression checks completed, with one issue (warning did not reappear after reconnect). Developer subsequently reports this behavior works correctly in v0.9.7.1.
- Three new real warning screenshots supplied at 33% with a test threshold, covering Tinted Glass, Minimal Dark and Minimal Light. Original PNG bytes are preserved; the comparison image only adds labels and layout.
- The supplied v0.9.7.1 source was inspected; only the embedded README was modified for this publication package. No Windows compile or device testing was performed by the documentation assistant. Retest the exact packaged source before publishing.
- The reviewer requested event-only discovery for absent receivers. The remaining retry scans enumerate HID paths (but only open matching VID/PID), and the reason for retaining them and their residual cost must be disclosed. A future improvement can distinguish receiver absent from receiver present but unresponsive.
- ARM64, stalled HID-driver behavior, actual battery-life impact and all Windows builds are unverified. Historical licensing/provenance checks remain incomplete; this is not legal clearance. Existing third-party notices are preserved; no new upstream code attribution was identified from the uploaded source, but this is not a full source lineage audit.
- The original desktop wallpaper license has not been established; the author previously chose to keep actual captures. Review public image rights and privacy before release.
- The official Windhawk AI and human reviews are not complete. Do not claim catalog approval until it occurs.

## v0.9.7.2 — second review follow-up

The second AI review confirmed the four earlier fixes, accepted periodic disconnected retries and left ARM64 for a maintainer decision. This cleanup adds a checked ARM64 instruction decoder, removes the legacy registry cleanup, frees XAML vector backing storage on the UI thread, uses the SDK string-setting wrapper, removes obsolete dependencies and migrations, and renames the mod ID and source before catalog publication. The original source was matched to the published v0.9.7.1 Git blob. The new ARM64 instruction reference is pinned in the source and third-party notices.

### Release gates for this candidate

- [x] Code and documentation prepared; old ID intentionally retained only in migration guidance and historical notes.
- [x] Existing catalog path checked for the new ID; no file was found at the checked revision. Existing PR #8172 remains open.
- [ ] Compile the exact v0.9.7.2 source in Windhawk 1.7.3 on Windows x64, preferably also run catalog compatibility checks on all advertised architectures.
- [ ] Disable the old-ID instance before loading the new one; check new defaults, taskbar indicator, hardware reads/writes, OSD, all theme/layout settings and repeat enable/disable, flyout open/close and Explorer restart.
- [ ] Repeat unplug/replug, mouse power-cycle, sleep/resume and low-battery threshold tests. Restore hardware values after tests.
- [ ] Verify no registry identity writes or deletes occur and check Windhawk logs; verify taskbar UI cleanup, no orphaned windows and no accumulating live XAML vectors.
- [ ] Native ARM64 runtime testing is still unverified. On unknown private taskbar layouts the new decoder rejects the pattern, but this is not a guarantee of ABI or runtime compatibility.
- [ ] Device handle query-remove notifications, event-only absent-receiver discovery, idle worker dispatch optimization, stalled-driver behavior and battery-life measurement remain open optional/technical work. The accepted existing fallback and low-battery behavior are intentionally preserved.
- [ ] Review historical upstream provenance and wallpaper/image rights; source-level attribution does not establish complete licensing clearance. Existing screenshots have not been retaken for v0.9.7.2.
- [ ] Review all embedded image URLs after pushing the new tag, verify noreply author/committer on new commits, update the existing PR with only the new source path (remove the old one), run CI and request review. No catalog approval yet.

### Local checks completed for the v0.9.7.2 candidate

- Previous source Git blob `e836e719175bdd413a102dd5c8c9a242d59fdc58` matches both the public v0.9.7.1 tag and PR head `86d1b18340dc529e3ac55f58ffe5e76ff5c10957`.
- Compared settings blocks byte-for-byte; setting keys, declared defaults and labels are unchanged. Compared HID protocol, OSD rendering/window behavior and the low-battery warning state-machine regions; no functional changes intended in these regions (only the HID notification class name changed).
- Extracted the actual decoder block and compiled two Linux C++17 mock harness variants selected by `_M_X64` and `_M_ARM64`: 6 x64 and 10 ARM64 instruction-pattern cases passed. These checks cover known offsets, unreadable memory, incorrect instructions, signed ARM64 offsets and ARM64 alignment. They do not execute ARM64 machine code or Windows APIs and do not establish ABI safety.
- The actual five vector swap statements were checked with dummy resource-owning C++ objects and retained-capacity vectors; all five cases released storage. This is not a XAML/Explorer integration test.
- Checked metadata, source filename, absent registry APIs and obsolete dependencies, and seven embedded image paths against the published repository asset inventory. The future tag itself has not been published.
- Confirmed the source path for the proposed new ID is absent in upstream `main` at the time checked, and the GitHub PR search returned the existing PR only. This is not a reservation or guarantee against concurrent submissions.
- Verified the original third-party notice blob before adding the new pinned ARM64 reference. Historical provenance and image rights remain open.
- No Windows build, hardware run, GitHub commit/push/tag or PR modification was performed by this preparation task.
