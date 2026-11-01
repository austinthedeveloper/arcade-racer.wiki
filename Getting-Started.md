# Getting Started

## Download a release

Every version is on the [Releases page](https://github.com/austinthedeveloper/arcade-racer/releases).
Each release has:

| File | Platform |
|---|---|
| `SundownRun-<version>-windows.zip` | Windows x86_64: one `.exe` with the game packed in |
| `SundownRun-<version>-macos.zip` | macOS universal (Intel and Apple silicon) |
| `SundownRun-<version>-web.zip` | Web: a static site, any host works (no COOP/COEP headers needed) |
| `SundownRun-<version>-linux.zip` | Linux x86_64: **not supported**, for testing only |
| `SundownRun-<version>.pck` and `.json` | The update pack the desktop games download by themselves |

### First launch: the security warnings

The builds are not code-signed or notarized yet (see [[Releases and Updates]] for why), so the
operating system warns the first time:

- **Windows:** SmartScreen says the app is unrecognized. Click *More info*, then *Run anyway*.
- **macOS:** Gatekeeper blocks the first open. Right-click the app and choose *Open*. If macOS
  says the app is damaged, run:

```bash
xattr -cr "/Applications/Sundown Run.app"
```

### Updates

From 0.2.0 on, the desktop game updates itself: each start checks GitHub for a newer release,
downloads it, checks it and restarts on it. 0.1.0 has no updater, so if you have 0.1.0, download
0.2.0 by hand once. More in [[Releases and Updates]].

## Run from source

1. Install **Godot 4.7** (the standard build, not .NET).
2. Clone the repository.
3. In Godot choose **Import** and pick `project.godot`, then press **F5** (or Play).

Or from a terminal:

```bash
godot --path .
```

The game opens on the title screen, then the mode select, stage select and car select. Left on
the title for 20 seconds it plays an autodriven demo race (attract mode) until you press
anything.

## Next

- [[Controls]] for the bindings, [[Using a Wheel]] if you race with a wheel and pedals.
- [[Options]] for auto gas (good for young players), assists, difficulty and display.
- [[Game Modes]] for what each mode does and how cars and stages unlock.
