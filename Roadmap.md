# Roadmap: November 2026 to April 2027

The six-month feature list lives in
[`docs/roadmap/`](https://github.com/austinthedeveloper/arcade-racer/tree/main/docs/roadmap),
split into eight groups. GitHub tracks state: one
[issue](https://github.com/austinthedeveloper/arcade-racer/issues?q=label%3Aroadmap) per feature,
one [milestone](https://github.com/austinthedeveloper/arcade-racer/milestones) per month, and the
[arcade racer roadmap project](https://github.com/users/austinthedeveloper/projects/4) board. The
docs stay the source of the wording.

## Groups

| Group | Doc | Covers |
|---|---|---|
| RC | [Racing core](https://github.com/austinthedeveloper/arcade-racer/blob/main/docs/roadmap/01-racing-core.md) | Rivals, positions, scoring, results, drafting, slides, collisions |
| WS | [World and stages](https://github.com/austinthedeveloper/arcade-racer/blob/main/docs/roadmap/02-world-and-stages.md) | FX, weather, parallax, stage dressing, mirror mode |
| CP | [Cars and art pipeline](https://github.com/austinthedeveloper/arcade-racer/blob/main/docs/roadmap/03-cars-and-art-pipeline.md) | Production car sprites, paint, traffic frames, UI art |
| WH | [Input and wheels](https://github.com/austinthedeveloper/arcade-racer/blob/main/docs/roadmap/04-input-and-wheels.md) | Steering lock, remapping, force feedback, Windows wheel pass |
| PR | [Presentation, audio, UI](https://github.com/austinthedeveloper/arcade-racer/blob/main/docs/roadmap/05-presentation-audio-ui.md) | Sound, music radio, announcer, HUD, menus, callouts |
| MP | [Modes and progression](https://github.com/austinthedeveloper/arcade-racer/blob/main/docs/roadmap/06-modes-and-progression.md) | Save data, Grand Tour, unlocks, Time Attack, Free Drive |
| AC | [Options and accessibility](https://github.com/austinthedeveloper/arcade-racer/blob/main/docs/roadmap/07-options-and-accessibility.md) | Display, assists, sliders, colorblind HUD, subtitles, units |
| EQ | [Engineering and quality](https://github.com/austinthedeveloper/arcade-racer/blob/main/docs/roadmap/08-engineering-and-quality.md) | Cleanup, tests, performance, releases, doc sync |

## Status (after v0.2.0)

| Group | Done |
|---|---|
| RC | 9 / 12 |
| WS | 8 / 11 |
| CP | 1 / 11 |
| WH | 6 / 10 |
| PR | 12 / 13 |
| MP | 8 / 8 |
| AC | 8 / 8 |
| EQ | 11 / 14 |

The live table, regenerated from the issues by `tools/roadmap_sync.py`, is in
[`docs/roadmap/00-overview.md`](https://github.com/austinthedeveloper/arcade-racer/blob/main/docs/roadmap/00-overview.md#status-by-group).

## Still open

Sizes: **S** a day or two, **M** about a week, **L** two weeks or more.

| ID | Feature | Size | Needs |
|---|---|---|---|
| [RC-8](https://github.com/austinthedeveloper/arcade-racer/issues/23) | **Power slide:** brake while steering at speed; tighter turn, small speed loss, squeal, smoke | M | WS-1 |
| [RC-10](https://github.com/austinthedeveloper/arcade-racer/issues/25) | **Manual gears:** optional paddles or buttons, a small top-end advantage | S | WH-2 |
| [RC-11](https://github.com/austinthedeveloper/arcade-racer/issues/26) | **Oncoming traffic and lane-change tells** on undivided roads | M | CP-6 |
| [WS-6](https://github.com/austinthedeveloper/arcade-racer/issues/33) | **Mirror mode:** every stage flipped, unlocked per stage won | S | MP-4 |
| [WS-7](https://github.com/austinthedeveloper/arcade-racer/issues/34) | **Road width and lane count** per segment, 2 to 6 lanes | M | |
| [WS-8](https://github.com/austinthedeveloper/arcade-racer/issues/35) | **Stage flow:** each stage's end dresses like the next one's start | S | RC-5 |
| [CP-1](https://github.com/austinthedeveloper/arcade-racer/issues/39) | **3D-to-sprite pipeline, Vega first:** low-poly Blender model, scripted renders at 7 steer x 3 pitch, pixel cleanup | L | |
| [CP-2](https://github.com/austinthedeveloper/arcade-racer/issues/40) | **Roll-out to the other eleven cars** | L | CP-1 |
| [CP-3](https://github.com/austinthedeveloper/arcade-racer/issues/41) | **Crash, slide and overlay frames,** per-car anchors in the manifest | M | CP-1 |
| [CP-4](https://github.com/austinthedeveloper/arcade-racer/issues/42) | **Paint colors:** palette-swap shader, 4 to 6 per car, rivals in signature colors | M | CP-2 |
| [CP-5](https://github.com/austinthedeveloper/arcade-racer/issues/43) | **Rival angle frames:** five rear frames per car | M | CP-1 |
| [CP-6](https://github.com/austinthedeveloper/arcade-racer/issues/44) | **Traffic front views and light states** (brake, signals) | M | |
| [CP-9](https://github.com/austinthedeveloper/arcade-racer/issues/46) | **Sprite LOD** to stop shimmer at distance | M | |
| [CP-10](https://github.com/austinthedeveloper/arcade-racer/issues/47) | **Car select turntable** | M | CP-2 |
| [CP-11](https://github.com/austinthedeveloper/arcade-racer/issues/48) | **UI art:** speedo, flame icons, callout starbursts, final logo, map art | M | |
| [CP-12](https://github.com/austinthedeveloper/arcade-racer/issues/49) | **Legal pass:** no lookalikes at production size, license-safe fonts | S | CP-2 |
| [WH-3](https://github.com/austinthedeveloper/arcade-racer/issues/52) | **Force feedback extension** over SDL haptics, behind an `FFB` autoload | L | EQ-11 |
| [WH-4](https://github.com/austinthedeveloper/arcade-racer/issues/53) | **Known-wheel profiles** (G29, G920, G923, T150, T300, TMX, Fanatec, Moza) | S | |
| [WH-5](https://github.com/austinthedeveloper/arcade-racer/issues/54) | **Windows wheel pass** and a compatibility table | S | WH-3 |
| [WH-8](https://github.com/austinthedeveloper/arcade-racer/issues/57) | **Web gamepad check** | S | EQ-10 |
| [PR-8](https://github.com/austinthedeveloper/arcade-racer/issues/66) | **Map stage select:** postcards on a map of the country | M | |
| [EQ-7](https://github.com/austinthedeveloper/arcade-racer/issues/93) | **Performance budget** on a low-end Mac and a Windows laptop (probe built; machines not measured) | M | |
| [EQ-10](https://github.com/austinthedeveloper/arcade-racer/issues/96) | **Web build check** on two browsers | S | WH-3 |
| [EQ-11](https://github.com/austinthedeveloper/arcade-racer/issues/97) | **GDExtension build pipeline** for the FFB extension | M | |

## The six months

| Month | Theme | Headline | Release |
|---|---|---|---|
| Nov 2026 | Stabilize and race the field | Cleanup, doc sync, rivals, positions, steering lock | v0.2.0 |
| Dec 2026 | Finish the race loop | Results, scoring, callouts, drafting, launch, saves, Grand Tour, modes, pause, difficulty | v0.3.0 |
| Jan 2027 | Stages come alive | FX, weather, parallax, HUD v2, fireworks, unlocks, display and accessibility options, performance | v0.4.0 |
| Feb 2027 | Production cars | 3D-to-sprite pipeline, crash and slide frames, rival and traffic frames, oncoming traffic, power slide, road width | v0.5.0 |
| Mar 2027 | Sound and wheels | Sound pack, radio, announcer, force feedback, known wheels, Windows pass, remapping, paint | v0.6.0 |
| Apr 2027 | Modes and polish | Time Attack, Free Drive, mirror mode, map select, turntable, assists, subtitles, manual gears, signing, legal pass | v0.7.0 (1.0 candidate) |

Work has run well ahead of this plan: much of months 2, 3, 5 and 6 shipped in v0.1.0 and v0.2.0.
What's left is mostly the car art pipeline (CP), force feedback (WH-3, EQ-11) and a few racing and
stage features.

## Dependencies

- **Rivals before everything that scores** (positions, results, scoring, standings, difficulty).
- **Save data before unlocks,** and before best times and ghosts.
- **The FX layer before weather;** the flash slider ships with lightning so it's never forced on.
- **The Vega pipeline before the other cars:** CP-1 proves it, CP-2 to CP-5 and paint reuse it.
- **Traffic front views before oncoming traffic** (CP-6 before RC-11).
- **The FFB extension needs a build pipeline** (EQ-11 ships with WH-3).

## Risks

| Risk | Mitigation |
|---|---|
| The 3D-to-sprite pipeline is new work with new tools | One car first, time-boxed to two weeks; if it fails, hand-pixel the Vega and keep the concept-sheet cars |
| Force feedback on macOS is patchy | Build and test on Windows first; the `FFB` autoload is a no-op where unsupported |
| Rivals change every golden trace | Seeded rival RNG; traces regenerated as their own commit |
| One developer, six themes | A release every month, so a slipped item moves to the next month rather than breaking a build |

## Out of scope for these six months

Split-screen two player, road forks and route choice, online play, car customization beyond paint,
Steam Deck and Linux as supported platforms, and polygon anything.

## Working with the roadmap

- Issues are titled with their ID (`RC-8 Power slide`) and labelled with their group, size
  (`size: S/M/L`) and `roadmap`. Dependencies in a body read `WS-1 (#28)` so GitHub cross-links
  them.
- The project board has Month, Group, Size, Start and Target date fields and a Status of Backlog,
  Todo, In progress or Done.
- When a feature is done, close its issue and run
  `python3 tools/roadmap_sync.py --fix-board --write-docs`: it moves the card to Done, ticks the row
  in its group doc and rewrites the status table. A PR stacked on another branch doesn't close its
  issues when it merges, so check the report after a stack lands.
- A new feature takes the next ID in its group doc and gets an issue in the same shape.
