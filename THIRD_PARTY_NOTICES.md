# Third-party notices and provenance

Razer Mouse Control project contributions are offered under GPL-3.0-or-later, copyright (C) 2026 Sewo-98 to the extent copyright subsists. Third-party rights and original licensing terms remain with their respective holders.

## Taskbar Media Widget

- Author identified by upstream: uMk0 ([GitHub](https://github.com/umk0)).
- License: MIT.
- Source: [taskbar-media-widget.wh.cpp](https://github.com/ramensoftware/windhawk-mods/blob/main/mods/taskbar-media-widget.wh.cpp).
- Historical reference: [initial published revision, November 6, 2026](https://github.com/ramensoftware/windhawk-mods/blob/919085cc24243abf840904675e9d8507f027c8f8/mods/taskbar-media-widget.wh.cpp) ([PR #4642](https://github.com/ramensoftware/windhawk-mods/pull/4642)). This revision identifies v0.3.5, uMk0 and MIT, and predates the archived Razer Mouse Control v0.4.3 source. The archived mod already credits uMk0. This is a verified historical reference, not proof of the exact revision originally consulted.
- Use: adapted taskbar host discovery approach, as identified in the mod source. The upstream file consulted on 2026-11-29 identifies version 0.3.5, author uMk0 and MIT license; it has no separate copyright line visible in that file. The exact earlier revision used during development is not established. Attribution is not a substitute for preserving any original notices from that revision.

MIT permission and disclaimer for the upstream portions:

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## OpenRazer

- Source: [OpenRazer](https://github.com/openrazer/openrazer), especially [driver/razermouse_driver.c](https://github.com/openrazer/openrazer/blob/master/driver/razermouse_driver.c).
- Upstream license: GPL-2.0-or-later.
- Copyright notice in the consulted mouse-driver file: Copyright (c) 2015 Terri Cain <terri@dolphincorp.co.uk>.
- Related protocol sources: [razercommon.c](https://github.com/openrazer/openrazer/blob/master/driver/razercommon.c) and [razercommon.h](https://github.com/openrazer/openrazer/blob/master/driver/razercommon.h), both marked GPL-2.0-or-later and carrying the notices below.
  - Copyright (c) 2015 Tim Theede <pez2001@voyagerproject.de>
  - 2015 Terri Cain <terri@dolphincorp.co.uk>
- Use: HID report format and command/protocol reference (including DPI and polling rate). The mod source credits OpenRazer; this review does not establish that only uncopyrightable protocol facts were used. Preserve any further upstream notices if copied/adapted code is identified.

## uncoil

- Source: [justinthevoid/uncoil](https://github.com/justinthevoid/uncoil) and [protocol documentation](https://uncoil.justinthevoid.com/docs/protocol/).
- Upstream project license: GPL-3.0-or-later ([contributing documentation](https://uncoil.justinthevoid.com/docs/contributing/)).
- Use: additional DPI stage protocol reference. Exact earlier revision and any copyrightable material incorporated remain to be verified.

## Windhawk

- Source: [ramensoftware/windhawk](https://github.com/ramensoftware/windhawk).
- Role: host/SDK and modding environment; listed for attribution, not an assertion that Windhawk engine source is distributed here.

## Release gate

The license choice and currently documented attribution have been recorded. The upstream references above were checked on 2026-11-29 against their public current versions. The Taskbar Media Widget initial published revision is now linked above. The exact revisions actually consulted during development are not established. Before public distribution, review original source history and any copied/adapted copyrightable portions, verify compatible terms and retain all required original notices. This record is not a legal clearance or a complete provenance audit.

## Additional protocol reference reviewed on 2026-11-30

- OpenRazer: https://github.com/openrazer/openrazer/blob/master/driver/razerchromacommon.c
- License: GPL-2.0-or-later.
- Copyright (c) 2015 Terri Cain.
- Relevant areas: battery reports, DPI stages and polling rate.
- The current implementation was compared against this
  protocol reference. The exact historical revision used
  during development remains unconfirmed.

## Multirow taskbar for Windows 11 — ARM64 layout reference

- Author: m417z.
- Source: [taskbar-multirow.wh.cpp, pinned commit 78f40bffb1abca521b5d833e58708df50bec028e](https://github.com/ramensoftware/windhawk-mods/blob/78f40bffb1abca521b5d833e58708df50bec028e/mods/taskbar-multirow.wh.cpp#L653-L681), version 1.2.1.
- Upstream states its source is published under the GNU General Public License v3.0; do not infer an upstream “or later” grant.
- Use: factual ARM64 instruction encoding and taskbar-layout reference for a separately implemented, checked offset decoder. The x64 and ARM64 symbol names were checked against this revision. Project contributions remain GPL-3.0-or-later; upstream rights and original licensing terms remain unchanged. The reference does not establish hardware compatibility or complete legal clearance.
