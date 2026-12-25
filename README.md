# StoreDesk Releases

This repo hosts the download files for StoreDesk. It doesn't host source
code — just installers, one **GitHub Release** per version.

## Why Releases, not plain folders

GitHub refuses any file over **100 MB** uploaded the normal way (drag-and-drop
into a folder, or the "Add file" button) — it just rejects it. StoreDesk's
installers are 90–130 MB each. **Releases** are a separate GitHub feature
built specifically for this: attached files there can be up to 2 GB, and
they get a stable, direct download link that starts the download
immediately — no "scan for viruses" confirmation page like Google Drive.

So: **installer files always go into a Release, never committed straight
into this repo.**

## How to publish a new version (step by step)

1. On this repo's GitHub page, click **Releases** (right-hand sidebar) →
   **Create a new release** (or **Draft a new release**).
2. **Tag**: use the version number, e.g. `v1.0.0-rc.3`.
3. **Release title**: something readable, e.g. "StoreDesk 1.0.0-rc.3".
4. **Description**: whatever's changed in this version (optional).
5. Drag all six installer files into the assets box at the bottom:
   - `StoreDesk-Setup-1.0.0-rc.3-Windows.exe`
   - `StoreDesk-1.0.0-rc.3-macOS-AppleSilicon.zip`
   - `StoreDesk-1.0.0-rc.3-macOS-Intel.zip`
   - `StoreDesk-1.0.0-rc.3-Linux-x86_64.AppImage`
   - `StoreDesk-1.0.0-rc.3-Linux-amd64.deb`
   - `StoreDesk-1.0.0-rc.3-Linux.x86_64.rpm`

   (These are the same six files already sent to you in chat — drag them
   straight from wherever you saved them.)
6. Click **Publish release**.
7. Each uploaded file gets its own permanent link, shaped like:
   `https://github.com/akintundeoluwaseun/StoreDesk-releases/releases/download/v1.0.0-rc.3/StoreDesk-Setup-1.0.0-rc.3-Windows.exe`

   Tell me the tag you used (or just say "published") and I'll wire the six
   links into the download site's buttons myself — no need to paste each
   link by hand.

## Current version

| Version        | Status         |
|----------------|----------------|
| 1.0.0-rc.3     | Not yet published — waiting on the steps above |

This table gets updated by hand each time a new Release goes up.
