# UniverseBuilder

A universe-building engine -- a tool for creating, managing and expressing fictional universes.
It holds any number of independent universes, each with structured, human-readable data
(characters, locations, events, factions, and the relationships and timelines between them).

This is the free edition: the desktop application.

**This repository carries the downloads. The source lives elsewhere and is not public.**

## Releases

Builds are published under [Releases](../../releases). Each release carries one archive per operating system, and for macOS an installer:

| File | For |
|---|---|
| `UniverseBuilder-<version>-free-windows-x86_64.zip` | Windows 10/11, 64-bit |
| `UniverseBuilder-<version>-free-macos-arm64.dmg` | macOS on Apple Silicon: the installer |
| `UniverseBuilder-<version>-free-macos-arm64.tar.gz` | macOS on Apple Silicon: the same app, as an archive |
| `UniverseBuilder-<version>-free-linux-x86_64.tar.gz` | Linux, glibc 2.34 or newer |

On macOS, open the `.dmg` and drag UniverseBuilder to Applications; its `Read Me First.txt` gives the steps for the first open. Elsewhere, extract the archive and run the app from the folder it produces. **Python is not required** -- each build carries its own runtime. Inside you will find (on macOS, in `UniverseBuilder.app/Contents/MacOS/`):

- `UniverseBuilder-App` (`.exe` on Windows; `universebuilder-app` on macOS and Linux) -- the desktop application
- `licenses/` -- our licence, the third-party notices, and the components this build ships
- `build-source.json` -- the exact source commit this binary was compiled from

Your universes are stored in `UniverseBuilder/universes` in your home folder, deliberately
outside the application folder, so replacing the app never touches your work.

### One extra step on Linux

The archive carries Qt, but not the system libraries Qt itself links against -- graphics,
keyboard and X11 support belong to your distribution. A desktop install almost always has them
already. A minimal, server or container install does not, and the app will fail to start with a
message mentioning `xcb`, "Qt platform plugin", or `libGL.so.1: cannot open shared object file`.

```
sudo apt install libegl1 libgl1 libxcb-cursor0 libxkbcommon-x11-0 \
                 libxcb-icccm4 libxcb-keysyms1 libxcb-shape0
```

Verified on Ubuntu 22.04. On Fedora the equivalent is `sudo dnf install mesa-libEGL mesa-libGL
xcb-util-cursor libxkbcommon-x11 xcb-util-wm xcb-util-keysyms`, which we have not tested. If a
different library is named, `ldd` on the app binary will say which one.

Windows and macOS need none of this.

## These builds are not code-signed

They carry no Authenticode signature on Windows and no Apple notarization on macOS, so the
operating system will warn you the first time you run one:

- **Windows** shows "Windows protected your PC". Choose *More info*, then *Run anyway*.
- **macOS** blocks the first open of each newly downloaded copy. Choose *Done*, then in System Settings, *Privacy & Security*, click *Open Anyway* and open the app again.
- **Linux** requires no signature and will not warn you.

This is a beta. Signing is a deliberate later step, not an oversight.

## Reporting a problem

Open an [issue](../../issues). The single most useful thing to attach is your log folder --
`.universebuilder/logs` in your home folder -- together with the version from
*Help > About* and the operating system you are on.
