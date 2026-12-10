# CarCad 0.74.4

CI waived by Scott on 18 Oct 2026, re-run when billing is restored. Verified locally instead: Linux CTest 334 tests (test build, 0 failed) and 332 names on the release build (0 failed; the rest need test-build hooks and are skipped), Windows ARM64 CTest 330 tests, 0 failed (34 skipped) and x64 CTest 330 tests, 0 failed (34 skipped) (release build, x64 under emulation), Linux packaging, snap review and a headless smoke test on the release build. macOS: release-build tests were not run (they would reach the real Keychain); the dmg was checked for a valid image, code signature, version and architecture only.

Plain release build: filenames and the UI show 0.74.4, no test label.

## What's new

- **Update from 0.74.3**: if you have 0.74.3, click Update next to your profile picture to install 0.74.4 from inside CarCad.
- **Startup view**: a new or empty document (including File > New part, and Fit or Home on one) opens zoomed out so the whole grid is in view. Documents with bodies still fit to the bodies. Snap and Measure keep the same pick distance at every zoom and pick the nearest point, so small shapes stay easy to pick at the zoomed-out view.
- **Round profile picture**: your signed-in profile picture is a true circle and stays fully inside the window, with the Update button beside it when a newer CarCad is available.
- **Sketch constraints and dimensions**: tangent works between any two of line, circle, arc, ellipse, conic and spline; equal covers a line and an arc, and two ellipses. Dimensions can be expressions of named parameters (for example `width / 2 + 5`) that stay linked through rebuilds and Undo, with clear errors for unknown names, bad syntax and loops. New point-to-circle and line-to-line distances, and conic rho as a dimension. Each curve shows whether it is fully, under or over constrained, and when constraints repeat or conflict, CarCad refuses the newest one and names the earlier ones it clashes with. AI assistants can do the same through new MCP tools.
- **Windows installer**: the license terms in Setup are now the same text size as the rest of the installer.

## Platforms in this release

- macOS (Apple silicon, arm64): `CarCad-0.74.4-macOS.dmg`
- Windows ARM64: `CarCad-0.74.4-Windows-ARM64-Setup.exe`, `CarCad-0.74.4-Windows-ARM64.msi`
- Windows x64: `CarCad-0.74.4-Windows-x64-Setup.exe`, `CarCad-0.74.4-Windows-x64.msi`
- Linux x64: `CarCad-0.74.4-linux-x64.AppImage`, `carcad_0.74.4_amd64.deb`, `carcad_0.74.4_amd64.snap` (built on Ubuntu 24.04 / core24, snap-review pass)

## Install on Linux (x64)

- **AppImage**: `chmod +x CarCad-0.74.4-linux-x64.AppImage` then run `./CarCad-0.74.4-linux-x64.AppImage`.
- **Debian / Ubuntu (.deb)**: `sudo apt install ./carcad_0.74.4_amd64.deb`
- **Snap**: `sudo snap install --dangerous carcad_0.74.4_amd64.snap` (`--dangerous` is needed until CarCad is in the Snap Store). Snap Store availability for 0.74.4 follows separately.

## Install on macOS (Apple silicon, arm64)

- Open `CarCad-0.74.4-macOS.dmg` and drag CarCad to Applications. The app is ad hoc signed, not notarised.

## Install on Windows (ARM64 or x64)

- Choose ARM64 for Windows PCs with an ARM-based processor, x64 for 64-bit Intel or AMD processors.
- **Setup.exe**: run `CarCad-0.74.4-Windows-ARM64-Setup.exe` or `CarCad-0.74.4-Windows-x64-Setup.exe`.
- **MSI**: run `CarCad-0.74.4-Windows-ARM64.msi` or `CarCad-0.74.4-Windows-x64.msi`.
- The installers are unsigned, so Windows SmartScreen may warn. Choose **More info**, then **Run anyway**.
- The x64 build was tested under x64 emulation on Windows 11 ARM64, not on native x64 hardware.

Verify downloads against `SHA256SUMS.txt`.
