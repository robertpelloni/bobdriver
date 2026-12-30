# bobdriver

**BDK category library — drivers / device interfaces.** One category library per domain: the domain's major libraries, held as pinned reference submodules, to be combined into a unified library under the BDK program.

## Status — Dec 29, 2026

**Staging: COMPLETE** (Dec 18, 2026). This repository is a pinned reference collection — the domain's major libraries held as git submodules at live-verified pins (table below). Combining them into a unified library is the long-term BDK program; no combining work has been run.

**Build state: PARKED by Robert's standing ruling.** The BDK build is parked — the pinned-submodule structure is intact and held for the build when Robert authorizes it. Parked is not abandoned, and nothing in this repository is under active development.

**Program:** BDK (Bob Development Kit), the library family of United Beats Technology Company (United Beats LLC). In the boblibs architecture spec (Dec 22, 2026), this collection is a Stratum-1 reference shelf. Program record: the BDK split registry, held by the BDK hub lane.

## Scope

Device-interface references (USB, HID, DRM) for the OS layer. The consumer of this shelf is bobos.

## Reference submodules (3)

| Path | Source | Pin |
|---|---|---|
| libs/hidapi | https://github.com/libusb/hidapi.git | 2df47a9c5eb9e8d2ebd39aa2db9a64591eb2fff3 |
| libs/libdrm | https://gitlab.freedesktop.org/mesa/drm.git | 92e145ce8f6aa0d22ed52e29e81845008d53c3d3 |
| libs/libusb | https://github.com/libusb/libusb.git | 7c8b8a7698e4fcdda66d4c0d0b4987e09096148b |

Pins were live-verified at staging (Dec 18, 2026) and are read back from this repository's live tree for this rewrite. A pin is the version: a bump is a pin change, verified the same way.

## Build instructions

See [BUILDER-PROMPT.md](BUILDER-PROMPT.md). No build has been run; the parked state above governs.

## License

No LICENSE file in this repository as of Dec 29, 2026. Each pinned upstream carries its own license in its own tree; any combination built from this shelf inherits the strictest license among its members.
