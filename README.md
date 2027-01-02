<h1 align="center">
  <img align="top" width="44" src="https://raw.githubusercontent.com/TerminusDeus/pale-moon-linux-release/refs/heads/main/assets/logo44.png">
  <span>Pale Moon AnyLinux AppImage</span>
</h1>


<p align="center">
  <a href="https://github.com/TerminusDeus/pale-moon-linux-release/releases/latest" target="_blank"><img alt="release" src="https://img.shields.io/github/v/release/TerminusDeus/pale-moon-linux-release?label=release&labelColor=%231e1e2e&color=%2300D4AA"></a>
  <span> </span>
  <a href="https://github.com/TerminusDeus/pale-moon-linux-release/actions/workflows/release.yml" target="_blank"><img alt="build" src="https://img.shields.io/github/actions/workflow/status/TerminusDeus/pale-moon-linux-release/release.yml?branch=main&labelColor=%231e1e2e&color=%2300D4AA"></a>
  <span> </span>
  <a href="https://pkgforge-dev.github.io/Anylinux-AppImages/" target="_blank"><img alt="AnyLinux" src="https://img.shields.io/badge/AnyLinux-compatible-green?logo=linux&logoColor=white"></a>
</p>

## Overview

GitHub Action to fetch the latest **Pale Moon** Linux `x86_64` GTK3 build from `https://palemoon.org`, package it as an **AnyLinux AppImage** with [`quick-sharun`](https://github.com/pkgforge-dev/Anylinux-AppImages) and as a converted `.tar.gz`, and publish both in a GitHub release.

## Why?

Pale Moon on Linux:
- ❌ Doesn't auto-update
- ❌ Ships Linux builds as `.tar.xz` archives instead of a portable AppImage
- ❌ Doesn't provide a fixed, predictable AppImage download URL
- ✅ Has a direct upstream download link for each Linux `x86_64` GTK3 release

This action solves that by:
- Detecting the latest version from the `palemoon.org/download.php` redirect, with the Homebrew `pale-moon` Cask JSON API as a fallback
- Checking `gh release view "v<VERSION>"` first so an existing release is never downloaded or rebuilt
- Validating the upstream download endpoint before downloading the `.tar.xz`
- Extracting the archive and bundling Pale Moon with `quick-sharun` as an AnyLinux AppImage (`DEPLOY_OPENGL=1`, `DEPLOY_PULSE=1`)
- Verifying that Pale Moon's sibling libraries (`libxul.so`, `liblgpllibs.so`, `libmozsqlite3.so`, `libmozgtk.so`, and all other bundled `*.so` files) and browser resources remain available at runtime
- Repacking the upstream `.tar.xz` as `.tar.gz`, generating SHA256 checksums for both formats, and publishing all release assets

## Available Downloads

Each release includes:
- **x86_64 AnyLinux AppImage**: `PaleMoon-<VERSION>-x86_64.AppImage`
- **AppImage SHA256 checksum**: `PaleMoon-<VERSION>-x86_64.AppImage.sha256`
- **Converted GTK3 tarball** (upstream `.tar.xz` repacked as `.tar.gz`): `palemoon-<VERSION>.linux-x86_64-gtk3.tar.gz`
- **Tarball SHA256 checksum**: `palemoon-<VERSION>.linux-x86_64-gtk3.tar.gz.sha256`

> Only Linux `x86_64` (GTK3) is supported. ARM64 and 32-bit builds are not published.

Verify a download with:

```bash
sha256sum -c PaleMoon-<VERSION>-x86_64.AppImage.sha256
sha256sum -c palemoon-<VERSION>.linux-x86_64-gtk3.tar.gz.sha256
```

## Install and Update

### Install with `bin`

Install the latest Pale Moon AppImage using [`bin`](https://github.com/marcosnils/bin):

```bash
# Install bin
curl -fsSL https://marcosnils.github.io/bin/install.sh | sh

# Install Pale Moon
bin install -a https://github.com/TerminusDeus/pale-moon-linux-release

# Update Pale Moon
bin update palemoon.appimage
```

### Install and auto-update with Gear Lever

Add the AppImage in [Gear Lever](https://github.com/mijorus/gearlever) and configure the wildcard update URL:

```text
https://github.com/TerminusDeus/pale-moon-linux-release/releases/download/*/PaleMoon-*-x86_64.AppImage
```

Gear Lever will resolve the wildcard against the latest GitHub release and offer updates automatically.

### Manual install

Download the latest AppImage from the [releases page](https://github.com/TerminusDeus/pale-moon-linux-release/releases/latest), verify its checksum, make it executable, and run it:

```bash
chmod +x PaleMoon-<VERSION>-x86_64.AppImage
./PaleMoon-<VERSION>-x86_64.AppImage
```

### GTK3 tarball

Each release also publishes the upstream Linux `x86_64` GTK3 archive repacked as `.tar.gz` for users who prefer a traditional tarball:

```bash
sha256sum -c palemoon-<VERSION>.linux-x86_64-gtk3.tar.gz.sha256
tar -xzf palemoon-<VERSION>.linux-x86_64-gtk3.tar.gz
./palemoon/palemoon
```

The tarball requires GTK3 and the usual desktop runtime libraries from your distribution; the AppImage bundles its runtime dependencies and includes the `uruntime` extract-and-run fallback.

## Linux Runtime Notes

- The AppImage is built with [`quick-sharun`](https://github.com/pkgforge-dev/Anylinux-AppImages) and uses the zero-dependency **`uruntime`** runtime.
- Required libraries (including GTK3, OpenGL/Mesa, PulseAudio, and Pale Moon's sibling `.so` files) are bundled in the AppImage, so you do not need to install Pale Moon's dependencies on your distribution.
- `uruntime` supports both FUSE mounting and an extract-and-run fallback, so the AppImage works even in environments without FUSE.
- Pale Moon's browser data and resource files are staged alongside the launcher so `dlopen()` finds `libxul.so`, `liblgpllibs.so`, `libmozsqlite3.so`, and `libmozgtk.so` at runtime.
- The AppImage is `x86_64` only; ARM64 and 32-bit builds are not supported.

## 📅 Release Status
- **⏳ Last Released On**: 2026-12-29 09:57:04 UTC
- **🔄 Last Run**: 2027-01-02 04:06:37 UTC
