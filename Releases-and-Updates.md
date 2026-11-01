# Releases and Updates

How a version of Sundown Run gets out, and the decisions behind it. Source:
[`docs/10-releases.md`](https://github.com/austinthedeveloper/arcade-racer/blob/main/docs/10-releases.md)
and the README's Releases section. What changed in each version is in
[`CHANGELOG.md`](https://github.com/austinthedeveloper/arcade-racer/blob/main/CHANGELOG.md) and on
the [Releases page](https://github.com/austinthedeveloper/arcade-racer/releases).

## Cadence

One pre-release tag a month, at the end of each roadmap month, the 1.0 candidate last:

| Tag | Month | Milestone |
|---|---|---|
| v0.1.0 | Oct 2026 | The first release (2026-10-31) |
| v0.2.0 | Nov 2026 | M1 (released 2026-11-01) |
| v0.3.0 | Dec 2026 | M2 |
| v0.4.0 | Jan 2027 | M3 |
| v0.5.0 | Feb 2027 | M4 |
| v0.6.0 | Mar 2027 | M5 |
| v0.7.0 | Apr 2027 | M6, the 1.0 candidate |

A fix in between is a patch tag (v0.2.1). A tag with a suffix (v0.3.0-beta) is marked as a
pre-release on GitHub, and the auto-updater still offers it.

## Cutting a release

1. `tools/test.sh` and `tools/shots.sh` pass on `main`.
2. In `CHANGELOG.md`, rename **Unreleased** to `[x.y.z] - YYYY-MM-DD` and start a new empty
   **Unreleased** above it. Every line says what a player notices, not which file changed.
3. Set `config/version="x.y.z"` in `project.godot`. `test_export` checks the changelog has a
   section for this version, so a bump without notes fails the tests.
4. Merge that, then tag and push:

```bash
git tag vx.y.z && git push origin vx.y.z
```

5. `.github/workflows/release.yml` stops at once if `tools/changelog.py` finds no section for the
   tag. Otherwise it runs the tests, exports, and publishes the release with the changelog section
   as "What's new" above the download notes.
6. Start the previous release's desktop build and check it updates itself to the new one.

Running the workflow by hand (Actions > Release > Run workflow) builds the zips as a workflow
artifact without publishing.

## Exports

`tools/export.sh [version]` builds into `build/release/SundownRun-<version>-<platform>.zip`. It
needs the Godot 4.7.2 export templates (Editor > Manage Export Templates); the presets are in
`export_presets.cfg`.

| Platform | Notes |
|---|---|
| Windows x86_64 | One `.exe` with the game packed in. Unsigned. |
| macOS universal | Ad-hoc signed, not notarized. |
| Web | Single-threaded, so any static host works without COOP/COEP headers. Mainly keyboard and pad. |
| Linux x86_64 | Not supported; for testing only. CI smoke-runs it headlessly; a Steam Deck test may follow. |

## The auto-updater

From 0.2.0 on, the desktop games update themselves: download once, and every start checks GitHub
for the latest release.

- Each release also carries `SundownRun-<version>.pck` (the whole game without the engine, about
  18 MB) and `SundownRun-<version>.json` (version, Godot version, size, SHA-256), written by
  `tools/export.sh`.
- The exported game opens on the update screen. When a newer release is for the same Godot
  version, it downloads the pack into `user://updates/`, checks its SHA-256 and restarts on it. It
  goes on to the title when up to date, offline, or after 8 s. A failed download offers retry or
  play.
- `BootTree` (`scripts/core/boot_tree.gd`, the main loop) loads the pack before anything else at
  every start. An update that never reaches the title is skipped, and a damaged pack falls back to
  the built-in game.
- A release that moves to another Godot version, or changes a `project.godot` setting other than
  the version, needs a full download; the update screen links to the releases page.
- 0.1.0 has no updater, so 0.2.0 has to be downloaded by hand once.

To try it without publishing: export two versions, serve the newer one's `.pck`, `.json` and a
`release.json` in GitHub's shape from a local web server, and start the older build with
`-- --update-api=http://127.0.0.1:8765/release.json`.

## Decision: no code signing yet (2026-11-01)

The builds stay unsigned on Windows and ad-hoc signed (not notarized) on macOS until the 1.0
candidate at least.

- **Why:** the players are friends and family, who can get past the first-launch warning with the
  steps in the release notes. Signing costs money every year (the Apple Developer Program is $99 a
  year; Windows signing runs from about $10 a month to a few hundred dollars a year), and
  notarization adds secrets and a slow Apple step to the workflow.
- **What players see:** SmartScreen on Windows (*More info*, *Run anyway*); Gatekeeper on macOS
  (right-click, *Open*, or `xattr -cr "/Applications/Sundown Run.app"` if it says the app is
  damaged). See [[Getting Started]].
- **The updater is not affected:** it downloads a `.pck`, not an executable, and checks its
  SHA-256, so updates need no signature and raise no warning.
- **Revisit when** the game goes on a store, or a player can't get past the warning. Then: an
  Apple Developer ID and `notarytool` in the workflow, and Azure Trusted Signing for the `.exe`.

## Decision: GitHub Releases only for now (2026-11-01)

The updater already reads GitHub, so nothing else needs an account or upkeep. **itch.io** comes
next, once the game is worth showing to people who don't know Austin: the Web zip uploads as an
HTML game and the desktop zips as downloads (`butler push` from the workflow), and an itch
download still updates itself from GitHub. Steam comes after that, if ever. A store page draft is
in `docs/10-releases.md`.
