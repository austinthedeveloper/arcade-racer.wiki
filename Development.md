# Development

## Setup

- **Godot 4.7**, standard build (not .NET). The project uses the GL Compatibility renderer at an
  internal resolution of 640x360.
- **Python 3** with `pip install -r tools/requirements.txt` (PIL, numpy, scipy) for the sprite,
  audio and screenshot tools. A virtualenv works; point the screenshot scripts at it with
  `SHOTS_PYTHON=...`.
- `tools/test.sh` runs `godot` from your `PATH`; set `GODOT=/path/to/Godot` for another binary.

```bash
godot --path .
```

## Project layout

```
scripts/
  core/      cfg.gd (tuning constants), game.gd (main scene: menus then the race), settings,
             save data, unlocks, difficulty, attract mode, dev args, updater, boot_tree.gd
  track/     segment, track builder, sprite library, track plot, stages/ (one class per stage)
  render/    road renderer, background, car sprites, FX layer, weather, scanlines shader
  car/       player driving model, rivals and their AI, rival profiles, traffic, the garage (cars.gd)
  input/     InputRouter autoload, device profiles, DriveInput, MenuInput, assists
  race/      race flow (race.gd), rivals, scoring, drafting, launch, tour, ghosts, power-ups
  ui/        title, mode/stage/car select, options, remap, wheel settings, HUD, callouts,
             results, pause, update screen, input debug overlay, calibration wizard
  audio/     Audio autoload, SoundBank (cue -> file), RaceAudio, Radio, Announcer
scenes/      main.tscn (the game), race.tscn (the race itself)
assets/      sprites/ (in game), audio/, concept/ (generated art, not shipped), prompts/
tests/       runner, suites, golden traces, shots, fixtures, e2e smoke, perf probe
tools/       test and screenshot scripts, sprite and audio generators, export, roadmap sync
docs/        design docs, roadmap/, templates/
```

More on how it fits together in [[Architecture]].

## Dev flags

Pass them after `--`. Any race flag skips the menus.

```bash
godot --path . -- --autodrive --screenshots=200,700 --shot-dir=/tmp/shots
```

| Flag | Does |
|---|---|
| `--race` | Go straight into a race |
| `--autodrive` | The car drives itself |
| `--stage=N` | Start on stage N (1 is Palm Coast, 2 Redrock Canyon...) |
| `--car=<id>` | Pick a car by id, like `car_mesa` (ids in `scripts/car/cars.gd`) |
| `--at-segment=N` | Start N segments into the stage (the road behind counts as driven) |
| `--no-traffic`, `--no-rivals` | Empty the road |
| `--drive-x=1.8` | Start on that line and keep autodrive on it (past 1 is off the road) |
| `--screenshots=60,300 --shot-dir=DIR` | Save those frames as PNGs |
| `--callout=near_miss` | Hold a starburst callout up after GO (`Callouts.IDS`) |
| `--time-left=9` | Start with that much on the clock (the low-time look) |
| `--lightning-at=5` | Force a full lightning strike on Thunderhead at 5 s |
| `--screen=<name> --menu-shot=FILE` | Screenshot a menu and quit: `title`, `modes`, `options` (or `options:audio` etc.), `stages`, `cars`, `pause`, `unplugged`, `results`, `demo`, `update` (or `update:failed` etc.), `remap`, `wheel` |
| `--shot-as-window` | Lay the shot out as the window shows it (with `--resolution`) |
| `--settings-file=F`, `--profiles-file=F` | Use other options and binding files |
| `--attract-delay=N` | Seconds on the title before the demo race |
| `--update-api=URL` | Check another release feed (testing the updater) |

Examples:

```bash
godot --path . -- --autodrive --stage=3 --at-segment=850 --car=car_mesa --screenshots=300 --shot-dir=/tmp/shots
```

```bash
godot --path . -- --screen=stages --menu-shot=/tmp/stages.png
```

```bash
godot --path . --resolution 1600x900 -- --settings-file=/tmp/opts.cfg --screen=options:display --shot-as-window --menu-shot=/tmp/d.png
```

In game, **F1** shows the input debug overlay and **F2** opens wheel calibration.

## Working rules

These come from the repository's `CLAUDE.md`, and apply to people and agents alike:

- **Add or extend tests with every change.** `tools/test.sh` must pass.
- **Golden traces change only when play changes.** Regenerate them deliberately and give the
  reason in the commit. See [[Testing]].
- **Look at a screenshot of anything visual.** `tools/shots.sh` must pass; after a deliberate
  visual change, run `tools/shots.sh --update`, look at the new images and say why in the commit.
- **Logic a test needs goes in a plain function** (like `RoadRenderer.sprite_rect`,
  `CarSprites.steer_frame`, `CalibrationWizard.capture`), not inside `_draw` or `_process`.
- **Tests never touch the player's files**: use `TestSuite.use_scratch_profiles`,
  `use_scratch_settings` and `use_scratch_save`. New options must default to today's behavior so
  the golden traces stay valid.
- Every option stays a list or a slider: a wheel-only player can never type text.
- Add a player-facing line to `CHANGELOG.md` under **Unreleased** for anything a player would
  notice.

## Branches and pull requests

Work on a `feature/CLD-<name>` branch, never on `main`. Open a pull request; Austin merges. CI
(`.github/workflows/ci.yml`) runs `tools/test.sh` and `tools/shots.sh` (under xvfb) on every push.

When a roadmap feature is finished, close its issue and run:

```bash
python3 tools/roadmap_sync.py --fix-board --write-docs
```

See [[Roadmap]].
