# Interval timer

## Brief

A person runs repeatable work and rest intervals with a clear countdown and a simple preset editor.

## How it works

Choose a preset, start or pause the timer, and see the current interval and next interval. Store preset settings on device.

## Stories

- Start, pause, resume, and reset a preset.
- Show a clear transition between work and rest.
- Create and save a custom interval plan.
- Recover sensibly after the app is backgrounded or reopened.

## Gotchas

- JavaScript timers can pause or drift when backgrounded. Do not promise a precise background countdown without a native/background design and device validation.
- Notifications and audio require platform setup, permissions, and a development build when the selected module needs native code.
- Keep controls usable while the screen is moving or locked.

## Done when

Foreground timing and pause/resume behavior pass on the target device, and background limitations or supported alerts are clearly verified.
