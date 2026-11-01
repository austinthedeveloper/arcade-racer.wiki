# Architecture

How a sprite-based pseudo-3D racer is built in Godot 4, with first-class wheel and pedal support.
The full write-up, including the as-built notes per feature, is
[`docs/02-technical-design.md`](https://github.com/austinthedeveloper/arcade-racer/blob/main/docs/02-technical-design.md).

## Engine settings

| Setting | Value | Why |
|---|---|---|
| Engine | Godot 4.7 | Current input stack, good 2D tooling |
| Language | GDScript | Fast iteration; hot paths can move to C# or a GDExtension if profiling says so |
| Renderer | Compatibility (OpenGL) | Pure 2D, widest hardware support, fine on macOS |
| Internal resolution | 640 x 360 | Integer-scales to 720p (x2), 1080p (x3), 1440p (x4), 4K (x6) |
| Stretch | `viewport`, aspect `keep`, integer scaling optional | Crisp pixels |
| Texture filter | Nearest | Pixel art |
| Game logic | 60 Hz fixed, in `_physics_process` | Repeatable runs, golden traces, ghosts |

## The road: classic pseudo-3D

The road doesn't use Godot's 3D engine. It uses the segment-projection technique of 80s and 90s
arcade road games, drawn with Godot's 2D API: scaled sprites, banded stripes, game logic in simple
track coordinates. (A 3D scene with billboards was considered; it looks "modern 2.5D", fights
pixel-perfect rendering and makes the arcade physics harder to tune.) Background reading: Lou's
Pseudo 3D Page and Jake Gordon's javascript-racer articles.

### Track data

A track is a long list of **segments**, each a 200-unit slice of road with a curve amount, a
height, a width, lanes, a surface, a color band, roadside sprites, the cars in it, and flags
(checkpoint, finish, jump...). Stages write intent through a builder, not thousands of segments:

```gdscript
b.straight(50)
b.curve(length=100, strength=CURVE_MEDIUM)   # eases in, holds, eases out
b.hill(length=60, height=HILL_HIGH)
b.s_curves()
b.checkpoint()
b.sprites_every(4, "palm_tall", side=BOTH, offset=1.4)
```

Each stage is a class under `scripts/track/stages/` with `theme()` (colors, background, fog,
traffic, kick-up, specials) and `build()` (the road and its sprites). `Stages` lists them in tour
order. See [[Stages]].

### Drawing a frame

`RoadRenderer` (`scripts/render/road_renderer.gd`):

1. Finds the segment under the camera and walks forward `draw_distance` segments (300 by
   default), accumulating curve offsets to bend the road.
2. Projects each segment with one scale factor (`Cfg.PROJ`, half the screen width) for both x and
   y, so sprites keep their aspect. The horizon sits at y = 151 (42%); the player car is drawn
   1500 units ahead of the camera, about 180 px wide.
3. **Painter's order:** a near-to-far pass projects segments and records how far up the screen
   nearer road already reaches; a far-to-near pass then draws each segment's road band, then its
   sprites and cars. Hills hide what's behind them with no per-sprite clipping.
4. Each segment's road is one `canvas_item_add_triangle_array` call. Past about 40 segments a
   segment is under a pixel tall, so runs of thin segments are drawn as one band.
5. Fog blends colors toward a fog color with distance.

### Background, spans and pitch

- **Parallax:** each stage's background is three layers (sky, far, near) scrolled by the
  accumulated curve at their own rates and shifted on hills (`scripts/render/background.gd`).
- **Spans:** tunnels, bridges, arches and race gates are sprites the road runs through. The game
  finds each one's opening near its bottom and sizes the span so the opening fits the road; off
  the road the car crashes into the legs. `Track.add_tunnel` repeats a ring for a tunnel or
  covered bridge, with darker road inside.
- **Hill pitch:** the camera never pitches, so the player car does. `PlayerCar.pitch` follows the
  road's slope over the car's length (or its flight path in the air), and `CarSprites` draws a
  nose-up or nose-down strip past |pitch| 0.4.
- **Jumps:** the car leaves the road when the road drops away faster than gravity pulls it down.

### FX layer

`FxLayer` (`scripts/render/fx_layer.gd`) sits between the road and the HUD: tire smoke, kick-up by
ground, sparks and impact stars, landing puffs, the nitro flame and shock burst, speed lines,
confetti and fireworks. Particles live in screen space in a fixed pool of 160, at most 12 start a
tick, and the layer has its own seeded random generator, so play and the golden traces never see
it. Weather (rain, wet sheen, lightning) is `scripts/render/weather.gd`.

## Scenes and nodes

`scenes/main.tscn` is the game (`scripts/core/game.gd`): title, mode select, options, stage
select, car select, then the race (`scenes/race.tscn`). `BootTree` (`scripts/core/boot_tree.gd`)
is the main loop; it loads a downloaded update pack before anything else.

| Autoload | Job |
|---|---|
| `InputRouter` | Device detection, profiles, the normalized `DriveInput` and `MenuInput` each tick |
| `Settings` | Options, saved to `user://settings.cfg` |
| `SaveData` | Progress, unlocks, best times, points in `user://save.cfg` |
| `Audio` | Music and SFX buses, music player, one-shot pool |

Inside the race (`scripts/race/race.gd`): the countdown, checkpoints, clock and finish; the
player car; rivals (`RivalCar` + `AIDriver`, `Rivals`); traffic spawned in a window around the
player from a pool; power-ups; scoring, drafting and the launch; the HUD; and `RaceAudio`, which
only reads the race each tick and turns changes into sound cues.

## Car simulation (track space)

```gdscript
# per physics tick
speed += accel_curve(speed / max_speed) * throttle * dt
speed -= brake_force * brake * dt
speed -= drag * speed * dt
x += steer * steer_rate(speed) * dt
x -= segment.curve * centrifugal * (speed / max_speed) * dt   # pushed outward in curves
if abs(x) > 1.0: speed = move_toward(speed, offroad_limit, offroad_decel * dt)
z += speed * dt
```

Collisions are a 1D overlap in the same or neighboring segment; closing speed decides a bump or a
big crash. Pickups and collisions check every segment the car entered in a tick, since at nitro
speed (250 units a tick) it crosses more than one. Tuning constants live in `scripts/core/cfg.gd`.

## Input

Every tick, gameplay reads one normalized struct whatever the device:

```gdscript
class_name DriveInput
var steer: float      # -1 (full left) .. 1 (full right)
var throttle: float   # 0 .. 1
var brake: float      # 0 .. 1
var nitro: bool
# plus shift, horn, radio, pause and the device kind
```

- Gamepads and wheels are both joypads to Godot. **Wheels usually have no standard mapping**:
  axis numbers, ranges and pedal direction vary by brand, model, OS and driver mode. So
  `InputRouter` reads every pad and wheel per device from raw axes through a **per-device
  profile** (`DeviceProfile`, saved by joypad GUID in `user://input_profiles.cfg`), not through
  the InputMap. That also stops wheel pedal axes leaking into trigger bindings. The keyboard uses
  InputMap actions registered in code.
- Normalization: `value = clamp(inverse_lerp(rest, full, raw), 0, 1)`, then deadzone and curve.
- Per device: wheels are direct with a tiny deadzone; sticks get a ~10% deadzone, a response curve
  and speed-sensitive reduction; keys ramp toward full lock over ~0.15 s.
- Menus read a `MenuInput` filled next to the `DriveInput` (axis with hysteresis and auto-repeat;
  confirm and back from any device).
- Auto gas and the assists are applied to the `DriveInput` (`Settings.drive_input`).

**Force feedback:** Godot's `start_joy_vibration` is rumble only, which wheels ignore. The plan
(WH-3, EQ-11) is a GDExtension over SDL's haptic API behind an `FFB` autoload (`set_spring`,
`pull`, `rumble`, `jolt`) that is a no-op where unsupported.

## Saves and versions

`save.cfg`, `settings.cfg` and `input_profiles.cfg` each carry `[meta] version` (`CfgVersion`). A
file without one is version 0. Loaders migrate one version at a time and read a newer file as far
as the keys they know. Fixtures for each version live in `tests/fixtures/`.

## Sprites and the manifest

Sprites are cut from concept art by the Python tools (see [[Tools]]). The tool specs hold each
sprite's world height, collide fraction and scale, and every tool rewrites
`assets/sprites/manifest.json`, which `SpriteLibrary` and `CarSprites` load. A sprite with collide
0 (tumbleweeds, cones) never crashes the car. Every sprite has a bottom-center pivot.

## Performance

Measured on an M1 Pro on Neon Strip (7 rivals, 95 traffic, FX, parallax) at 1920x1080: about
8 ms a frame, 4 ms of CPU. The levers: draw distance per stage, thin-run merging, FX caps. Atlas
batching wasn't needed: the cost is GDScript building draw commands, not texture switches. The
perf probe is on [[Testing]].
