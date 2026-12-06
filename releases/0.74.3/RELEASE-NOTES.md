# CarCad 0.74.3

0.74.3 is the first public build of the 0.74 work. 0.74.0, 0.74.1 and 0.74.2 were tagged but never published: 0.74.0 did not compile on macOS, and 0.74.1 and 0.74.2 failed Windows tests. 0.74.3 adds those fixes.

CI waived by Scott on 18 Oct 2026, re-run when billing is restored. Verified locally instead: Linux CTest 331 tests (test build, 0 failed) and 329 names on the release build (0 failed; the rest need test-build hooks and are skipped), Windows ARM64 CTest 327 tests, 0 failed (32 skipped) and x64 CTest 327 tests, 0 failed (32 skipped) (release build, x64 under emulation), Linux packaging, snap review and a headless smoke test on the release build. macOS: release-build tests were not run (they would reach the real Keychain); the dmg was checked for a valid image, code signature, version and architecture only.

Plain release build: filenames and the UI show 0.74.3, no test label.

## What's new

- **Update button**: when a newer CarCad is published, an Update pill appears next to your profile picture. Click it, confirm, and CarCad downloads the installer for your computer, checks its SHA-256 against this release's `SHA256SUMS.txt` (and again just before running it), then installs it. Store installs (Snap Store, Microsoft Store) are left to the store. Settings > Updates can turn automatic checks off. This is the first version with the button, so install 0.74.3 by hand; later versions can update from inside CarCad.
- **Open in Creality Print / Open in Bambu Studio**: File > Open in Creality Print and File > Open in Bambu Studio export the design (or the active body) as a millimetre 3MF (STL if needed) and open it in the slicer. CarCad finds the slicer on Windows, macOS and Linux, or you can set its location in Settings; if it isn't installed, CarCad offers the slicer's official download page.
- **Measure on 3D models**: Measure (M) now picks points on imported meshes (STL, OBJ, 3MF) and other tessellated models in the 3D view: corners, edges (a hole's rim gives its diameter) and faces, with a highlight showing what you'll pick as you hover. Before, clicks on these models did nothing.
- **Build and test fixes**: the macOS build failure in 0.74.0 is fixed (PR #61), and Windows test failures found in 0.74.1 and 0.74.2 are fixed (PRs #62, #63). These change tests and build files only, not how CarCad behaves.

## Platforms in this release

- macOS (Apple silicon, arm64): `CarCad-0.74.3-macOS.dmg`
- Windows ARM64: `CarCad-0.74.3-Windows-ARM64-Setup.exe`, `CarCad-0.74.3-Windows-ARM64.msi`
- Windows x64: `CarCad-0.74.3-Windows-x64-Setup.exe`, `CarCad-0.74.3-Windows-x64.msi`
- Linux x64: `CarCad-0.74.3-linux-x64.AppImage`, `carcad_0.74.3_amd64.deb`, `carcad_0.74.3_amd64.snap` (built on Ubuntu 24.04 / core24, snap-review pass)

## Install on Linux (x64)

- **AppImage**: `chmod +x CarCad-0.74.3-linux-x64.AppImage` then run `./CarCad-0.74.3-linux-x64.AppImage`.
- **Debian / Ubuntu (.deb)**: `sudo apt install ./carcad_0.74.3_amd64.deb`
- **Snap**: `sudo snap install --dangerous carcad_0.74.3_amd64.snap` (`--dangerous` is needed until CarCad is in the Snap Store). Snap Store availability for 0.74.3 follows separately.

## Install on macOS (Apple silicon, arm64)

- Open `CarCad-0.74.3-macOS.dmg` and drag CarCad to Applications. The app is ad hoc signed, not notarised.

## Install on Windows (ARM64 or x64)

- Choose ARM64 for Windows PCs with an ARM-based processor, x64 for 64-bit Intel or AMD processors.
- **Setup.exe**: run `CarCad-0.74.3-Windows-ARM64-Setup.exe` or `CarCad-0.74.3-Windows-x64-Setup.exe`.
- **MSI**: run `CarCad-0.74.3-Windows-ARM64.msi` or `CarCad-0.74.3-Windows-x64.msi`.
- The installers are unsigned, so Windows SmartScreen may warn. Choose **More info**, then **Run anyway**.
- The x64 build was tested under x64 emulation on Windows 11 ARM64, not on native x64 hardware.

Verify downloads against `SHA256SUMS.txt`.
