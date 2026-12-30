---
name: app-icon
description: Create and validate launcher icon assets for Android and iOS React Native apps. Use when the user asks for an app icon, a better icon, or store-ready branding assets.
---

# App icon

Check the app’s current Expo or native asset pipeline. Create a simple, recognizable original mark that remains legible at small sizes. Keep source artwork separate from generated platform outputs.

For Expo, set the supported icon and adaptive icon configuration in app config and follow current Expo asset requirements. For a React Native CLI project, use the project’s current Android resource and iOS asset catalog conventions. Do not assume iOS icon generation tools are available on Windows; use a cross-platform generator or prepare correctly sized assets for the platform pipeline.

Review light and dark device surfaces, rounded masks, adaptive icon foreground/background, transparency rules, and store sizes. Build the app after changing icons because Expo Go may not reflect the configured production icon. Verify the installed binary on a device.

**Done when:** the configured icon assets build successfully and the launcher icon is legible on each supported platform.
