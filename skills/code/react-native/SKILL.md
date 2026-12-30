---
name: react-native
description: Implement and review React Native features in the project’s existing TypeScript and JavaScript architecture. Use when changing screens, navigation, state, data flow, components, or resolving React Native and Expo errors.
---

# React Native implementation

Inspect `package.json`, lockfile, entry points, navigation, state, styling, and tests before editing. Follow existing patterns. Read [patterns.md](patterns.md) for project-aware defaults and [architecture.md](architecture.md) before a broad refactor.

## Project rules

- Use the project’s language. Prefer TypeScript for a new project, with strictness consistent with its starter.
- Keep rendering components focused. Put domain rules in testable functions or feature modules.
- Model loading, empty, error, success, and offline states explicitly.
- Keep server data, local UI state, and persisted device data distinct. Pick a state library only when existing patterns or requirements justify it.
- Use stable keys, memoization only after evidence, and list virtualization for long lists.
- Respect safe areas, keyboard behavior, screen reader labels, touch targets, reduced motion, and font scaling.
- Keep secrets out of app bundles. Public client configuration is not secret.
- Use `npx expo install` for packages in an Expo project. Check native compatibility before adding a package. Expo Go cannot load arbitrary native modules; use a development build when required.
- Do not edit generated `ios/` or `android/` directories in a CNG project without understanding whether config plugins regenerate them. Keep user-owned native project changes in a bare project.

## Native and JS boundary

Before adding a dependency, inspect its current React Native support, platform support, Expo compatibility, New Architecture status, native setup, license, maintenance, and permissions. Record the selected build path. If native code or config changes, rebuild the development client; Fast Refresh cannot add native code to an already installed binary.

Call `native-integrations` for system capabilities, `ux-design` before a substantial new flow, `test-app` for a suitable test level, and `debug-app` when fixing a reproduced defect.

**Done when:** the feature follows project conventions, handles its visible states, and has an executable check tied to its acceptance criteria.
