# Tasks Manager — Releases

This repository hosts the published macOS build artifacts for **Tasks Manager**:
the installer (`.dmg`), the auto-update package (`.zip`), and the update feed
(`latest-mac.yml`).

It contains **no source code** — only compiled binaries, uploaded automatically by
`npm run release` from the (private) source repository. Installed apps read
`latest-mac.yml` from the [Releases](../../releases) page to update themselves.

Downloads live on the [**Releases**](../../releases) page.
