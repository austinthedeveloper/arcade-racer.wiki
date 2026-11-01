# Sundown Run

*A sunset arcade racer: eight stages, one clock, no brakes worth mentioning.*

Sundown Run (working title) is an original sprite-based, pseudo-3D arcade road racer built in
Godot 4.7. Race the sun across a made-up country, from Palm Coast through neon cities, desert
mesas, storm plains and snowy summits. Beat the clock to each checkpoint, weave through traffic,
draft seven rivals and fire nitro on the straights. It plays with a keyboard, a gamepad or a
steering wheel with pedals.

**Latest release:** [v0.2.0](https://github.com/austinthedeveloper/arcade-racer/releases/latest)
(2026-11-01). Windows, macOS and Web; desktop builds update themselves from 0.2.0 on.

## Players

| Page | What's there |
|---|---|
| [[Getting Started]] | Download, first launch on Windows and macOS, running from source |
| [[Controls]] | Keyboard, gamepad and wheel bindings for racing and menus |
| [[Using a Wheel]] | Calibration, steering lock, centering spring, troubleshooting |
| [[Options]] | Every option page: game, display, audio, controls, accessibility |
| [[Game Modes]] | Grand Tour, Single Race, Time Attack, Free Drive, unlocks |
| [[Racing]] | Race rules, the driving model, rivals, traffic, power-ups, scoring |
| [[Cars]] | The twelve cars, their stats and traits |
| [[Stages]] | The eight stages of the tour |

## Developers

| Page | What's there |
|---|---|
| [[Development]] | Setting up, dev flags, working rules, branches |
| [[Architecture]] | The pseudo-3D renderer, track data, scenes, input system, saves |
| [[Testing]] | Test suites, end-to-end smoke, golden traces, screenshot regression, perf probe |
| [[Tools]] | Sprite pipeline, audio generator, track preview and other scripts |
| [[Adding Content]] | Templates for a new car, prop, traffic vehicle, span or stage |
| [[Art Direction]] | The pixel art style, sprite specs, palettes, UI and FX direction |
| [[Audio]] | Sound cues, swapping in a sound pack, the radio and the announcer |
| [[Releases and Updates]] | Cutting a release, the auto-updater, signing and store decisions |

## Project

| Page | What's there |
|---|---|
| [[Roadmap]] | November 2026 to April 2027, by month and by feature group |
| [[Known Bugs]] | Open bugs and the cleanup plan that fixed the rest |
| [[Design Decisions]] | Open questions, what was decided, and the concept art reviews |

## Where the source lives

This wiki is a readable tour of the project. The documents in the repository are the source of
truth and change with the code:

- [`README.md`](https://github.com/austinthedeveloper/arcade-racer/blob/main/README.md) and
  [`CHANGELOG.md`](https://github.com/austinthedeveloper/arcade-racer/blob/main/CHANGELOG.md)
- [`docs/`](https://github.com/austinthedeveloper/arcade-racer/tree/main/docs): game design,
  technical design, art direction, reviews, releases
- [`docs/roadmap/`](https://github.com/austinthedeveloper/arcade-racer/tree/main/docs/roadmap):
  the six-month feature list (IDs like RC-1), mirrored as
  [issues](https://github.com/austinthedeveloper/arcade-racer/issues) and the
  [project board](https://github.com/users/austinthedeveloper/projects/4)
- [`docs/templates/`](https://github.com/austinthedeveloper/arcade-racer/tree/main/docs/templates):
  how to add content

If a page here disagrees with those, the repository wins.
