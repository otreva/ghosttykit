# GhosttyKit for Waycar

This repository publishes `GhosttyKit.xcframework.zip`, the libghostty
terminal core from [Ghostty](https://github.com/ghostty-org/ghostty) that the
Waycar iOS app links through Swift Package Manager. It is built without GNU
gettext (libintl).

Upstream's Apple builds statically link GNU gettext, which is LGPL. Waycar
does not need translated strings from the core, so this build turns
internationalization off and leaves libintl out completely. It also carries
one fix: on iOS the main thread, not the renderer thread, marks the terminal
layer for its first frame. Nothing else changes: the inputs are the ones the
[libghostty-spm](https://github.com/Lakr233/libghostty-spm) 1.6.20260909
release used.

## What is in the release

| | |
|---|---|
| Ghostty | `82938b633ba646db38591d969c3c526332bd7e65` |
| libghostty-spm (build scripts and Ghostty patch set) | `7e45d27160f9b34aca9ca5c9820e9207482f9f04` (tag `1.6.20260909`) |
| Zig | 0.16.0 |
| Xcode / SDK used | Xcode 27.2 (27B52), iOS SDK 27.2, Metal Toolchain 27B47; the objects declare iOS 15.0 as their minimum |
| Extra build flag | `-Di18n=false` |
| Extra patches | [`Scripts/0100-gate-libintl-on-i18n.patch`](Scripts/0100-gate-libintl-on-i18n.patch): in Ghostty's `src/build/SharedDeps.zig`, link libintl only when i18n is on.<br>[`Scripts/0101-ios-first-frame-mark-on-main-thread.patch`](Scripts/0101-ios-first-frame-mark-on-main-thread.patch): in Ghostty's `src/renderer/Metal.zig`, have the main thread make the first-frame `setNeedsDisplay` that libghostty-spm's iOS patch makes on the renderer thread. Made there, it opens a Core Animation transaction that is committed only when the thread exits, and that commit can lay out UIKit off the main thread |
| Slices | `ios-arm64`, `ios-arm64_x86_64-simulator`, `ios-arm64_x86_64-maccatalyst`, `macos-arm64_x86_64`, `xros-arm64`, `xros-arm64_x86_64-simulator` |
| Zip size | 76,029,598 bytes |
| SwiftPM checksum | `fe17748c09f1df0a3e74ef69d0322b8b740eea16cec9025cf7fd31e63bec670e` |

Compared with upstream's asset for the same Ghostty commit, every archive
has the same headers and loses exactly 30 members, all of them gettext and
gnulib objects. No slice has any gettext symbol, defined or referenced.

Use it from a package manifest:

```swift
.binaryTarget(
    name: "libghostty",
    url: "https://github.com/otreva/ghosttykit/releases/download/1.6.20260909-82938b6-nointl.2/GhosttyKit.xcframework.zip",
    checksum: "fe17748c09f1df0a3e74ef69d0322b8b740eea16cec9025cf7fd31e63bec670e"
)
```

## Release names

Tags read `<libghostty-spm release>-<Ghostty short commit>-nointl.<n>`. For
example, `1.6.20260909-82938b6-nointl.1` is the first build without gettext
from libghostty-spm 1.6.20260909 and Ghostty 82938b6. `n` goes up with each
new build of the same libghostty-spm release and Ghostty commit: a change to
the patches here, or a newer Xcode. A rebuild always has a new checksum,
because the zip records file times.

## Rebuilding

You need macOS with Xcode and its Metal Toolchain component
(`xcodebuild -downloadComponent MetalToolchain`), Zig 0.16.0, git and curl.
Then run:

```sh
Scripts/build-libghostty.sh /path/to/work-dir
```

The script clones both projects at the pinned commits, adds the patches, and
builds all slices, which takes about 30 minutes. It fails if a slice is
missing or still contains gettext, and otherwise collects `LICENSES/` and
prints the zip's path and checksum.

## Licenses

The core contains code from Ghostty, libghostty-spm and the libraries and
fonts they build in. [`LICENSES/`](LICENSES) has every license text, and
[`LICENSES/README.txt`](LICENSES/README.txt) lists each component. The
release also attaches the same folder as `LICENSES.zip`. One component is
copyleft: z2d (MPL-2.0). Its source is at
<https://deps.files.ghostty.org/z2d-7dbae85c81784dba9988320bf9543ed9a81350c8.tar.gz>.

The scripts in `Scripts/` are Copyright 2026 OTREVA, LLC and licensed under
the Apache License 2.0 (see [`LICENSE`](LICENSE)). The patches change Ghostty
and are MIT, like Ghostty
([`LICENSES/Ghostty-MIT.txt`](LICENSES/Ghostty-MIT.txt)).
