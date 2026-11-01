
Every sound in the game is original, synthesized by `tools/make_audio.py`, so there is nothing to
license: additive engines with uneven cylinder firing, struck-metal and glass modes for crashes,
resonant-filtered noise for tires, wind and gravel, FM bells and filtered brass with a small room
reverb for chimes and fanfares. Mono 16-bit 44.1 kHz WAV; Godot compresses them on import. Full
reference:
[`assets/audio/README.md`](https://github.com/austinthedeveloper/arcade-racer/blob/main/assets/audio/README.md).

```bash
python3 tools/make_audio.py                 # every sound (prints each file's length and loudness)
```

```bash
python3 tools/make_audio.py --only=crash    # just one
```

## How it's wired

- `SoundBank` (`scripts/audio/sound_bank.gd`) maps **cue names** to files and their levels, and
  sets looping in code.
- The `Audio` autoload owns the `Music` and `SFX` buses (Master has a hard limiter), the music
  player and a pool of one-shot players. Whooshes play on `SFX Left` / `SFX Right`, panned buses
  that feed `SFX`.
- `RaceAudio` only reads the race each tick and turns changes into cues. The engine is two loops
  crossfaded and pitched by a simulated five-gear rev curve; skid, off-road, wind and slipstream
  are loops with levels from the car's state.

## Swapping in a sound pack

For each cue the game plays the first of `<folder>/<cue>.ogg`, `.wav`, `.mp3` that exists. To
replace a placeholder:

1. Drop the new file in the same folder with the cue's name, like `sfx/crash.ogg`. An `.ogg` wins
   over the generated `.wav`, so you can leave that in place.
2. Open the project in Godot once so it imports the file.
3. Adjust the cue's volume in `SoundBank.CUES` if it sits too loud or quiet.

Loops should be seamless. The engine loops are pitch-shifted (about 56 Hz `engine_low`, 112 Hz
`engine_high` at pitch 1.0), so a steady single-note recording works best.

## Cues

| Cue | Loops | When it plays |
|---|---|---|
| `engine_low` | yes | Always; low revs, pitch follows the gears, fades out at high revs |
| `engine_high` | yes | Fades in at high revs |
| `skid` | yes | Hard braking at speed, full lock at speed, a power slide, sliding after a crash |
| `rival` | yes | The nearest rival's engine, louder the closer it is |
| `offroad` | yes | Driving on dirt or grass, louder with speed |
| `wind` | yes | From about 15% speed to full at top speed; quieter in the air |
| `draft` | yes | Buffeting air in a slipstream |
| `horn` | yes | While the horn button is held |
| `nitro`, `crash`, `bump`, `land` | no | A nitro fires; a crash; nudging slower traffic; touching down |
| `whoosh` | no | Passing traffic or a rival close alongside, panned to its side |
| `draft_boost` | no | The slipstream boost kicks in |
| `pickup_nitro`, `pickup_clock`, `pickup_ram`, `pickup_ghost` | no | Each power-up |
| `beep`, `go` | no | Countdown 3, 2, 1, and GO |
| `tick` | no | Each second under 10 s left |
| `checkpoint`, `finish`, `crowd`, `time_up` | no | Checkpoint; finish line (with the crowd, mixed loud); clock out |
| `thunder` | no | A beat after a lightning flash (Thunderhead) |
| `radio_tune` | no | Changing station |

## The radio

Four original stations, each one 16-bar loop (an A and a B section) rendered at 32 kHz:

| Cue | Station | Style |
|---|---|---|
| `station_rock` | 98.3 THE CANYON | Rock, E minor, 144 bpm |
| `station_synthwave` | 104.7 NEON FM | Synthwave, A minor, 100 bpm |
| `station_funk` | 92.1 SOUL STOP | Funk, E, 104 bpm |
| `station_techno` | 107.9 PULSE | Techno, F minor, 128 bpm |

A race starts on the station picked in **Options > Audio** or on car select, or a random one on
SHUFFLE (the default), from the countdown until the finish. **M** (bindable on a pad or wheel)
changes station mid-race: the next one picks up at the same point in its loop, so the music never
drops out, and its name comes up over the road.

## The announcer

`scripts/audio/announcer.gd` holds the lines (`Announcer.LINES`): countdown, GO, checkpoints, near
misses, big air, the final stretch and your finish. `make_audio.py` reads them to make each
`vo_<id>` cue: not words but synthesized patter in the line's rhythm (formant-filtered syllables
through a stadium PA), the way a cartoon character talks. The words are in the subtitles, on by
default.

Lines play one at a time: the finish and time up jump the queue, and a near miss or big air whose
moment has passed (2 s) is dropped. The music ducks 9 dB under each line. A recorded
`sfx/vo_<id>.ogg` replaces a line; edit its words in `LINES` to match.

A power slide squeals on the `skid` loop, from 60% at low speed to full at top speed.
