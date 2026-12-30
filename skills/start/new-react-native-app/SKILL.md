---
name: new-react-native-app
description: Scaffold a new React Native app with Expo or React Native Community CLI and establish a verified run path. Use when the user starts a mobile app in an empty folder or explicitly asks to create a new React Native project.
---

# New React Native app

First ask which path they want if they have not chosen. Recommend Expo for a new app, especially when the developer does not have a Mac. Explain that React Native CLI remains supported and that local iOS builds require macOS. Choose a package manager that is installed and keep the selected lockfile.

## Scaffold

1. Check Node and package manager versions, current directory contents, and whether Git is configured. Never overwrite an existing project.
2. For Expo, use the current `create-expo-app` instructions and select a TypeScript starter. Prefer a simple starter that does not introduce a router or UI library the user did not request. Add `expo-dev-client` only when the app needs a development build.
3. For React Native Community CLI, follow the current official environment and project creation instructions. State clearly that Android can be built on Windows/Linux after Android Studio and JDK setup; local iOS needs macOS and Xcode.
4. Set a valid reverse-domain Android application ID and iOS bundle identifier. Ask for an organization prefix if needed; do not invent a real company identity.
5. Add a small initial structure only when it helps: `src/app`, `src/features`, `src/components`, `src/lib`, and `src/theme`. Keep the generated entry point expected by the chosen template.
6. Add only essential scripts and dependencies. Use `npx expo install` for Expo-aware native package versions. Do not add a large starter kit without a reason.
7. Create `docs/BRIEF.md` and a first story if the user supplied a product idea. Add a README with platform-specific run instructions and build limits.

## Verify first run

Run dependency installation with the selected package manager and use the generated project’s documented command. On Android, run on an available emulator or connected device. For Expo Go, confirm the physical device can reach Metro. If no device or emulator is available, report that limitation and leave a precise command the user can run.

For iOS without a Mac, do not run `npx expo run:ios` or claim a local simulator build. Set up EAS only when requested or when a development build is necessary, and call `eas-build`.

**Done when:** the starter is created without overwriting files, the project manager and platform path are documented, and the first screen runs or the exact blocked prerequisite is stated.
