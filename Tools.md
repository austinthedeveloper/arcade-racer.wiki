# Tools

Everything in [`tools/`](https://github.com/austinthedeveloper/arcade-racer/tree/main/tools). The
Python tools need `pip install -r tools/requirements.txt` (PIL, numpy, scipy).

## Sprite pipeline

All the art in the game is cut from generated concept art in `assets/concept/` (not shipped). The
sprite tools share `tools/spritelib.py`: keying the magenta background, finding objects, crop
masking, despill, pixel-art downscaling and background strips. A full rebuild takes about 20 s.

Each tool's spec (`STAGES`, `TRAFFIC`, `SPANS`, `DRAWN`...) is the source of every sprite's world
height, collide fraction and scale. Every tool rewrites `assets/sprites/manifest.json`, which the
game loads.

| Command | Rebuilds |
|---|---|
| `python3 tools/make_car_sprites.py <concept_dir> .` | Player cars (seven steering frames each) and traffic |
| `python3 tools/make_stage_sprites.py assets/concept . <stage>` | A stage's background layers and roadside sprites (`shared` for race furniture) |
| `python3 tools/make_span_sprites.py assets/concept .` | Tunnels, bridges, arches and race gates |
| `python3 tools/make_powerup_sprites.py assets/concept .` | Power-up pickups, icons and effects |
| `python3 tools/make_fx_sprites.py assets/concept .` | Smoke, kick-up, sparks, nitro, speed lines, fireworks |
| `python3 tools/make_ui_sprites.py assets/concept .` | The logo, title backdrop, stage postcards, car pictures |
| `python3 tools/make_icon.py assets/concept .` | The game icon (`icon.png`, `icon.ico`, `icon.icns`) |
| `python3 tools/make_drawn_props.py .` | Palm Coast's six hand-drawn props |
| `python3 tools/manifest.py .` | Just the manifest, after editing a world height or collide fraction |

How the slicing works:

- Each concept sheet is keyed on its magenta background; interior gaps (under axles, between
  spokes) are keyed when close to the key color or framed by dark parts, while pink and purple
  paint stays.
- Small detached bits (pebbles) join the object they sit in; parts that touch only at a seam (a
  sign on its pole) are joined. Sheets with several rows are read top to bottom; `None` skips an
  object.
- A tool exits on a wrong frame count rather than guess.
- Edge pixels are despilled so no pink halo is left; window glass the generator tinted magenta is
  recolored (`make_car_sprites.GLASS`).

## Audio

```bash
python3 tools/make_audio.py                 # every sound and the four radio stations
```

```bash
python3 tools/make_audio.py --only=crash    # one cue
```

All sound is synthesized: see [[Audio]].

## Looking at things

| Command | Does |
|---|---|
| `tools/car_angles.sh [--car=car_mesa]` | Poses every car in each steering frame on level road, gentle and steep uphills and downhills in the real race scene, and builds `build/car_angles/car_angles.html` to flag shots and write notes. Needs a display and PIL. |
| `godot --headless --path . -s res://tools/track_preview.gd -- --out=/tmp/plots [--stage=N]` | Plots every stage top-down and side-on to PNG, with sprites marked |
| `python3 tools/colorblind.py <png> --all` | A screenshot as seen with three color deficiencies, plus a sheet |

## Tests and screenshots

| Command | Does |
|---|---|
| `tools/test.sh [filter]` | Every Godot test, headless |
| `tools/shots.sh [--update]` | Screenshot regression against `tests/shots/` |
| `godot --headless --path . -s res://tests/golden.gd` | Regenerate golden traces (play changes only) |

See [[Testing]].

## Releases and the roadmap

| Command | Does |
|---|---|
| `tools/export.sh 0.2.0` | Windows, macOS, Web and Linux zips plus the update pack in `build/release/` (needs the Godot 4.7.2 export templates) |
| `python3 tools/changelog.py` | Pulls a version's section out of `CHANGELOG.md` for the release notes |
| `python3 tools/roadmap_sync.py [--fix-board --write-docs]` | Checks `docs/roadmap/` against the GitHub issues and project 4; moves closed issues to Done, ticks rows and rewrites the status table |

See [[Releases and Updates]] and [[Roadmap]].
