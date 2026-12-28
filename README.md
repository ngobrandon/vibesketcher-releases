# VibeSketcher releases

Download installers and signed update files for the VibeSketcher Mac app.

This repository holds release files only. It does not contain source code.

Each release is tagged `vX.Y.Z` and carries:

- `VibeSketcher.dmg`, the notarized installer
- `SHA256SUMS`, the SHA-256 checksums
- `vibesketcher-update.json`, the update manifest
- `vibesketcher-update.json.sig`, the Ed25519 signature of that manifest

The app only installs an update whose manifest signature matches the public key built into the app.
