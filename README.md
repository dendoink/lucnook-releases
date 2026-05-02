# lucnook releases

Public download mirror for the **lucnook** desktop app. Source code lives at [`dendoink/lucnook`](https://github.com/dendoink/lucnook) (private). This repo only hosts the release artifacts so anonymous users can:

- Download installers from the public website
- Receive auto-updates inside the running app

**Do not commit code here.** Releases are published exclusively by the source repo's CI (`.github/workflows/release.yml`) on every `v*` tag.

## What lives here

- **Releases** (one per tagged version) — installers + signing manifests:
  - `lucnook_<version>_universal.dmg` — macOS universal (Apple Silicon + Intel)
  - `lucnook_<version>_x64-setup.exe` / `.msi` — Windows
  - `open_<version>_amd64.deb` / `.AppImage` — Linux
  - `latest.json` — Tauri auto-update manifest (signed)
- **`latest-beta.json` on `main`** — auto-update manifest for the beta channel.

## URLs

| Channel | Manifest URL (auto-update) |
|---|---|
| Stable | `https://github.com/dendoink/lucnook-releases/releases/latest/download/latest.json` |
| Beta   | `https://raw.githubusercontent.com/dendoink/lucnook-releases/main/latest-beta.json` |

| Channel | Installer URL pattern (manual download) |
|---|---|
| Stable | `https://github.com/dendoink/lucnook-releases/releases/latest/download/<filename>` |
| Beta   | `https://github.com/dendoink/lucnook-releases/releases/download/<tag>/<filename>` |

The official website should link to the manual-download URLs.
