---
name: eas-build
description: Configure or create Expo Application Services builds for Expo and supported React Native projects. Use when the user needs a development build, iOS build without a Mac, preview distribution, store binary, or cloud build diagnosis.
---

# EAS Build

EAS Build is a cloud service. Before uploading a project or starting a build, explain what will be uploaded, check `.gitignore` and EAS ignore rules for secrets, and confirm the user is logged into the intended Expo account. Never include private signing keys or environment secrets in source.

## Prepare

1. Inspect the existing Expo/React Native project, package manager, app identifiers, app config, native folders, and current EAS configuration.
2. Confirm target (`development`, `preview`, or `production`), platform, install destination, and distribution audience.
3. For Expo projects, add `expo-dev-client` when a custom development client is needed. Use current EAS setup guidance; do not add it for a plain Expo Go prototype.
4. For React Native CLI projects, follow the current EAS bare-project setup and check native project compatibility. Keep existing `android/` and `ios/` ownership; do not silently migrate to CNG.
5. Configure unique Android application ID and iOS bundle identifier, runtime/version policy, and build profiles. Use EAS-managed credentials only after the user selects that route. Credentials and Apple/Google account actions belong to the user.
6. Run available local checks and inspect project upload contents before build submission.

## Build

Use `npx eas-cli@latest` or the project’s pinned EAS CLI invocation. Follow current docs for exact flags. Start one platform/profile build, inspect its logs and artifact, and verify installation on the intended device. EAS can compile iOS in cloud macOS workers, but the user still needs eligible Apple credentials for signed device/store builds. Builds may have plan limits or costs; check current pricing before starting paid usage.

Store submission and public release are separate actions. Prepare them with `app-store`; do not submit or release unless the user explicitly requested it.

**Done when:** the requested artifact is built, the profile and target are recorded, and device installation or the precise remaining credential/device step is reported.
