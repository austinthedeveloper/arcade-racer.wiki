# Art Direction

**One line:** a sun-soaked, saturated, optimistic arcade postcard, rendered as scaled sprites on a
pseudo-3D road. Full doc:
[`docs/03-art-direction.md`](https://github.com/austinthedeveloper/arcade-racer/blob/main/docs/03-art-direction.md).

## Visual pillars

1. **Postcard color.** Big skies, strong gradients, saturated hues. Each stage owns a dominant
   palette (Palm Coast turquoise and gold, Redrock orange and violet, Neon magenta and cyan on
   black).
2. **Readable at 200 mph.** Silhouettes first: props, traffic and the player car read instantly by
   shape and value, even when small.
3. **Chunky and confident.** Bold outlines or strong value separation, no muddy detail. Cars are
   slightly exaggerated: wide stance, big wheels, low roofs.
4. **Arcade attitude.** Chrome logos, italic type, lens flares, starbursts, "CHECKPOINT!" banners.
   Loud, fun, never gritty.

## Style: high-color pixel art at 640x360

Three styles were generated in round 1: **A** high-color pixel art, **B** hi-res pre-rendered
sprites, **C** painted sprites. Pixel art won. B and C read as modern illustration, and C loses
the pixel crunch that makes speed feel arcade. `ka02_gameplay_palm_A_v1.png` is the target style
frame, and `assets/prompts/00-style-guide.md` holds the STYLE-A block every prompt uses.

## Screen composition

```
+--------------------------------------------------------------+
| POS 3/8      TIME 42        [==progress=====>-----]   NITRO x3|  <- HUD top band
|        sky gradient + clouds                                 |
|   ___/\____/\___ far mountains / skyline (parallax)           |
|  ~~~~ mid hills / ocean (parallax)                           |
| ------------------- horizon ~40% from top ------------------ |
|      roadside sprites         road        roadside sprites   |
|                       /   [PLAYER]   \                       |
|                     /                  \          188 MPH   |  <- speedo bottom right
+--------------------------------------------------------------+
```

- Horizon about 40% from the top on flat road.
- Player car about a quarter of the screen width, centered, with a small bottom margin.
- HUD in the top band and bottom corners, never over the road center.

## Sprite specs

| Asset | Authored size (about) | Notes |
|---|---|---|
| Player car | 160 x 96 per frame | 7 steer x 3 pitch, plus crash and slide frames (planned) |
| Rival and traffic cars | 160 x 96 | Scaled down in game |
| Semi truck, bus | 200 x 180 | Rear and front views |
| Palm tree | 96 x 256 | Tall sprites sell speed |
| Billboard | 256 x 192 | Original fake brands only |
| Small props | 32 to 96 | Cones, signs, cactus |
| Background layers | 1280 to 2560 x 360 | Tile horizontally, three per stage |

Rules for every sprite: bottom-center pivot, transparent background, no baked ground shadows, lit
from the upper left by late-afternoon sun (stages can override: Neon uses emissive signs), a 4 to
5 color key ramp on car bodies for the planned palette-swap paint.

## Cars

Original designs only, with invented badges. Wide rear, big rear wheels, low greenhouse,
aggressive taillights. The rear view is what players stare at all race, so taillights and rear
silhouettes must be iconic and different per car. Every car needs a rear 3/4 hero view, a straight
rear view and a front view.

Image generators can't produce consistent steering frames, so production cars move to
**pre-rendering simple 3D models and cleaning up** (CP-1). Roadside props and backgrounds are
cleaned up straight from generated images.

## UI

- **Logo:** chrome and sunset-gradient italic lettering with speed lines.
- **Fonts:** a heavy italic display face for callouts; a clean pixel or geometric face for
  numbers. License-safe only.
- **HUD:** analog speedo with a digital readout, chunky position number, a clock that pulses red
  under ten seconds, nitro as flame icons, a thin progress bar with rival dots.
- **Menus:** stage select as postcards (a map of the country is planned, PR-8), car select with
  showroom pictures (a turntable is planned, CP-10).
- **Callouts:** GO!, CHECKPOINT!, TIME EXTENDED, NEAR MISS!, BIG AIR!, FINAL STRETCH, 1ST PLACE!
  on starbursts.

## FX

Sprite-based only: tire smoke, sparks, dust, splash, nitro flame, rain streaks, lightning (a
full-screen tint, behind the Flashing slider), confetti and fireworks, speed lines.

## Things to avoid

- Real car brands, logos, license plate formats or sponsors.
- Copying layouts, logos, tracks or characters from existing racing games.
- Muddy, desaturated palettes. Grit. Photorealism.
- Text baked into generated images (generators mangle it); add text in the engine.

Stage palettes are on [[Stages]]. The history of the concept rounds is on [[Design Decisions]].
