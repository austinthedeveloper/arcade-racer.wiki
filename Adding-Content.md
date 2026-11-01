# Adding Content

Templates for adding a car, an element (roadside prop, traffic vehicle, road-spanning piece,
power-up art) or a whole stage without rework. Each has two halves: an image-generation template
for the art, and a Claude Code prompt that wires the art into the game.

| Adding | 1. Art template | 2. Claude prompt |
|---|---|---|
| Player car | [`assets/prompts/templates/car.md`](https://github.com/austinthedeveloper/arcade-racer/blob/main/assets/prompts/templates/car.md) | [`docs/templates/new-car.md`](https://github.com/austinthedeveloper/arcade-racer/blob/main/docs/templates/new-car.md) |
| Roadside props, traffic, spans, power-ups | [`assets/prompts/templates/element.md`](https://github.com/austinthedeveloper/arcade-racer/blob/main/assets/prompts/templates/element.md) | [`docs/templates/new-element.md`](https://github.com/austinthedeveloper/arcade-racer/blob/main/docs/templates/new-element.md) |
| Stage | [`assets/prompts/templates/stage.md`](https://github.com/austinthedeveloper/arcade-racer/blob/main/assets/prompts/templates/stage.md) | [`docs/templates/new-stage.md`](https://github.com/austinthedeveloper/arcade-racer/blob/main/docs/templates/new-stage.md) |

## The flow

1. **Fill the art template.** Replace the `{{placeholders}}`; leave the fixed STYLE-A and negative
   blocks alone (they match `assets/prompts/00-style-guide.md`).
2. **Generate.** Hero or composite first; give approved art to the generator as the reference image
   for the rest. Check each result against the template's layout rules (frame count and order,
   magenta background, gaps, camera angle): the slicing tools exit on a wrong count rather than
   guess.
3. **Drop the files in** `assets/concept/<cars|roadside|traffic|backgrounds|powerups>/` under the
   exact names the template gives (`_A_v1`, `_A_v2` for a reroll).
4. **Paste the Claude prompt** into Claude Code with the brackets filled (ids, names, stats, object
   lists). It edits the tool specs and game code, runs the sprite tools, extends the tests, handles
   the golden traces and screenshots, and commits on a `feature/CLD-...` branch for Austin to merge.

Keep a filled copy of each art prompt in `assets/prompts/` so rerolls start from what was
generated.

## What each kind touches

### A car

- `tools/make_car_sprites.py` (the steering sheet), `tools/make_ui_sprites.py` (the showroom
  picture).
- `Cars.LIST` in `scripts/car/cars.gd`: name, archetype, the 1 to 5 stats, the strip, and
  `offroad` / `nitros` / `nitro_time` if it has a trait. Before the Hauler and Zenith, which stay
  last.
- A rival driver in `RivalProfile.roster()`, and its unlock in `scripts/core/unlocks.gd`.
- Tests: the garage count, the unlocks table, the solid-sprite and no-magenta render checks.
- **Golden traces all change** (the rival pool is drawn from the roster); regenerate and say so.
- Look at car select, a race, and `tools/car_angles.sh --car=<id>`: same on-screen size as the
  others, steering frames the right way round, taillights visible, sits right on hills.

### Roadside props

- Add the sheet to `STAGES[<stage>]["sheets"]` in `tools/make_stage_sprites.py` with each
  object's name, world height and collide fraction. Names are global: check the manifest first.
- Place every sprite in the stage's `_decorate` (offsets in road half-widths, 1.05+ off the road).
  `test_every_loaded_sprite_is_placed` fails otherwise.
- Golden traces should stay unchanged; if one changes, a car is hitting the new prop.

### Traffic vehicles

- Append the sheet to `TRAFFIC` in `tools/make_car_sprites.py` (car or big width).
- Use them in a stage's `specials`, or in `Traffic.CARS` / `BIG` / `SPECIALS`.
- Golden traces change for every stage whose traffic mix changes.

### A road-spanning piece

- Add it to `SPANS` in `tools/make_span_sprites.py` (`fill`, `ceiling` for a tunnel ring,
  `banner` for gate text). The opening must reach the bottom row through the middle, or the span
  is dropped with a warning.
- Place it in the stage's `build()` before the road signs and race furniture.

### A stage

- Background layers, roadside sheets, a road-colors swatch and its span.
- `scripts/track/stages/<slug>.gd` modeled on `redrock.gd`: `theme()` (colors, clock,
  background, specials, kick-up...) and `build()` (more than 1000 segments, ending with
  `t.finish_stage(...)`, then decoration, span, signs, furniture, finish crowd).
- Insert it in `Stages` **before Skyline Finale**, which stays last (its fireworks, the tour
  finish and several tests assume it). Shrink the stage-select thumbnails to fit.
- A new golden scenario; every existing trace must stay unchanged. Set the stage's clock from
  the new trace: seconds from GO to each checkpoint and the finish, times 1.3.
- Add it to the palette table in `docs/03-art-direction.md`.

## What changes the golden traces

| Change | Traces |
|---|---|
| New car | All change (its rival driver joins the pool). Regenerate, say why. |
| Roadside props, span art, power-up art | Unchanged; a change means a car hits something new. |
| Traffic in a list or a stage's specials | Change for the stages whose traffic changes. |
| New stage | One new trace; existing ones unchanged. |

## Art rules to keep

From [[Art Direction]]: original designs only (no real makes, logos, plates or sponsors), no text
baked into generated images, magenta backgrounds for anything that gets keyed, one pixel grid.
