# Third-Party Notices

Kan-Linux (Kan) builds upon, redistributes, and bundles a large amount of
third-party open-source code and assets. This file lists that third-party
material and summarizes its licensing.

**Each third-party component keeps its own license.** The additional conditions
in [LICENSE.md](LICENSE.md) apply only to the producer's own code. Where this
file and a component's own license file disagree, the component's own license
file governs.

The license designations below are provided for convenience. The authoritative
license for every component is the license text shipped in its own source tree
in this repository (usually `COPYING`, `LICENSE`, or an equivalent file). In the
built system, most components also install their license text under
`/usr/share/licenses/<component>/`.

Some components are dual-licensed or vary by build configuration (for example
FFmpeg and util-linux); in that case the license text in the component's source
tree for the configuration actually used governs.

## Kernel

- Linux kernel (Kan-Linux downstream fork of the Linux kernel) — GPL-2.0-only

## GNU toolchain and C libraries

- GNU Compiler Collection (GCC) — GPL-3.0-or-later, with the GCC Runtime
  Library Exception
- GNU Binutils — GPL-3.0-or-later
- GNU C Library (glibc) — LGPL-2.1-or-later
- musl libc — MIT

## LLVM toolchain

- LLVM — Apache-2.0 with LLVM-exception
- LLVM utilities — Apache-2.0 with LLVM-exception

## System core & utilities

- GNU userland tools (bash, coreutils, grep, sed, gawk, tar, gzip, findutils,
  diffutils, ...) — GPL-3.0-or-later
- util-linux — GPL-2.0-or-later / LGPL-2.1-or-later (mixed, per-file)
- BusyBox — GPL-2.0-only
- systemd — LGPL-2.1-or-later
- Git — GPL-2.0-only
- OpenSSH — BSD-style
- sudo — ISC
- GRUB — GPL-3.0-or-later
- Syslinux — GPL-2.0-or-later
- Qemu — under GPLv2
- Samba — GPLv3-or-later
- stress/stress-ng/sysbench — GPL-2.0-or-later

## Cryptography and networking

- OpenSSL — Apache-2.0
- curl — MIT-style (curl license)
- iproute2 — GPL-2.0-or-later
- tcpdump / libpcap — BSD-style
- ISC BIND 9 — MPL-2.0
- BlueZ — GPL-2.0-or-later / LGPL-2.1-or-later (mixed, per-file)
- nmap — NPSL/GPL (see the component's own license terms)

## Programming languages and runtimes

- Python — PSF-2.0
- Perl — Artistic-1.0 / GPL-1.0-or-later (dual)
- Node.js  — MIT
- Java — GPLv2+CPE+OTN+NFTC
- Additional language runtimes and their standard libraries (including vendored
  prebuilt tooling, such as Go, Rust) — each under its own license; see the corresponding source
  or prebuilt distribution's license text

## Build and development tools

- CMake — BSD-3-Clause
- Ninja — Apache-2.0
- Meson — Apache-2.0
- GNU Autoconf / Automake / Libtool — GPL-3.0-or-later (Autoconf, Automake),
  GPL-2.0-or-later with exceptions (Libtool)
- GNU Bison — GPL-3.0-or-later
- flex — BSD-style
- ccache — GPL-3.0-or-later
- GDB — GPL-3.0-or-later

## Graphics stack

- Mesa — MIT
- libdrm — MIT
- pixman — MIT
- Wayland and wayland-protocols — MIT
- libinput — MIT
- FreeType — FTL / GPL-2.0-or-later (dual)
- HarfBuzz — MIT
- fontconfig — MIT
- cairo — LGPL-2.1-or-later / MPL-1.1 (dual)
- Pango — LGPL-2.1-or-later
- libpng — libpng-2.0
- libjpeg-turbo — IJG / BSD-style
- libwebp — BSD-3-Clause
- Little CMS (lcms2) — MIT
- librsvg — LGPL-2.1-or-later / MPL-1.1 (dual)

## GUI toolkits

- GTK 3 and GTK 4 — LGPL-2.1-or-later
- Qt 6 — LGPLv3 / GPLv3

## X11 libraries

- X11 client libraries (libX11, libxcb, and related components) — MIT/X11-style
- xkeyboard-config — MIT-style

## Media

- ALSA (lib/-utils/tools) — LGPL-2.1-or-later
- PulseAudio — LGPL-2.1-or-later
- libsndfile — LGPL-2.1-or-later
- FFmpeg — LGPL-2.1-or-later or GPL-2.0-or-later, depending on build
  configuration
- x264 — GPL-2.0-only
- x265 — GPL-2.0-only
- GStreamer — LGPL-2.1-or-later
- v4l-utils — LGPL-2.1-or-later

## Desktop, compositor
- Hyprland (Kan-Linux downstream fork) — BSD-3-Clause
- quickshell — LGPL-3.0 / GPL-3.0
- Kan-Desktop-Shell(Omarchy-based desktop shell) — MIT

The components in this section are each distributed under their own open-source
license; see the license file in each component's source tree.

## Applications

- GIMP — GPL-3.0-or-later
- Ghostty — MIT
- foot — MIT
- fcitx5 (Kan-Linux downstream fork) — LGPL-2.1-or-later / GPL-2.0-or-later
  (mixed, per-file)
- VideoLAN VLC — GPL-2.0-or-later
- strata file manager — MIT
- Wireshark — GPL-2.0-or-later
- screenshot  — GPL-3.0
- Firefox — [Mozilla Public License](https://www.mozilla.org/en-US/MPL/)

## Other CLI utilities( to make AI Agent happy)

The components in this section are each distributed under their own open-source
license; see the license file in each component's source tree.

## AI
- llama.cpp — MIT
- Linger — [Linger Open Source License](https://github.com/kantv-linux/linger/blob/main/LICENSE)
- Kan-Agent — MIT
- MiMo Code — MIT


## Firmware and hardware enablement

Device firmware redistributed with Kan-Linux (including the linux-firmware
derived blobs and other vendored firmware) is not covered by the Kan-Linux
license. Each firmware file keeps its own redistribution terms — often
binary-only terms from the hardware vendor. See the license texts shipped with
the firmware.

## Fonts, icon themes and other assets

Fonts, icon themes, cursor themes and other design assets redistributed with
Kan-Linux each keep their own license (commonly the SIL Open Font License, MIT,
or a similar permissive license). See the license file shipped alongside each
font or theme.

## Kan-Linux maintained open-source projects

Kan-Linux maintains downstream forks and standalone open-source projects that
are distributed separately (for example the kernel fork, the Hyprland fork, the
desktop shell, Kan-Agent, the screenshot tool, ggml-hexagon, fcitx5 fork,
strata, quickshell, noctalia, shirudo and linger). Contributions to these
projects remain under the license of the corresponding upstream project or the
license stated in each repository. Each repository carries its own license file.

## Trademarks

This repository and project may include trademarks, logos, or brand assets
belonging to third parties (including but not limited to icons of third-party
products and services referenced by the desktop and documentation). Use of any
third-party trademark or logo is governed by the respective owner's policies;
these marks are used for identification and compatibility purposes only and do
not imply endorsement. The Kan-Linux name, logo and branding are the property of
Kan-Linux.org.

## Contact

If you find missing or incorrect attribution in this file, please open an issue
at https://github.com/kan-linux/kan/issues.

© 2026 Kan-Linux.org
