---
name: bara
description: Build React Native apps with Expo or React Native Community CLI. Use when the user is starting an app, asking what to do next, or wants the BARA workflow applied to an existing mobile project.
---

# Build any React Native app

Start by checking the current folder. If it is an app, inspect its package file, lockfile, Expo config, native directories, scripts, and existing documentation. Keep its framework and package manager. If it is empty, ask whether the user wants Expo or React Native Community CLI; recommend Expo for a new project when the user has no platform-specific constraint.

```text
idea -> research (optional) -> clone/reference map (optional) -> app-brief
     -> user-stories -> new-react-native-app
     -> ux-design + native-design + design-system
     -> build-and-verify / improve-loop -> repeat
     -> eas-build -> app-store
```

Call the Skill tool with `app-brief` for an idea, `research` for a consequential product question, `clone` for a reference app, `user-stories` for a backlog, and `new-react-native-app` to scaffold. For an existing project, route directly to `react-native`, `ux-design`, `build-and-verify`, `test-app`, or `debug-app` as the request needs.

## Platform choice

- Expo Go: use for quick prototypes when required native modules are already included.
- Expo development build: use for a real app needing custom native packages, app configuration, push notifications, or a release-like runtime. Build through EAS when there is no Mac.
- React Native Community CLI: keep for an existing bare app or when direct native project ownership is needed. Android can build locally on Windows/Linux. For iOS, use a Mac or a configured cloud macOS build service such as EAS Build.

Never claim a Windows/Linux machine can run Xcode or an iOS Simulator. A cloud build produces an artifact; it does not replace hands-on device testing. Ask the user to install the build on a physical device or use an authorized cloud device service when a device-only behavior needs proof.

**Done when:** the next skill matches the app’s current framework and the available devices/build service.
