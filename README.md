# Music

A music player for songs you already own.

**[Download for Windows](https://github.com/gh0stet/music-app-downloads/releases/latest)** (the file `Music-Setup-….exe` under "Assets")

Needs 64-bit Windows 10 or 11. It installs for your user only, without administrator rights.

The installer is not signed yet, so Windows will probably warn you: choose "More info", then "Run anyway". Where Smart App Control is on, Windows blocks it.

The app updates itself: "Check for updates" in the app installs a new version and keeps your library. It only accepts versions that are signed with our key.

The source code is at [gh0stet/sviri](https://github.com/gh0stet/sviri).

The app plays through libmpv (LGPL 2.1 or later), built with [this script](libmpv-build-windows.sh). The sources and licenses are listed in `SOURCES.txt` and `licenses` in the program folder.
