# React Native patterns

These are defaults for new code, not a reason to rewrite a working project.

## Components

- Give components one clear job and explicit props.
- Keep render functions free of network, storage, and other side effects.
- Put effects next to the state they synchronize. Prefer event handlers for actions caused by a tap.
- Add `accessibilityRole`, `accessibilityLabel`, and state information when the visible text or control shape does not already convey it.
- Use `Pressable` with visible pressed, disabled, and focus states.

## Data

- Define API response and domain types at boundaries. Validate untrusted JSON when the risk justifies it.
- Handle cancellation, stale responses, retries, and offline behavior where the experience needs them.
- Persist only what the product needs. Use the project’s existing storage library and document migration behavior.
- Keep dates and time zones explicit in domain logic.

## Expo and CLI

- Expo: use the installed SDK’s supported APIs and package versions; use config plugins or Expo Modules for native integration.
- CLI: use the project’s native autolinking and platform setup; do not copy Expo-only APIs into a project that does not include Expo.
- Shared JS can still have platform-specific files such as `Thing.ios.tsx` and `Thing.android.tsx` when behavior differs.
- Check the installed React Native version before using a new API. Current docs may describe a version newer than the project.

## Commands

Discover scripts first with the package file and package manager. Common Expo commands include `npx expo start`, `npx expo lint`, and `npx tsc --noEmit` when configured. Common CLI commands depend on project scripts. Never invent a `test`, `lint`, or build script and claim it ran.
