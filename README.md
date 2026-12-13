# Reelx downloads

Desktop builds of the Reelx video editor. Each [release](https://github.com/reelx-dev/reelx-releases/releases) holds the files for one version and a `.sha256` file for each. This repository holds no source code.

Reelx is also on the [App Store](https://apps.apple.com/app/id6826476530), [Google Play](https://play.google.com/store/apps/details?id=com.reelx.editor) and the [Snap Store](https://snapcraft.io/reelx).

## macOS

Download `Reelx-<version>-macos.dmg`, open it and drag **Reelx** to **Applications**. The app is signed with a Developer ID and notarized by Apple, so it opens without a warning. Requires macOS 12 or later; the on-device assistant needs an Apple silicon Mac.

## Linux (x64)

Ubuntu 24.04, Debian 13 or newer:

```sh
sudo apt install ./reelx_<version>_amd64.deb
```

This installs the app to `/opt/reelx` with a menu entry and a `reelx` command, and pulls in the libraries it needs. Reelx ships its own FFmpeg (LGPL). For H.264 export without an NVIDIA GPU, Reelx offers to download Cisco's OpenH264 the first time you export.

The `.tar.gz` holds the same app without the package. It needs the libraries the `.deb` pulls in, and glibc 2.38 or newer. On Ubuntu 24.04 or Debian 13, install them first:

```sh
sudo apt install libgtk-3-0t64 libglib2.0-0t64 libmpv2 libgles2 libegl1 libjson-glib-1.0-0 \
  libsecret-1-0 libgstreamer1.0-0 libgstreamer-plugins-base1.0-0 libxcb1 libxcb-shm0 \
  libxcb-xfixes0 libxcb-shape0 libpulse0 zlib1g libbz2-1.0 gstreamer1.0-plugins-good
```

Then unpack `Reelx-<version>-linux-x64.tar.gz` and run `reelx_editor_app` in the folder.

Other distributions: glibc 2.38 or newer and GCC 13's libstdc++ (Fedora 39, Arch and openSUSE Tumbleweed have them), then install your distribution's packages for GTK 3, libmpv (mpv's library), OpenGL ES and EGL (Mesa), json-glib, libsecret, GStreamer with its base and good plugins, PulseAudio's client library (or PipeWire's PulseAudio support), libxcb, zlib and bzip2.

## Windows (x64)

Windows 10 or 11, 64-bit.

Download `Reelx-<version>-windows-x64-setup.exe` and run it. It installs Reelx for your user only (in `%LOCALAPPDATA%\Programs\Reelx`), without asking for administrator rights, and adds it to the Start menu. Uninstall it from **Settings › Apps**.

The installer is not code-signed yet, so the first time you run it Windows may show **"Windows protected your PC"** (SmartScreen). Check the file first (below), then choose **More info** and **Run anyway**. If your browser keeps the download blocked, open its downloads list and choose **Keep**.

`Reelx-<version>-windows-x64.zip` holds the same app without the installer: unpack it to a folder of your own and run `reelx_editor_app.exe`. Reelx ships its own FFmpeg (LGPL) and the Visual C++ runtime it needs.

Reelx installed with the installer updates itself: new versions download in the background and install when you quit (or choose **Update** in the window's corner, then **Restart to update**). You can turn this off in **Settings › General › Automatic updates**. The `.zip` doesn't update itself: when a new version is out, its **Update** button opens this page.

## Checking a download

```sh
shasum -a 256 -c Reelx-<version>-macos.dmg.sha256      # macOS
sha256sum -c reelx_<version>_amd64.deb.sha256           # Linux
```

On Windows, in PowerShell, compare the hash with the one in the `.sha256` file (or the release's SHA-256 table):

```powershell
(Get-FileHash .\Reelx-<version>-windows-x64-setup.exe -Algorithm SHA256).Hash
Get-Content .\Reelx-<version>-windows-x64-setup.exe.sha256
```

## Licences

Third-party notices ship inside each package (`THIRD_PARTY_NOTICES.md`) and in the app's Licenses page, including FFmpeg (LGPL) with its source and build details.

## Support

https://reelx.dev/support/ — support@reelx.dev
