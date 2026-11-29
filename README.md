# Reelx downloads

Desktop builds of the Reelx video editor. Each [release](https://github.com/reelx-dev/reelx-releases/releases) holds the files for one version, a `.sha256` file for each, and `build-info.json`. This repository holds no source code.

The phone apps come from the App Store and Google Play.

## macOS

Download `Reelx-<version>-macos.dmg`, open it and drag **Reelx** to **Applications**. The app is signed with a Developer ID and notarized by Apple, so it opens without a warning. Requires macOS 12 or later; the on-device assistant needs an Apple silicon Mac.

## Linux (x64)

Ubuntu 24.04, Debian 13 or newer:

```sh
sudo apt install ./reelx_<version>_amd64.deb
```

This installs the app to `/opt/reelx` with a menu entry and a `reelx` command, and pulls in the libraries it needs. Reelx ships its own FFmpeg (LGPL). For H.264 export without an NVIDIA GPU, Reelx offers to download Cisco's OpenH264 the first time you export.

Other distributions: unpack `Reelx-<version>-linux-x64.tar.gz` and run `reelx_editor_app` in the folder.

## Checking a download

```sh
shasum -a 256 -c Reelx-<version>-macos.dmg.sha256      # macOS
sha256sum -c reelx_<version>_amd64.deb.sha256           # Linux
```

## Licences

Third-party notices ship inside each package (`THIRD_PARTY_NOTICES.md`) and in the app's Licenses page, including FFmpeg (LGPL) with its source and build details.

## Support

https://reelx.dev/support/ — support@reelx.dev
