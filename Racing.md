
## Design pillars

1. **Speed you can feel.** Fast road stripes, sprites rushing past, shake on crests, wind and
   engine roar. Top speed should feel slightly dangerous.
2. **Easy to drive, hard to master.** No tuning menus, no realistic grip. Steering, gas, brake,
   nitro. Skill is lines through traffic, drafting and nitro timing.
3. **Spectacle over simulation.** Cars fly off crests, crashes are cartoon tumbles, the announcer
   yells. Nothing punishes you for more than a few seconds.
4. **Wheel-first, gamepad-friendly.** Analog steering and pedals are first-class.
5. **Postcard locations.** You can name a stage from one screenshot.

## Race rules

- **Field:** you and seven AI rivals, plus civilian traffic.
- **Rolling start:** the field rolls on the grid through the countdown (3, 2, 1, GO). Full throttle
  in a window around GO gives a short **launch** boost; too early bogs down.
- **Checkpoint clock:** each stage starts with time on the clock, and each checkpoint adds more.
  When it hits zero it's TIME UP (the Grand Tour gives you one continue). Under ten seconds the
  clock pulses red and ticks.
- **Finish:** your place gives points; bonuses add more. Past the line the world slows down, the
  car brakes itself, and confetti falls (fireworks on Skyline Finale).
- A stage takes about 2 to 3 minutes at a decent pace.

## Driving

Everything happens in "track space": distance along the road and offset from its center. There's
no tire model; it's tuned for feel.

| Element | Behavior |
|---|---|
| Acceleration | Strong low-end punch, tapering toward top speed. Car stats change the curve. |
| Top speed | Shown in MPH or KPH, about 180 to 220 mph, tuned for feel. |
| Steering | Sideways speed scales with speed. Wheels are direct 1:1; pads get speed-sensitive smoothing. |
| Curve pull | Curves push the car to the outside, more the faster you go. The main skill check. |
| Grip | Per surface: wet roads (Thunderhead), dirt, sand and snow each hold differently. |
| Off-road | Grass, sand and snow slow you and shake the camera. Never instant death. |
| Nitro | 3 charges a race (car dependent): about 3 s of extra top speed and acceleration, a flame, a wider view. |
| Drafting | Sit close behind a rival or a big vehicle to fill the slipstream meter, then get a short boost. |
| Air | Crest a hill fast and the car leaves the road; bigger crests, bigger jumps. |
| Collisions | Light contact with slower traffic is a bump and some speed lost. Hitting traffic or a roadside object head-on is a **big crash**: a tumble, and a respawn in the middle of the road about 2 s later at low speed. |
| Gears | Automatic by default. Manual (Options > Accessibility): shift through five gears yourself, each with a rev limiter, for about 3% more top speed; the engine and tach follow your gear. |
| Power slide | Brake while steering at speed to slide through a bend: a tighter turn for a little speed, squealing tires and smoke. Hold the steering to keep it going. |

## Rivals

Seven named rivals, each in one of the playable cars. They start on the grid, follow a racing line
from the curves, look a few segments ahead to avoid traffic and each other, and use nitro on the
straights. Each has a personality: **aggressive** (blocks your line), **clean**, or **erratic**
(late lane changes). They crash into traffic and respawn like you do.

**Rubber banding** is mild and capped: rivals ahead ease off a little and rivals behind get a
small boost, scaled by difficulty, never enough to look like cheating. Their randomness is seeded,
so an autodriven race plays the same every time. Your position (like 3/8) is on the HUD, with
rival dots on the progress bar.

## Traffic

Traffic drives in your direction, in lanes that follow the road's width: four on most roads, two
through narrowings, six on the widest boulevards. About 15% are big vehicles (semis, buses, RVs:
great for drafting, terrible to hit), about 10% are the stage's local vehicles, and the rest are
cars. Locals include Skyline's double-decker, trolley, news truck and taxi, Timberline's log truck
and street sweeper, and Harvest Valley's tractor and combine. The Traffic option sets light,
normal or heavy; Neon Strip is busier than the rest.

Oncoming traffic on undivided roads and turn-signal tells before a lane change are planned (RC-11).

## Power-ups

On by default (**Options > Game > POWER-UPS**). Each stage has up to five pickups in fixed spots,
the same every time. Never weapons.

| Pickup | Effect |
|---|---|
| Nitro can | One more nitro charge, up to the car's full count |
| Clock | +3 seconds |
| Ram plate | 5 s: traffic you hit is flung aside instead of crashing you |
| Ghost | 4 s: drive straight through traffic |
| Mystery hubcap | Turns into one of the others; more often a clock when the time is short |

The running ram plate or ghost shows on the HUD under the nitro.

## Scoring

| Place | 1st | 2nd | 3rd | 4th | 5th | 6th | 7th | 8th |
|---|---|---|---|---|---|---|---|---|
| Points | 20 | 15 | 12 | 10 | 8 | 6 | 4 | 2 |

Bonuses on top, each with a starburst callout and an announcer line:

| Bonus | Points | For |
|---|---|---|
| Near miss | 1 | Passing traffic close at speed |
| Air | 1 | Half a second off the ground |
| Big air | 2 | A full second off the ground |
| Draft | 1 | A slipstream boost |
| Clean section | 3 | No contact between two checkpoints |
| No crash | 5 | A whole race without a crash |

The results screen lists your place, time, each bonus, points and whether you set a best time.

## The HUD

Speedometer with a digital readout and tach, position numeral, checkpoint clock, nitro charges as
flame icons, the slipstream bar, a progress bar with rival dots, the power-up slot, a feed of
bonuses, and banners and subtitles at the top. Colorblind-safe: states differ by shape and
brightness, not only hue.
