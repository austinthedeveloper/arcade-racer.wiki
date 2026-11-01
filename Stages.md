
A coast-to-coast run across an invented country. Each stage is point to point, with its own
palette, background, roadside props, local traffic and clock. They're listed in tour order in
[`scripts/track/stages/stages.gd`](https://github.com/austinthedeveloper/arcade-racer/blob/main/scripts/track/stages/stages.gd),
one class per stage.

| # | Stage | File | Mood | What's on the road |
|---|---|---|---|---|
| 1 | **Palm Coast Boulevard** | `palm_coast.gd` | Beach city, golden afternoon | Palm-lined boulevard, ocean on one side, boardwalk, lifeguard towers, a pier and ferris wheel. Gentle curves; the tutorial stage. |
| 2 | **Redrock Canyon** | `redrock.gd` | Desert mesas, hot noon | Open desert with long straights and big crests for air, a canyon run lined with rock pillars and arches, cactus, tumbleweeds, a diner stop. |
| 3 | **Neon Strip** | `neon.gd` | Night city, casino lights | Towers walling in the middle stretch, neon signs, a fountain plaza, a drive-through tunnel with building walls, heavier traffic (95 cars against 70) and a shorter draw distance. |
| 4 | **Timberline Pass** | `timberline.gd` | Alpine forest, snow at the top | Switchbacks through pines to a snowy summit, guardrails and chevrons on sharp bends, a covered bridge, a fire lookout, a waterfall, the lodge at the finish. Log trucks. |
| 5 | **Bayou Causeway** | `bayou.gd` | Swamp at dawn, mist | Long low causeways over still water between cypress islands, railing posts, pilings, thick fog that fades the road out sooner. Water splashes off the road. |
| 6 | **Harvest Valley** | `harvest.gd` | Farmland at sunset | Rolling hills, fenced pastures and wheat stubble, a farm stop (barn, silos, water tower), windmills, hay bales. Tractors and combines. |
| 7 | **Thunderhead Highway** | `thunder.gd` | Storm plains | Rain, a wet road sheen with less grip, lightning with thunder a beat later, a power line along the road, a truck stop and motel, a road-works chicane of cones and drums. |
| 8 | **Skyline Finale** | `skyline.gd` | Big metro harbor at dusk | Cable-stayed bridges, skyscrapers, double-deckers, trolleys and taxis, and a finish under fireworks. Always the last stage. |

## Palettes

| Stage | Sky | Ground | Road | Accent |
|---|---|---|---|---|
| Palm Coast Boulevard | Turquoise to warm gold | Bright green lawns, sand | Warm gray asphalt, white/red rumble | Coral pink, ocean teal |
| Redrock Canyon | Pale blue to hot white | Orange sand | Sun-bleached gray | Deep violet shadows |
| Neon Strip | Black to deep purple | Dark wet pavement | Near-black with reflections | Magenta, cyan, gold neon |
| Timberline Pass | Crisp blue | Dark pine green, snow white | Cool gray | Cabin red |
| Bayou Causeway | Peach dawn into mist | Olive water, moss | Weathered concrete | Pale mint fog |
| Harvest Valley | Orange sunset to lavender | Gold wheat, green rows | Dusty asphalt | Barn red |
| Thunderhead Highway | Bruised indigo, lightning white | Wet green-gray | Glossy dark | Electric yellow |
| Skyline Finale | Dusk purple to orange | City concrete | Bridge steel | Firework colors |

## What every stage has

- Curves, S-curves, hills, crests, dips and jump crests (`Track.jump()`).
- A road that changes width: Thunderhead's road works and the Timberline summit narrow to two
  lanes, and Palm Coast's town and Skyline's downtown open out into six-lane boulevards.
- Checkpoint gates, a start gantry, a finish line with a crowd.
- Road-spanning sprites to drive through: tunnels, bridges, arches, race gates. Off the road you
  crash into their legs.
- Race furniture and road signs (tire stacks, barrels, cones, barricades, delineators, inflatable
  arches).
- A background in three parallax layers (sky, far, near) that scroll at their own rates on curves
  and shift on hills.
- Ground kick-up by surface: dust, sand, snow, water or smoke.
- Up to five power-ups in fixed spots.
- A finish that runs into the next stage's colors and scenery; the results screen fades the sky
  over to it before you go on (stage flow).
- A mirrored version, flipped left for right, once you've won it (see [[Game Modes]]).
- Distant tall sprites drawn from smaller, smoothed copies on one pixel grid, so far-off palms
  and buildings don't shimmer (sprite LOD).

## Theme settings

Each stage class has `theme()` (colors, background, and optional keys) and `build()` (the road and
its sprites). Optional theme keys seen in the stages:

| Key | Does | Used by |
|---|---|---|
| `traffic` | Traffic car count (default 70) | Neon Strip (95) |
| `fog_density` | Fog thickness (default 4) | Bayou (9), Thunderhead (5.5) |
| `draw_distance` | Segments drawn (default 300) | Neon Strip (220) |
| `specials` | Local traffic vehicles | Most stages |
| `kickup` | Effect for grass and sand grounds | Per stage |
| `fireworks` | Fireworks at the finish | Skyline Finale |

To plot every stage top-down and side-on as PNGs, run `tools/track_preview.gd` (see [[Tools]]).
To add a stage, see [[Adding Content]].

## Planned

Road forks with a route choice, and bridges showing
water under the road edge, are stretch goals.
