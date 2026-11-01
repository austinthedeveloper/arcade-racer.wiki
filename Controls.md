
Sundown Run plays with a keyboard, a gamepad, or a steering wheel with pedals. Nitro, shift up
and down, horn, radio, pause and view can be rebound on every device: **Options > Controls >
REMAP BUTTONS** (conflicts are flagged). The rest are fixed.

## Racing

| Action | Keyboard | Gamepad | Wheel |
|---|---|---|---|
| Steer | Left / Right or A / D | Left stick or D-pad | Wheel |
| Gas | Up or W | Right trigger or A | Gas pedal |
| Brake | Down or S | Left trigger, B or X | Brake pedal |
| Nitro (3 per race; 4 in the Halo EV) | Space or Shift | RB | Button picked during calibration |
| Shift up / down (manual gears only) | E / Q | Y / LB | Bind the paddles in Remap |
| Horn | H | L3 | Bind in Remap |
| Change radio station | M | Bind in Remap | Bind in Remap |
| Pause menu (resume, restart, options, quit to title) | Esc or P | Start | |
| Restart the stage | R | Back | |
| Continue after a finish, retry after TIME UP | Enter | A | |
| Input debug overlay | F1 | | |
| Calibrate wheel | F2 | | |

**Power slide:** brake while steering at speed, then keep the steering on. The car slides round
tighter for a little speed; it ends when you straighten up.

Shifting only does something with **Gears** set to manual (Options > Accessibility). View (V, R3)
is bindable but does nothing yet: there's one camera.

## Menus

Menus move left and right only, so every device can drive them, wheels included:

| Menu action | Keyboard | Gamepad | Wheel |
|---|---|---|---|
| Choose | Left / Right or A / D | Left stick or D-pad | Turn the wheel |
| Select / start | Enter | A or Start | Gas pedal or any wheel button |
| Back | Esc or Backspace | B or Back | Brake pedal |

On the **Options** screen, keyboard and pad use Up / Down for the row and Left / Right for the
value (Enter / A also toggles or cycles it). A wheel has no up and down, so there you turn the
wheel to pick a row and press the gas to change it; the brake goes back.

In the **pause menu**: Up / Down and Enter, or Esc / Backspace to resume (D-pad, A and B or Start
on a pad; steer, gas and brake on a wheel).

## Plugging in mid-race

Unplugging the pad or wheel that's driving pauses the race and says so; plugging it back in
carries on with the same profile. Plugging a new device in mid-race pauses and offers it (WH-7).

## Remapping details

- Bindings are saved per device in `user://input_profiles.cfg` (the keyboard's under the
  `keyboard` section), so a reset of options or save data never loses them.
- A wheel's buttons differ by model, so only its nitro has a default (set during calibration).
- A binding that clashes with a fixed key (steering, gas, brake, R, Enter, Backspace, F1, F2) is
  flagged on the remap screen.
