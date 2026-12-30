# Focus timer

## Brief

A person starts a focus session, takes a break, and can review completed sessions without a distracting interface.

## How it works

Choose a focus duration, start/pause/stop, then show a completion state and recent history.

## Stories

- Start, pause, resume, and finish a focus session.
- Configure focus and break durations.
- Save completed sessions and show a short history.
- Handle backgrounding and relaunch consistently.

## Gotchas

- Background timers are subject to OS lifecycle limits; validate the chosen reminder strategy on physical devices.
- Do not claim to block other apps unless implementing and validating the platform APIs and entitlements required.
- Use clear confirmation before discarding an active session.

## Done when

The session state and history behave correctly through pause, background, and restart cases supported by the chosen runtime.
