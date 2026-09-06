# UniverseBuilder

A universe-building engine -- a tool for creating, managing and expressing fictional universes.
It holds any number of independent universes, each with structured, human-readable data
(characters, locations, events, factions, and the relationships and timelines between them), and
expresses that data through modules.

It is a desktop application, a command-line tool, and an MCP server for AI assistants -- the same
engine behind all three.

**This repository carries the downloads. The source lives elsewhere and is not public.**

## Releases

Builds are published under [Releases](../../releases). Each release carries one archive per
operating system:

| File | For |
|---|---|
| `UniverseBuilder-<version>-windows-x86_64.zip` | Windows 10/11, 64-bit |
| `UniverseBuilder-<version>-macos-arm64.tar.gz` | macOS on Apple Silicon |
| `UniverseBuilder-<version>-linux-x86_64.tar.gz` | Linux, glibc 2.34 or newer |

Extract the archive and run the app from the folder it produces. Nothing needs to be installed
and Python is not required -- each archive carries its own runtime. Inside you will find:

- `UniverseBuilder-App` (`.exe` on Windows) -- the desktop application
- `ub` -- the command-line interface; `ub --help` lists everything it does
- `ub-mcp` -- the MCP server, for use from an AI assistant
- `licenses/` -- our licence, the third-party notices, and the components this build ships
- `build-source.json` -- the exact source commit this binary was compiled from

Your universes are stored in `UniverseBuilder/universes` in your home folder, deliberately
outside the application folder, so replacing the app never touches your work.

## These builds are not code-signed

They carry no Authenticode signature on Windows and no Apple notarization on macOS, so the
operating system will warn you the first time you run one:

- **Windows** shows "Windows protected your PC". Choose *More info*, then *Run anyway*.
- **macOS** refuses the first launch. Right-click the app, choose *Open*, then confirm.
- **Linux** requires no signature and will not warn you.

This is a beta. Signing is a deliberate later step, not an oversight.

## Reporting a problem

Open an [issue](../../issues). The single most useful thing to attach is your log folder --
`.universebuilder/logs` in your home folder -- together with the version from `ub --version`
and the operating system you are on.
