# Reelx downloads

Desktop builds of the Reelx video editor, for members of the reelx-dev organisation (this repository is private). Each [release](https://github.com/reelx-dev/reelx-releases/releases) holds the files for one version, a `.sha256` file for each, and `build-info.json` (version, build number and the source commits it was built from). This repository holds no source code; the editor's source is at [reelx-dev/reelx_editor](https://github.com/reelx-dev/reelx_editor).

The phone apps come from Google Play and TestFlight, not from here.

## macOS

Download `Reelx-<version>-macos.dmg`, open it and drag **Reelx** to **Applications**. The app is signed with a Developer ID and notarized by Apple, so it opens without a warning. The on-device assistant needs an Apple silicon Mac; everything else also runs on Intel Macs.

## Linux (x64)

Debian, Ubuntu and their derivatives:

```sh
sudo apt install ./reelx_<version>_amd64.deb
```

This installs the app to `/opt/reelx` with a menu entry and a `reelx` command, and pulls in the libraries it needs (GTK 3, GLib, libmpv, json-glib). Export and media analysis use the system `ffmpeg`, which apt installs as a recommended package.

Other distributions: unpack `Reelx-<version>-linux-x64.tar.gz` and run `reelx_editor_app` in the folder. Install GTK 3, libmpv, json-glib and ffmpeg with your package manager first.

## Windows (x64)

Download `Reelx-<version>-windows-x64-setup.exe` and run it. It installs for your user only (no administrator rights) with a Start menu entry. The installer isn't code-signed yet, so Windows SmartScreen shows "Windows protected your PC" the first time: choose **More info**, then **Run anyway**.

Without installing: unpack `Reelx-<version>-windows-x64.zip` and run `reelx_editor_app.exe`. Export and media analysis use `ffmpeg` on `PATH` (for example `winget install Gyan.FFmpeg`).

## Checking a download

```sh
shasum -a 256 -c Reelx-<version>-macos.dmg.sha256      # macOS
sha256sum -c reelx_<version>_amd64.deb.sha256           # Linux
certutil -hashfile Reelx-<version>-windows-x64-setup.exe SHA256   # Windows: compare with the .sha256 file
```

## Updates

Fixes that change only the app's Dart code reach installed apps on their own: the app downloads them in the background and uses them from the next launch. Anything else comes as a new release here.
