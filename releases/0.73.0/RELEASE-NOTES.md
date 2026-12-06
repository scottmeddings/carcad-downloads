# CarCad 0.73.0

CI waived by Scott on 18 Oct 2026, re-run when billing is restored. Verified locally instead: Linux CTest 325/325 (test build) and 323 names on the release build (0 failed; the rest need test-build hooks and are skipped), Windows ARM64 CTest 321/321 and x64 CTest 321/321 (release build, x64 under emulation), Linux packaging, snap review and a headless smoke test on the release build. macOS: release-build tests were not run (they would reach the real Keychain); the dmg was checked for a valid image, code signature, version and architecture only.

Plain release build: filenames and the UI show 0.73.0, no test label.

## What's new

- **Measure** (inspect.01): press M (or Inspect > Measure) to open a floating Measure panel at the top right of the view. Click two points to get the distance with dX and dY (dZ in 3D); clicks snap to endpoints, midpoints, centres and intersections in a sketch, on a drawing sheet and on the 3D model. One item shows its length, radius and diameter, sweep, area or position; two items show the minimum distance and the angle. The panel has a selection filter, precision, secondary units, Clear Selection and Show Snap Points. Measuring never changes the document or the undo stack. New read-only MCP tool `inspect_get_measure`.
- **Signing you in screen** (CarCad Cloud sign-in): after Sign in or Create account, CarCad shows a branded card with the CarCad logo, Signing you in, your account email when known and a spinner over CarCad's loading art. Browser didn't open? has Open again, Still having issues? links to carcad.com.au/help, and Cancel ends the sign-in. Cancelled, timed-out (10 minutes) or failed sign-ins show Retry, offline has its own view, and a slow network no longer flashes an error on a sign-in that succeeds. The sign-in logic itself (PKCE, loopback, token handling) is unchanged.

## Platforms in this release

- macOS (Apple silicon, arm64): `CarCad-0.73.0-macOS.dmg`
- Windows ARM64: `CarCad-0.73.0-Windows-ARM64-Setup.exe`, `CarCad-0.73.0-Windows-ARM64.msi`
- Windows x64: `CarCad-0.73.0-Windows-x64-Setup.exe`, `CarCad-0.73.0-Windows-x64.msi`
- Linux x64: `CarCad-0.73.0-linux-x64.AppImage`, `carcad_0.73.0_amd64.deb`, `carcad_0.73.0_amd64.snap` (built on Ubuntu 24.04 / core24, snap-review pass)

## Install on Linux (x64)

- **AppImage**: `chmod +x CarCad-0.73.0-linux-x64.AppImage` then run `./CarCad-0.73.0-linux-x64.AppImage`.
- **Debian / Ubuntu (.deb)**: `sudo apt install ./carcad_0.73.0_amd64.deb`
- **Snap**: `sudo snap install --dangerous carcad_0.73.0_amd64.snap` (`--dangerous` is needed until CarCad is in the Snap Store). Snap Store availability for 0.73.0 follows separately.

## Install on macOS (Apple silicon, arm64)

- Open `CarCad-0.73.0-macOS.dmg` and drag CarCad to Applications. The app is ad hoc signed, not notarised.

## Install on Windows (ARM64 or x64)

- Choose ARM64 for Windows PCs with an ARM-based processor, x64 for 64-bit Intel or AMD processors.
- **Setup.exe**: run `CarCad-0.73.0-Windows-ARM64-Setup.exe` or `CarCad-0.73.0-Windows-x64-Setup.exe`.
- **MSI**: run `CarCad-0.73.0-Windows-ARM64.msi` or `CarCad-0.73.0-Windows-x64.msi`.
- The installers are unsigned, so Windows SmartScreen may warn. Choose **More info**, then **Run anyway**.
- The x64 build was tested under x64 emulation on Windows 11 ARM64, not on native x64 hardware.

Verify downloads against `SHA256SUMS.txt`.
