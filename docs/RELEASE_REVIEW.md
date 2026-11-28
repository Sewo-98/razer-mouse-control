# Release review — private draft, v0.9.6.4

## Source provenance / license (publication blocker)

The original source explicitly credits Taskbar Media Widget by uMk0 for taskbar host discovery and OpenRazer / uncoil protocol documentation. OpenRazer's mouse driver carries GPL-2.0-or-later; uncoil's protocol reference is at https://uncoil.justinthevoid.com/docs/protocol/. The upstream Taskbar Media Widget source is at https://github.com/ramensoftware/windhawk-mods/blob/main/mods/taskbar-media-widget.wh.cpp.

Before public release, identify exact upstream revisions and any copied/adapted copyrightable code, confirm applicable licenses, retain required notices and choose a compatible license for the combined work. Merely using protocol facts may be different from copying implementations. No definitive provenance conclusion can be drawn from the final source alone. Do not assume MIT merely because the mod omits a license; Windhawk's submission rules default to MIT (https://github.com/ramensoftware/windhawk-mods#submitting-a-new-mod). Do not submit a PR until the license is explicit. No LICENSE file is included intentionally.

## Preliminary source review (not a full audit)

- Reviewed metadata, settings, HID read/write paths, worker shutdown, accent watcher, and tooltip. The package changes only metadata and embedded documentation; settings and implementation are identical to the tested original.
- HID edits are explicit and read back for verification. A failed verification does not guarantee rollback. Confirm the stage-record index convention across firmware: the reader accepts zero- and one-based record indices, while the writer emits zero-based indices.
- Worker shutdown waits indefinitely; RunOnTaskbarThread uses synchronous SendMessageW. Review for a possible shutdown deadlock if the taskbar UI is blocked waiting on worker completion. Test repeated disable/enable and Explorer restart. Do not claim this is a reproduced bug.
- UISettings event subscription is revoked on worker cleanup. Verify rapid accent changes and unloading during color events on Windows.
- Low-battery toast registers a per-user notification identity in HKCU. Check cleanup/retention policy and notification settings.
- Source inspection found no obvious networking or telemetry implementation; this is not a security certification.
- Test compatibility with existing Windhawk mods, multi-monitor/scaling settings, sleep/reconnect and Synapse concurrency. No broad compatibility claims.

## Release gates

- [ ] Add actual DPI editor screenshot to assets/screenshots/panel-edit-dpi.png; add link in README and gallery.
- [ ] Confirm licensing and third-party notices, add LICENSE and explicit source license metadata.
- [ ] Compile packaged source in Windhawk; record Windows build and Windhawk version.
- [ ] Complete unload, hardware write, reconnect and accent change tests.
- [ ] Review image crops for any personal data before public release.
- [ ] Create public release only when the above are complete.
