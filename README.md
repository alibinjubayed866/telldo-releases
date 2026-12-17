# Telldo releases

Public update files for Telldo. No source code here; the codebase is private.

- `telldo-manifest.json` tells the app the latest version and build.
- Each GitHub Release carries `Telldo.zip` (and `Telldo.dmg` for manual install).

The app checks the manifest, downloads the zip, verifies it, replaces itself, and relaunches.
