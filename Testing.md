# Testing

No test addon: the project has its own small runner.

```bash
tools/test.sh                  # every suite, then the end-to-end input smoke (must pass)
```

```bash
tools/test.sh test_player_car  # one suite: filters on suite.test names, skips the e2e
```

`test.sh` runs `godot` from your `PATH`; set `GODOT=/path/to/Godot` to use another binary.

## Unit suites

`tests/run_tests.gd` runs every `tests/test_*.gd`: methods named `test_*` on a `TestSuite` (see
`tests/suite.gd`). They cover wheel and pedal normalization, calibration, remapping, menu input and
flow, options and saves, migrations, the driving model, rivals, traffic, scoring, the modes,
unlocks, audio cue logic, the updater, the export checks and renderer regressions.

Rules:

- Tests never touch the player's files: `TestSuite.use_scratch_profiles`, `use_scratch_settings`
  and `use_scratch_save`.
- Logic a test needs lives in a plain function, not in `_draw` or `_process`.
- Audio logic (which cue, which pan, which station) is tested; audio output is not.

## End-to-end smoke

`tests/e2e_input.gd` boots the real main scene on the title screen and drives it through the input
map: changes options, goes through the menus into races, uses the pause menu, rebinds a button,
switches radio station, reaches the results screen and continues.

## Golden traces

`tests/golden/` holds frame-by-frame traces of autodriven races: Palm Coast with traffic and
rivals and on a clear road, and every other stage with traffic and rivals, all on the default
options (power-ups on). Traces record the car, power-up state, traffic offsets and rival columns.
`test_golden` replays them, and also checks every stage's autodriven race finishes in time and
every rival finishes.

Rivals and traffic are seeded, so two runs are identical. **A trace changes only when play
changes.** When it's meant to:

```bash
godot --headless --path . -s res://tests/golden.gd
```

and give the reason in the commit (ideally as its own commit). What changes them:

| Change | Traces |
|---|---|
| New car | All change (its rival driver joins the pool) |
| Roadside props, span art, power-up art | Unchanged; a change means a car hits something new |
| Traffic lists or a stage's specials | Change for the stages whose traffic changes |
| New stage | One new trace; the rest unchanged |
| Display-only work (FX, HUD, parallax, draw distance) | Unchanged |

## Screenshot regression

```bash
tools/shots.sh            # compare against tests/shots/ (needs a display and PIL)
```

```bash
tools/shots.sh --update   # rewrite tests/shots/ after a deliberate visual change
```

It renders five menus (the update screen staged mid-download) and two race frames at a fixed
60 fps and compares them with `tests/shots/` (`tools/shots.py`: a difference hash plus a color
difference, with a tolerance since fonts render a little differently across platforms). Set
`SHOTS_PYTHON=...` to the Python with PIL. After `--update`, look at the new images and say why in
the commit.

## Colorblind check

```bash
python3 tools/colorblind.py /tmp/shots/frame_00300.png --all
```

Shows a screenshot as seen with protanopia, deuteranopia and tritanopia, plus a contact sheet.

## Performance probe

`tests/perf_probe.gd` drives an autodriven race on Neon Strip (7 rivals, 95 traffic cars, FX,
parallax) and times every frame. `tests/test_perf.gd` runs it headless and fails when CPU time
averages 12 ms or more, or its 95th percentile reaches 25 ms. `PERF_PROBE=skip` skips it.

```bash
godot --headless --path . -s res://tests/perf_probe.gd
```

```bash
godot --path . --resolution 1920x1080 -s res://tests/perf_probe.gd -- --perf-frames=1200
```

Other flags: `--perf-quiet` (no rivals or traffic), `--perf-draw-distance=N`, `--perf-stage=N`.

## CI

`.github/workflows/ci.yml` runs `tools/test.sh` and `tools/shots.sh` under xvfb on every push. A
pushed `v*` tag runs `.github/workflows/release.yml`: tests, export, then the GitHub Release (see
[[Releases and Updates]]). CI also smoke-runs the Linux export headlessly.

## Before finishing a change

1. `tools/test.sh` passes. Golden traces unchanged unless play is meant to change.
2. Look at a screenshot of anything visual; `tools/shots.sh` passes.
