# Bard

A music player for Windows, Android, Mac and Linux. This page holds the downloads, Flatpak repository,
and what's new in each version; Bard checks here for updates and asks before installing one.

**[Download the latest version](https://github.com/Cyberstand/bard-releases/releases/latest)**

| | Download | |
| --- | --- | --- |
| **Windows** 10 / 11 (64-bit) | `BardSetup-<version>.exe` | A setup wizard, no admin rights needed. |
| **Android** 8 and later | `Bard-<version>.apk` | Open it on the phone; Android asks once to allow installing it. |
| **Mac** (Apple silicon native) | `Bard-<version>.dmg` | Drag Bard onto Applications; the first time, Control-click it and choose Open. |
| **Linux** (64-bit, Wayland + Libadwaita) | `Bard-<version>.flatpak` | Open in GNOME Software / Discover, or `flatpak install Bard-<version>.flatpak`. |

### Linux Flatpak repository

Installing `Bard-<version>.flatpak` automatically configures the `bard` Flatpak remote (`bard.flatpakrepo`),
or you can add the repository directly:

```sh
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
flatpak remote-add --if-not-exists bard https://raw.githubusercontent.com/Cyberstand/bard-releases/main/bard.flatpakrepo
flatpak install bard com.bard.player
flatpak run com.bard.player
```

On Windows, Mac and Linux, Bard plays through [FFmpeg](https://ffmpeg.org): the Windows setup offers to
install it; on a Mac, `brew install ffmpeg`; on Linux, the Flatpak bundle includes static `ffmpeg` and `ffprobe`.
