---
name: drive-device
description: Run and inspect a React Native app on an Android emulator/device or an iPhone through the available physical-device or cloud-build path. Use when the user asks to try a flow or needs a permission, link, or device-only behavior checked.
---

# Drive a device

Identify the project and the device tools actually available. For Android on Windows/Linux, use Android Studio’s emulator or an attached device with the project’s normal development command. For Expo, start Metro with the project’s configured command and confirm the device can reach it.

For iOS on a computer without macOS:

- Expo Go can run compatible JavaScript on an iPhone.
- A custom development build can be created with EAS Build and installed on a registered physical iPhone.
- A cloud iOS simulator/device service can be used when configured and authorized.
- Do not invoke Xcode, `simctl`, or `expo run:ios` locally on Windows/Linux.

Use a device’s accessibility tree and screenshots when available. Test the user’s flow, permission grants/denials, Back, keyboard, relaunch, and relevant offline/background states. Do not interact with accounts or external services beyond the user’s authorization.

**Done when:** the requested flow is observed on a named device/runtime, or the exact missing device/build prerequisite is reported.
