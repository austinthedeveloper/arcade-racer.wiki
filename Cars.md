# Cars

Twelve original cars, all fictional: no real makes, badges or logos. They're defined in
[`scripts/car/cars.gd`](https://github.com/austinthedeveloper/arcade-racer/blob/main/scripts/car/cars.gd).
How each one opens is on [[Game Modes]].

| ID | Name | Archetype | Accel | Top speed | Handling | Character |
|---|---|---|---|---|---|---|
| `car_vega` | Vega GT | Low wedge supercar | 4 | 5 | 3 | The baseline: it drives on the base values |
| `car_bruiser` | Bruiser 440 | Muscle coupe | 5 | 4 | 2 | Top acceleration, weakest handling |
| `car_kestrel` | Kestrel R | Rally-bred hatch | 4 | 3 | 5 | Top handling, middling top speed |
| `car_sol` | Solano Spyder | Open-top roadster | 3 | 4 | 4 | Mid acceleration, good handling |
| `car_mesa` | Mesa Rumbler | Lifted 4x4 | 3 | 3 | 3 | No off-road slowdown |
| `car_phantom` | Phantom | Pursuit sedan | 4 | 5 | 3 | Same stats as the Vega |
| `car_tempest` | Tempest LM | Endurance prototype | 3 | 5 | 4 | Top speed and good handling, mid acceleration |
| `car_skipper` | Dune Skipper | Sand-rail buggy | 5 | 2 | 4 | Half the off-road slowdown, lowest top speed |
| `car_halo` | Halo EV | Electric | 5 | 4 | 3 | Four nitros, each 0.75 as long as usual |
| `car_cyclone` | Cyclone | Reverse trike | 4 | 3 | 5 | Top handling, like the Kestrel |
| `car_hauler` | Hauler | Delivery van (surprisingly fast) | 3 | 4 | 2 | Joke car with weak handling |
| `car_zenith` | Zenith X | Concept hypercar | 5 | 5 | 4 | Top acceleration and top speed |

## How the stats drive

Stats are 1 to 5 for the select screen. `Cars.tuning` turns them into multipliers on the Vega's
base values:

| Stat | Effect per point |
|---|---|
| Top speed | -4% per point under 5 |
| Acceleration | +10% per point over 4 (and -10% per point under) |
| Handling | +8% steering and -10% curve pull per point over 3 (the reverse under 3) |

Optional keys on a car change its traits: `offroad` (the off-road slowdown: none on the Mesa, half
on the Skipper), `nitros` and `nitro_time` (the Halo's four shorter charges).

## Sprites

Each car has seven steering frames, from hard left to hard right, cut from its concept steering
sheet by `tools/make_car_sprites.py`. The Vega also has uphill and downhill strips; the others
fake the hill pitch by stretching the level strip (`CarSprites.pitch_warp`). Rivals use the same
strips for now.

Planned on the [[Roadmap]]: a 3D-to-sprite pipeline (low-poly Blender models rendered at 7 steer
angles x 3 pitches, then pixel cleanup) starting with the Vega (CP-1, CP-2), crash and slide
frames with per-car brake-light and nitro anchors (CP-3), paint colors through a palette-swap
shader (CP-4), five-angle rival frames (CP-5) and a turntable on car select (CP-10).

To look at every car in every steering frame on level road and hills, run
`tools/car_angles.sh` (see [[Tools]]). To add a car, see [[Adding Content]].

## Design language

- **Original designs only.** Invent badges for fictional brands.
- Exaggerated proportions: wide rear, big rear wheels, low greenhouse, aggressive taillights.
- The rear view is what players stare at all race, so **taillights and rear silhouettes must be
  iconic** and different per car.
- Several early concepts read too much like real cars and were redesigned (see
  [[Design Decisions]]).
