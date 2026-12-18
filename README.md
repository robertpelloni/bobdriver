# bobdriver

**bobdriver — the drivers / device access category library** of the b[lib] family.

Status: **STAGING (2026-12-18)** — repository created and reference submodules
pinned under Robert's Dec 18, 2026 direction. No combining work has been
done; it follows the stabilization gate (library/tooling/language first).

One category library per domain, each combining that category's major
libraries as pinned reference submodules — these become "the libs for the
other software eventually": the standard library layer the rest of the stack
(btk/bobui, blang, bobwm, bobos) builds on. Registry:
`~/workspace/explorer-os-split/SPLIT-REGISTRY.md`, §8. Build instructions:
[BUILDER-PROMPT.md](BUILDER-PROMPT.md).

## Reference submodules (`libs/`)

| Path | Source | Pin |
|---|---|---|
| libs/libusb | libusb/libusb | 7c8b8a7698e4fcdda66d4c0d0b4987e09096148b |
| libs/hidapi | libusb/hidapi | 2df47a9c5eb9e8d2ebd39aa2db9a64591eb2fff3 |
| libs/libdrm | https://gitlab.freedesktop.org/mesa/drm.git | 92e145ce8f6aa0d22ed52e29e81845008d53c3d3 |

libdrm is pinned at its canonical freedesktop GitLab (mesa/drm). Boundary: printer drivers as a class belong to bobprint (Gutenprint) — device access in general lives here, print-specific driver work there (registry §8.7).
