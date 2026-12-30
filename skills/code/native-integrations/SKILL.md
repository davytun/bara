---
name: native-integrations
description: Add React Native access to phone capabilities such as notifications, camera, location, files, background work, sharing, deep links, and purchases. Use when a feature needs permissions, native configuration, a device API, or a module unavailable in the current runtime.
---

# Native integrations

First identify the project path and installed runtime. For each capability, check the current official Expo or React Native docs and the library’s primary documentation. Record Android and iOS behavior separately.

## Integration checklist

1. **Need:** state the user task and the least-privileged API that can satisfy it.
2. **Support:** check OS versions, Expo Go availability, development-build needs, New Architecture support, and Android/iOS parity.
3. **Setup:** install a version compatible with the project. For Expo use `npx expo install`. Add config plugins, manifest strings, entitlements, Gradle, or plist changes only when the verified library requires them.
4. **Permission:** explain why the permission is needed at the moment it helps. Handle denied, limited, revoked, and unavailable states.
5. **Lifecycle:** cover foreground/background, app restart, duplicate events, cancellation, and cleanup.
6. **Privacy:** minimize collected data, explain retention, and update privacy declarations and store disclosures when relevant.
7. **Build:** if native code or configuration changed, create a new development build. Expo Go cannot absorb custom native code at runtime.
8. **Verify:** run Android checks locally when available. For iOS without macOS, use EAS cloud builds and a physical iPhone; report any behavior that still needs on-device confirmation.

Do not promise reliable background execution on either platform without checking current OS behavior. Do not add credentials to source. Call `eas-build` when the required native binary must be built in the cloud.

**Done when:** permission and failure paths are implemented, a new native build is available when needed, and platform-specific verification is recorded.
