# Using a Wheel

Wheel-first controls are one of the game's design pillars: analog steering and pedals are
first-class, not an afterthought.

## Calibration

The game spots most wheels by name ("wheel", "racing", G29, G920, T300, TMX, Fanatec, Moza and
so on) and asks you to calibrate. Press **F2** (or **Options > Controls > CALIBRATE WHEEL**) and
follow the steps:

1. **Let go of everything.** It samples every axis for a second to record rest values.
2. **Turn the wheel fully left, then fully right.** The axis with the biggest swing is steering.
3. **Press the gas fully.** The axis that moved most from rest is the gas.
4. **Press the brake fully.** Same; if it's the gas axis going the other way, the pedals are
   combined on one axis.
5. **Press the button you want for nitro.**
6. A live test screen shows a bar for each value.

It works out which axis is which and handles pedals that rest at +1 and go to -1 (inverted),
pedals that go 0 to 1, and gas and brake combined on one axis. The profile is saved per device
(by joypad GUID) in `user://input_profiles.cfg`.

Until a wheel is calibrated, only its steering is used. Menus still work: the gas pedal or any
wheel button selects, so an uncalibrated wheel can get in.

## Wheel settings

**Options > Controls > WHEEL SETTINGS** shows each wheel's settings and the response curve they
make (WH-1):

| Setting | What it does |
|---|---|
| Range | The wheel's hardware rotation (often 900 degrees) |
| Steering lock | How much of that rotation is full lock in the game (default 360) |
| Deadzone | A small dead area around center |
| Linearity | The response curve: 1 is linear |

Steering on a wheel is direct: `steer = raw * (range / lock)`, clamped, with a small deadzone and
no smoothing or speed sensitivity. Pads get a deadzone, a response curve and speed-sensitive
smoothing instead.

## No force feedback yet

There's no force feedback yet (WH-3 on the [[Roadmap]]), so many wheels go limp with no
self-centering. Turn on your wheel software's **centering spring for games without force
feedback**: in Logitech G HUB or the Thrustmaster Control Panel, for example.

## Troubleshooting

- **F1** opens the input debug overlay: every connected device's name and GUID, every raw axis
  as a bar, buttons lit when pressed, and the resulting drive input. It makes every "my wheel
  doesn't work" report diagnosable; include a screenshot of it in a bug report.
- **Options scroll by themselves:** fixed in 0.2.0 (WH-10). A wheel or pedal set read as a pad
  took its up/down from axis 1, often a pedal resting at full travel.
- **macOS:** wheel support is patchier than on Windows. Some Xbox-branded wheels (G920/G923 Xbox
  editions) need vendor software and may not enumerate correctly.
- **Steam Input** can interfere with wheels; turn it off for the game if the wheel misbehaves.
- **Web build:** browsers expose wheels through the Gamepad API with their own axis mapping, so
  the web build is mainly for keyboard and pad. Calibration still runs; the profile lives in
  browser storage.

## Tested hardware

The developer's wheel is a Thrustmaster force-feedback wheel, Xbox edition, most likely the TMX
(900 degrees). It's the first known profile (WH-4) and the force-feedback test rig. A
compatibility table for other wheels comes with the Windows wheel pass (WH-5).
