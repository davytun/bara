# BARA: Build Any React Native App

Agent skills for planning, designing, building, testing, debugging, and shipping React Native apps with Expo or the React Native Community CLI. BARA is an independent adaptation inspired by the workflow and skill organization of [BAIA](https://github.com/daveebbelaar/baia), whose source is MIT licensed. It is not affiliated with BAIA, Expo, or Meta.

The default workflow is Expo with development builds. It works from Windows or Linux and can build iOS in Expo's cloud without a Mac. Expo Go is useful for prototypes; development builds are the normal choice once the app needs native packages, app configuration, or store-like testing. A React Native CLI project is also supported. For an iOS target without a Mac, use EAS Build or another macOS build service; local iOS simulator, Xcode, and native iOS debugging require macOS.

BARA includes a full UI workflow: product-specific visual direction in `docs/DESIGN.md`, screen composition before code, platform-aware UX, design tokens and component states, responsive layout, reference measurement, and rendered screenshot review. The `native-design` skill specifically guards against default AI-template aesthetics and requires screenshot evidence before a UI change is marked visually reviewed.

## Quick start

1. Install Node.js, Git, and an agent that supports skills. For local Android builds, also install Android Studio and a compatible JDK. For iOS on a Windows/Linux computer, use a physical iPhone with Expo Go or a development build, and build the iOS binary in the cloud.
2. Install BARA using one method in [Install](#install).
3. Open an empty project folder and describe one user action and the result you want.
4. Let `new-react-native-app` create either an Expo project or a React Native CLI project. BARA asks which path before scaffolding.
5. Build one vertical slice, run the matching checks, inspect it on a device, then continue through the backlog.

Example prompt:

> Use BARA to build a mobile app called [name] for [who]. The first thing a person should be able to do is [action], and they should see [result]. Ask about unclear details. Show me a short plan, the first screen, and how you will verify it before writing code.

## Choose a project path

| Path | Best fit | Local development | iOS without a Mac |
| --- | --- | --- | --- |
| Expo + development build (recommended) | New projects, fast iteration, native libraries supported by Expo config or modules | Metro and Android device/emulator; iPhone device for iOS | EAS Build creates a development, preview, or store binary in the cloud |
| Expo Go | Learning and prototypes with modules already included in Expo Go | QR code on a phone or supported emulator | Run JavaScript on a physical iPhone; no custom native module changes |
| React Native Community CLI | Existing bare projects or teams that need direct native project control | Android locally on Windows/Linux; both platforms locally on macOS | EAS Build or another macOS CI provider; local iOS compile/debug still needs macOS |

The agent checks the repository before choosing commands. It preserves the existing framework, package manager, navigation, and native project layout unless the user asks to change them. It does not use the deprecated “eject” terminology; Expo projects use config plugins and Continuous Native Generation, and may have generated `ios/` and `android/` folders when needed.

## Workflow

```text
idea -> research (optional) -> clone/reference audit (optional) -> app-brief
     -> user-stories -> new-react-native-app
     -> ux-design + native-design + design-system
     -> improve-loop (code, run, inspect, test, fix) -> repeat
     -> eas-build -> app-store
```

## Skills

| Stage | Skill | Purpose |
| --- | --- | --- |
| Start | [`bara`](skills/start/bara/SKILL.md) | Route the request to the next useful skill |
| Start | [`app-brief`](skills/start/app-brief/SKILL.md) | Turn an idea into a short product brief |
| Start | [`new-react-native-app`](skills/start/new-react-native-app/SKILL.md) | Scaffold Expo or React Native CLI with a verified first run |
| Plan | [`research`](skills/plan/research/SKILL.md) | Research users, competing apps, platform options, and constraints |
| Plan | [`clone`](skills/plan/clone/SKILL.md) | Map a reference app from user-provided access, screenshots, or public materials |
| Plan | [`user-stories`](skills/plan/user-stories/SKILL.md) | Create a prioritized backlog with checkable outcomes |
| Code | [`react-native`](skills/code/react-native/SKILL.md) | TypeScript, React Native, navigation, state, data, and project-aware coding |
| Code | [`native-integrations`](skills/code/native-integrations/SKILL.md) | Notifications, camera, location, files, background work, and native modules |
| Code | [`performance`](skills/code/performance/SKILL.md) | Measure and improve startup, rendering, lists, memory, and bundle size |
| Code | [`improve-architecture`](skills/code/improve-architecture/SKILL.md) | Refactor growing projects in behavior-preserving steps |
| Design | [`ux-design`](skills/design/ux-design/SKILL.md) | Flows, copy, states, accessibility, and interaction decisions |
| Design | [`native-design`](skills/design/native-design/SKILL.md) | Platform-aware Android and iOS interface patterns |
| Design | [`design-system`](skills/design/design-system/SKILL.md) | Design tokens and consistent app-wide visual rules |
| Design | [`layout-system`](skills/design/layout-system/SKILL.md) | Spacing, sizing, responsive layout, safe areas, and alignment |
| Design | [`design-kit`](skills/design/design-kit/SKILL.md) | Reusable custom components and a component gallery |
| Design | [`design-from-app`](skills/design/design-from-app/SKILL.md) | Measure user-provided reference screenshots and recreate the visual system |
| Design | [`app-icon`](skills/design/app-icon/SKILL.md) | Create and validate Android and iOS icon assets |
| Ship | [`build-and-verify`](skills/ship/build-and-verify/SKILL.md) | Run the project’s actual checks and inspect the changed screens |
| Ship | [`drive-device`](skills/ship/drive-device/SKILL.md) | Run the app on Android locally or iOS through a device/cloud workflow |
| Ship | [`test-app`](skills/ship/test-app/SKILL.md) | Choose unit, component, integration, E2E, and device checks |
| Ship | [`debug-app`](skills/ship/debug-app/SKILL.md) | Reproduce a failure, gather evidence, fix its cause, and keep a regression check |
| Ship | [`improve-loop`](skills/ship/improve-loop/SKILL.md) | Work through backlog stories one at a time |
| Ship | [`eas-build`](skills/ship/eas-build/SKILL.md) | Configure cloud builds, internal distribution, and store submission prep |
| Ship | [`app-store`](skills/ship/app-store/SKILL.md) | Prepare App Store and Google Play listings and release checklists |

## Install

### Codex

```bash
codex plugin marketplace add davytun/bara-react-native
codex plugin add bara@bara
```

### Claude Code

```text
/plugin marketplace add davytun/bara-react-native
/plugin install bara@bara
```

### Other agents with skills.sh support

```bash
npx skills@latest add davytun/bara-react-native -a <agent>
```

Replace `davytun/bara-react-native` after publishing your fork. You can also copy individual `skills/**/SKILL.md` directories into an agent’s supported skill location.

## Requirements and limits

- Node.js and one supported package manager already used by the project.
- Expo projects: Expo CLI comes from the project’s `expo` package; use `npx expo install` for compatible package versions.
- React Native CLI projects: use the project’s pinned React Native Community CLI, Android Studio/JDK for local Android, and Xcode/CocoaPods for local iOS on macOS.
- Cloud iOS builds require an Expo account and Apple signing credentials for installable device or store builds. EAS Build is a service with plan limits and possible charges; review current pricing before starting paid builds.
- Expo Go only contains a fixed native module set. For custom native packages, config changes, push credentials, or realistic release validation, use a development build.
- App Store release requires Apple Developer Program enrollment. Google Play release requires a Play Console account and current policy compliance.

## Sources and maintenance

Framework commands and platform limits change. Before a tool skill gives a version-sensitive command, check the current primary docs: [Expo](https://docs.expo.dev/), [React Native](https://reactnative.dev/docs/getting-started), [EAS Build](https://docs.expo.dev/build/introduction/), [Apple](https://developer.apple.com/app-store/), and [Google Play](https://support.google.com/googleplay/android-developer/).

## License

MIT. See [LICENSE](LICENSE). This adaptation retains the upstream BAIA attribution notice; BARA’s original material is not an official BAIA release.

