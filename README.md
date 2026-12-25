# StoreDesk Releases

This repo hosts the download files for StoreDesk. It doesn't host source
code — just installers, published automatically as **GitHub Releases**
whenever a new version ships.

## Why a separate repo

StoreDesk's source code repo is private. GitHub Release assets on a private
repo aren't publicly downloadable without repo access — so this repo exists
just to hold the public installer downloads, kept separate from the source.

## How publishing works now (fully automatic)

A GitHub Actions workflow in the source repo (`.github/workflows/release.yml`)
builds the Windows, macOS (Intel + Apple Silicon) and Linux installers on
GitHub's own machines and publishes them here as a Release, every time a
version tag is pushed. Nobody uploads files by hand.

The download site's buttons point at stable links like:

```
https://github.com/akintundeoluwaseun/StoreDesk-releases/releases/latest/download/StoreDesk-Setup-Windows.exe
```

`.../releases/latest/download/<file>` always redirects to that exact file
from whichever release is newest — so the website never needs touching
again after this is set up once, however many versions ship after this.

## One-time setup (already done once this works)

The workflow needs a token that can publish releases *here*, since the
default token GitHub gives a workflow can only write to the repo it runs in
(the private source repo), not this one. That token is stored as a secret
named `RELEASES_PAT` in the source repo's own settings
(Settings → Secrets and variables → Actions) — a fine-grained GitHub token
scoped only to this repo, with Contents: Read and write.

## Current files

| File                            | Platform                  |
|----------------------------------|----------------------------|
| `StoreDesk-Setup-Windows.exe`     | Windows                   |
| `StoreDesk-macOS-arm64.dmg`       | macOS, Apple Silicon       |
| `StoreDesk-macOS-x64.dmg`         | macOS, Intel               |
| `StoreDesk-macOS-arm64.zip`       | macOS, Apple Silicon (zip) |
| `StoreDesk-macOS-x64.zip`         | macOS, Intel (zip)         |
| `StoreDesk-Linux-x64.AppImage`    | Linux, portable            |
| `StoreDesk-Linux-x64.deb`         | Linux, Debian/Ubuntu       |
| `StoreDesk-Linux-x64.rpm`         | Linux, Fedora/RHEL         |
