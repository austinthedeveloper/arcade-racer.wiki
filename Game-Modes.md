
After the title screen comes the mode select: **Grand Tour**, **Single Race**, **Time Attack**,
**Free Drive** and **Options**. Then stage select (each stage's postcard pinned on a map of the country, the tour route drawn
between them, stages not reached yet dimmed) and car select
(showroom pictures, stats, and the radio station).

```
Pick mode -> pick car -> race stage -> results (place, time, bonuses, points) -> unlocks -> next stage
```

## Grand Tour

The main mode: the eight stages in order across the fictional country, with the same seven rivals
stage after stage.

- **Top three go through.** Finish outside the top three, or run out of time, and the stage went
  wrong.
- **One continue** per tour for a stage that went wrong. Restarting a stage partway through spends
  it too.
- **Standings:** points by place added up over the tour, plus your bonuses, shown on a standings
  screen after each stage and at the end.
- **Carry time** (an option): time left at a finish carries into the next stage.
- Finishing a tour started from the first stage unlocks the **Zenith X** and banks its points.

## Single Race

Any unlocked stage, any unlocked car, seven rivals and traffic, no standings. The results screen
offers the next stage, a retry, or back to the menus.

## Time Attack

Solo against the clock: no rivals, traffic optional. Your best run on each stage in each car is
recorded (distance, line and frame every tick, in `user://ghosts/`) and replayed as a translucent
ghost car next time. Ghosts are per stage and per car, since the cars differ a lot.

## Free Drive

No timer, no rivals, traffic optional. Good for learning a stage or testing wheel settings.

## Difficulty

Easy, Normal or Hard (**Options > Game**): the rivals' pace and how hard the rubber band pulls,
and the timer option's default.

## Unlocks

Four cars and the first stage are open from the start; the rest open as the Grand Tour goes. Locked
entries show what opens them. **Options > Game > UNLOCK EVERYTHING** opens it all at once for
testing or accessibility, without losing progress.

| Car | Opens when |
|---|---|
| Vega GT, Bruiser 440, Kestrel R, Solano Spyder | From the start |
| Dune Skipper | The tour reaches stage 2 |
| Mesa Rumbler | Stage 3 |
| Cyclone | Stage 4 |
| Phantom | Stage 5 |
| Halo EV | Stage 6 |
| Tempest LM | Stage 7 |
| Zenith X | Finishing a whole tour from stage 1 |
| Hauler | A secret: finish Palm Coast without touching traffic |

Stages open as the tour reaches them. **Mirror mode:** win a stage and you can race it flipped
left for right (curves, scenery and background) in Single Race, Time Attack and Free Drive: press
Up on stage select to switch. Paint colors by placing (CP-4) are planned and will hook into the
same rules (`scripts/core/unlocks.gd`).

## Save data

`user://save.cfg` holds the furthest stage reached, unlocks, best time and best placing per stage
and car, and total points. **Options > Game > RESET SAVE DATA** erases it (with a confirm) and
leaves options and wheel setups alone. Autodriven runs and dev-flag starts are never recorded.

## Planned

Split-screen two player is a stretch goal outside the current six months. Online play is out of
scope.
