# Design Decisions

What's been decided, what's still open, and how the art got here. Sources:
[`docs/04-open-questions.md`](https://github.com/austinthedeveloper/arcade-racer/blob/main/docs/04-open-questions.md),
the concept reviews (`docs/05` to `docs/08`) and the roadmap's open decisions.

## Open questions

| # | Question | Answer or default | Affects |
|---|---|---|---|
| 1 | Art style | **Decided: pixel art at 640x360** | Resolution, sprite sizes, every prompt |
| 2 | Renderer: classic pseudo-3D, or a 3D scene with billboards? | **Classic pseudo-3D** | The whole rendering and physics approach |
| 3 | Which wheel and pedals? | **Answered:** a Thrustmaster force-feedback wheel, Xbox edition, most likely the TMX (900 degrees). The first known profile and the FFB test rig. | First wheel profile, testing |
| 4 | Target platforms | **macOS and Windows** (Web too; Linux for testing only) | Wheel testing, force feedback |
| 5 | Setting | **A fictional country, coast to coast** | Stage list, map screen |
| 6 | Working title | **SUNDOWN RUN** (placeholder) | Logo |
| 7 | Car production | **Pre-render simple 3D models, then clean up** | Car pipeline |
| 8 | Is force feedback a must for 1.0? | **Nice to have** | The GDExtension |
| 9 | Split-screen two player? | **Stretch goal** | Renderer (two viewports) |
| 10 | Which image generator? | Unknown | Prompt syntax |
| 11 | Power-ups? | **Decided, built:** nitro can, clock, ram plate, ghost, mystery hubcap. Never weapons. On by default. | Race rules, HUD, art |
| 12 | Four more cars (Tempest, Dune Skipper, Halo, Cyclone)? | **Decided, built:** twelve cars | Roster, unlocks |

## Other decisions

| Date | Decision |
|---|---|
| 2026-10-30 | Pixel art; `ka02_gameplay_palm_A_v1.png` is the target style frame |
| 2026-10-30 | Production cars come from 3D renders: the generator can't hold a car steady across steering frames |
| 2026-11-01 | Sound, music and the announcer are all synthesized originals (`tools/make_audio.py`); a recorded file can still replace any cue |
| 2026-11-01 | No code signing yet; GitHub Releases only until itch.io is worth it (see [[Releases and Updates]]) |

## Still-open defaults in the roadmap

The roadmap docs list each group's open decisions with the default they assume until decided:

- **Racing:** a crashed rival respawns alongside like the player, so the field stays close. The
  slipstream meter stays visible.
- **Stages:** each stage keeps one weather. Three parallax layers everywhere. The roadworks chicane
  becomes a real narrowing once WS-7 lands.
- **Cars:** Blender for the models. Paint recolors the body only. Concept-sheet traffic stays as
  production.
- **Wheels:** the FFB extension builds for Linux but isn't tested there. Clutch pedals are ignored.
- **Modes:** the Grand Tour continue costs no points. Ghosts are per stage and car.
- **Options:** every option stays a list or slider (no text entry, for wheel-only players).
- **Engineering:** the sprite manifest is tool-written, not hand-edited. Screenshots compare by
  perceptual hash with a tolerance.

## Concept art history

All art starts as generated concept images in `assets/concept/`, from prompts in
`assets/prompts/` that share one style block (`00-style-guide.md`). Generated images are concept
and reference only; production sprites are keyed, cleaned up or redrawn.

### Round 1: style frames (2026-10-30, 9 images)

Key art and a mock gameplay screenshot of Palm Coast in three styles. **Pixel art won.** The Neon
night image was the best of the set (tunnel mouth, neon facades, wet road). The first Vega read
too much like a famous 80s Italian supercar and the Bruiser like a late-60s American pony car;
both went back for redesign.
([docs/05](https://github.com/austinthedeveloper/arcade-racer/blob/main/docs/05-concept-review-round1.md))

### Round 2: hero assets and breadth (140 images)

**Backgrounds, roadside props, traffic and FX are keepers,** close to production: all eight
stages' layers, roadside sets, generic traffic with stage specials, every FX. UI screens were kept
as layout reference only (their cars looked real). **Cars were the weak spot:** the Vega v2,
Hauler and Zenith read as original, but the Bruiser, Solano, Phantom, Kestrel and Mesa still
looked like real cars, the Skyline background resembled real landmarks, and every generated
steering sheet had seven near-identical frames. That's what moved production cars to the 3D
pipeline.
([docs/06](https://github.com/austinthedeveloper/arcade-racer/blob/main/docs/06-concept-review-round2.md))

### Round 4: more cars, traffic, level pieces, power-ups (75 images)

Prompts in [docs/07](https://github.com/austinthedeveloper/arcade-racer/blob/main/docs/07-art-prompts-round4.md):
rerolls for the five lookalike cars, four new cars, more traffic, drive-through pieces and the
power-up proposal. The review: **level pieces, traffic and power-ups are keepers,** the Skyline
reroll unblocked stage 8, and four of the five car redesigns read as original. The Cyclone (an
extra wheel, and too close to a real reverse trike) and the Skyline bridge pylon (legs standing in
the road) were rerolled in round 5. The combine harvester's famous green-and-yellow livery became
red, and the mystery crate (too close to a famous platform game's) became a spinning hubcap.
([docs/08](https://github.com/austinthedeveloper/arcade-racer/blob/main/docs/08-concept-review-round4.md))

### Round 5

The four reroll prompts: Cyclone v2, the Skyline pylon with H-shaped legs at the road edges, the
red combine and the hubcap icons. Imported under WS-10.

Next for the art is the 3D-to-sprite car pipeline (CP-1) and a final legal pass at production size
(CP-12). See [[Roadmap]].
