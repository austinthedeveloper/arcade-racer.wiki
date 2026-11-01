# Known Bugs

From [`docs/09-known-bugs-and-cleanup.md`](https://github.com/austinthedeveloper/arcade-racer/blob/main/docs/09-known-bugs-and-cleanup.md),
a snapshot taken after the round 4/5 build (2026-10-30) and kept up to date as fixes landed. New
bugs go in [GitHub issues](https://github.com/austinthedeveloper/arcade-racer/issues). For wheel
problems, include a screenshot of the F1 input overlay.

## Still open

| # | Severity | Bug | Where | Plan |
|---|---|---|---|---|
| A4 | Low | **Brake glow and nitro flame are placed for the Vega on all 12 cars.** The trike, buggy and van likely look off. | `scripts/render/car_sprites.gd` | Per-car anchors in the manifest (CP-3) |
| G6 | Low | **A missing traffic sprite crashes the game.** The loader only warns, but `Traffic.spawn` indexes the sprite table directly. Tests check every file exists, so it's unlikely. | `traffic.gd`, `car_sprites.gd`, `power_ups.gd` | |

## Fixed

| # | Bug | Fixed in |
|---|---|---|
| — | Magenta showing under the Mesa and in small gaps on other vehicles: interior gaps under 150 px weren't keyed | The keying pass, with a regression test |
| A1 | Magenta reflected into the window glass of several traffic vehicles | CP-7 (`make_car_sprites.GLASS`) |
| A2 | Pink halo around glowing parts and a pink tinge on outlines | CP-7 (`spritelib.despill`) |
| A3 | A one-pixel purple line under some vehicles | CP-7 (a wider fringe pass near the key hue) |
| G1 | Segment skipping at nitro speed: pickups missed, traffic passed through | Cleanup phase 1 (check every segment crossed) |
| G2 | A bump moved the car but not its distance, so checkpoints and the progress bar drifted | Cleanup phase 1 |
| G3 | A side-swipe treated as a rear-end | RC-9 |
| G4 | Rammed cars never came back onto the road | RC-9 |
| G5 | Auto gas could drop new input fields | Cleanup phase 1 (`DriveInput.copy()`) |
| U1 | The F1 overlay opened in the menus stayed up all race | Cleanup phase 1 |
| U2 | Dev flags reparsed every race; frame counter not reset on restart | Cleanup phase 3 |
| T1 | The span opening test always passed | Cleanup phase 1 |
| T2 | Golden traces didn't record power-up state or traffic offsets | Cleanup phase 4 |
| T3 | The technical design doc was stale | Cleanup phase 4, EQ-1 |
| T4 | Leftovers, and nine race-furniture sprites loaded but never placed | Cleanup phase 1, WS-5 |
| WH-10 | A wheel scrolled the Options screen down forever | v0.2.0 |
| — | Mirrored roadside sprites drawn one sprite-width off, putting palms on the road | Round 2 |

## The cleanup plan (done)

After round 4/5 the code was in decent shape (no script over about 320 lines, no TODO or FIXME
markers); the cost was duplication, shared-state shortcuts and magic numbers. Four phases, one PR
each, all landed (EQ-2 to EQ-5):

1. **Quick fixes** (play changes): G1, G2, U1, G5, T4, T1, and the docs.
2. **A shared sprite library for the Python tools:** `tools/spritelib.py`, numpy instead of
   per-pixel loops (a full car rebuild went from 90 s to seconds), the JSON manifest the game
   loads, and the keying fixes.
3. **GDScript structure** (behavior-neutral): `Track.finish_stage()`, one text helper, wheel hints
   in `InputRouter`, clear ownership of shared state, magic numbers into `Cfg`, dev flags parsed
   once.
4. **Tests:** stronger golden traces and tests for every fixed bug.
