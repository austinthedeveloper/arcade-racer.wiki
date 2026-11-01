
Pick **OPTIONS** on the title screen or from the pause menu. Options are saved to
`user://settings.cfg` as soon as they change. The first row is a page bar: Left / Right flips the
page (on a wheel, the gas goes to the next page). BACK sits at the bottom of every page.

## Game

| Option | What it does |
|---|---|
| Auto gas | The car keeps the gas down, so you only steer. The brake still works (and lifts the gas while held). Made so a young player can race by steering alone. |
| Traffic | Light, normal or heavy (x0.5, x1, x1.4 cars). |
| Difficulty | Easy, normal or hard: how fast the rivals are and how hard the rubber band pulls. Sets the timer to match. |
| Timer | Relaxed (x1.35 on the start time and checkpoint bonuses), Arcade (as tuned) or Tight (x0.85). |
| Carry time | Grand Tour: time left at a finish carries into the next stage. |
| Power-ups | On or off: nitro cans, clocks, ram plates, ghosts and mystery hubcaps on the road. |
| Unlock everything | Every car and stage open now, without earning them. Progress is kept. |
| Reset options | Every option on every page back to its default. Wheel setups are kept. |
| Reset save data | Erases tour progress, best times and unlocks. Asks first: the row shows SURE?, select again to erase, anything else cancels. Wheel setups are kept. |

## Display

| Option | What it does |
|---|---|
| Fullscreen | Fill the screen, or play in a window. |
| Integer scaling | Scale by whole steps only, for even, sharp pixels. Leaves a border. |
| V-Sync | Wait for the display between frames: no tearing. |
| Scanlines | Dark lines over the picture, like an old arcade monitor. Off by default. |
| Speed units | MPH or KPH on the speedometer. |

## Audio

| Option | What it does |
|---|---|
| Music volume | 0 to 10; 0 mutes. |
| Sound FX volume | 0 to 10: engine, crash and menu sounds. |
| Radio station | The station races start on, or SHUFFLE (the default) for a different one each race. M changes it while you drive. See [[Audio]]. |

## Controls

| Option | What it does |
|---|---|
| Calibrate wheel | Set up a racing wheel and pedals (F2 also works). See [[Using a Wheel]]. |
| Wheel settings | Wheel range, steering lock, deadzone and linearity, for each wheel. |
| Remap buttons | Keys and buttons for nitro, pause and more, on each device. See [[Controls]]. |

## Accessibility

| Option | What it does |
|---|---|
| Screen shake | 0 to 10: camera shake and the nitro view stretch. 10 is the designed level and the most; 0 turns them off. |
| Flashing | 0 to 10: impact flashes, lightning and the blinking low-time clock. At 0 the clock is steady red. |
| Subtitles | The announcer's words at the top of the screen. On by default. |
| Steering assist | Keys and pad: at speed, a gentle pull to the middle of your lane. Off by default. |
| Braking assist | Brakes for you into corners you're taking too fast. Off by default. |
| Gears | Automatic (the default) or manual: you shift through five gears for about 3% more top speed. |

The HUD also has a colorblind-safe design (AC-4): position, timer state and power-up icons are
told apart by shape and brightness, not hue alone.

## Files

| File | Holds | Reset by |
|---|---|---|
| `user://settings.cfg` | These options | Reset options |
| `user://save.cfg` | Tour progress, unlocks, best times, points | Reset save data |
| `user://input_profiles.cfg` | Wheel calibration and button bindings, per device | Nothing in the game; delete the file |
| `user://ghosts/` | Time Attack ghosts | |

Each `.cfg` carries a `[meta] version` and older files are migrated when loaded. Godot's
`user://` folder is `~/Library/Application Support/Godot/app_userdata/Sundown Run` on macOS and
`%APPDATA%\Godot\app_userdata\Sundown Run` on Windows.
