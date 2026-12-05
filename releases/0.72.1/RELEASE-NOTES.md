# CarCad 0.72.1

CI waived by Scott on 18 Oct 2026, re-run when billing is restored. Verified locally instead: Linux CTest 321/321 (test build) and 319 names on the release build (0 failed; the rest need test-build hooks and are skipped), Windows ARM64 CTest 317/317 and x64 CTest 317/317 (release build, x64 under emulation), Linux packaging, snap review and a headless smoke test on the release build. macOS: release-build tests were not run (they would reach the real Keychain); the dmg was checked for a valid image, code signature, version and architecture only.

Plain release build: filenames and the UI show 0.72.1, no test label.

0.72.0 was never published: its Windows ARM64 release build failed one test, so 0.72.1 is the first public build of everything below, plus the fix.

## What's new

- **DXF import** (sketch.22): File > Import DXF, File > Import... with a .dxf, or drop a .dxf on the window. The geometry lands in a new sketch on XY, XZ or YZ, or in the open sketch, with the file's units and a choice of layers. Lines, arcs, circles, polylines, ellipses, splines and blocks come in; text, dimensions, hatching and 3D shapes are skipped and listed. Partial ellipses and some splines come in as close fits, and the import reports how far off they are. Oversized or deeply nested files are refused instead of hanging.
- **Fillet and chamfer** (sketch.14): fillets on line-line, line-arc and arc-arc corners; chamfers by equal distance, two distances, or distance and angle; live preview.
- **Mirror and patterns** (sketch.15): mirror, rectangular and circular patterns stay tied to their source, so every copy follows when the source changes.
- **Auto-constraint suggestions** (sketch.20) while drawing.
- **Grid** (sketch.21): separate grid width and length, numbered rulers and a border.
- **Sketch drawing and editing** (sketch.02-07, .10, .12, .13): circles, ellipses and splines with tangents, 3D sketch constraints, associative offsets, trim and extend, and feature editing (document.14).
- **Fixes**: tests no longer touch the real Keychain, Credential Manager or registry; Windows and Mac test and build fixes; and a Windows fix for rectangular sketch patterns (0.72.0 would refuse valid pattern copies with a nonsense range).

## Platforms in this release

- macOS (Apple silicon, arm64): `CarCad-0.72.1-macOS.dmg`
- Windows ARM64: `CarCad-0.72.1-Windows-ARM64-Setup.exe`, `CarCad-0.72.1-Windows-ARM64.msi`
- Windows x64: `CarCad-0.72.1-Windows-x64-Setup.exe`, `CarCad-0.72.1-Windows-x64.msi`
- Linux x64: `CarCad-0.72.1-linux-x64.AppImage`, `carcad_0.72.1_amd64.deb`, `carcad_0.72.1_amd64.snap` (built on Ubuntu 24.04 / core24, snap-review pass)

## Install on Linux (x64)

- **AppImage**: `chmod +x CarCad-0.72.1-linux-x64.AppImage` then run `./CarCad-0.72.1-linux-x64.AppImage`.
- **Debian / Ubuntu (.deb)**: `sudo apt install ./carcad_0.72.1_amd64.deb`
- **Snap**: `sudo snap install --dangerous carcad_0.72.1_amd64.snap` (`--dangerous` is needed until CarCad is in the Snap Store). Snap Store availability for 0.72.1 follows separately.

## Install on macOS (Apple silicon, arm64)

- Open `CarCad-0.72.1-macOS.dmg` and drag CarCad to Applications. The app is ad hoc signed, not notarised.

## Install on Windows (ARM64 or x64)

- Choose ARM64 for Windows PCs with an ARM-based processor, x64 for 64-bit Intel or AMD processors.
- **Setup.exe**: run `CarCad-0.72.1-Windows-ARM64-Setup.exe` or `CarCad-0.72.1-Windows-x64-Setup.exe`.
- **MSI**: run `CarCad-0.72.1-Windows-ARM64.msi` or `CarCad-0.72.1-Windows-x64.msi`.
- The installers are unsigned, so Windows SmartScreen may warn. Choose **More info**, then **Run anyway**.
- The x64 build was tested under x64 emulation on Windows 11 ARM64, not on native x64 hardware.

Verify downloads against `SHA256SUMS.txt`.
