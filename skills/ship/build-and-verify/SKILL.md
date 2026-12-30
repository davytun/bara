---
name: build-and-verify
description: Run the checks configured by a React Native project and inspect the changed app behavior. Use after implementation changes or when the user asks to build, run, screenshot, or verify a feature.
---

# Build and verify

Start by reading the package scripts, project framework, README, and relevant story. Never substitute a command from another framework. Use the existing package manager and run the narrowest useful checks, then the full configured suite when scope warrants it.

A change is ready when:

1. Type checking and linting pass if configured.
2. Relevant unit/component/integration checks pass.
3. The app builds or starts for the intended target.
4. The changed screen and main action are inspected on a real or emulated device when available.
5. Platform-specific gaps are listed. Android success does not prove iOS behavior.
6. The acceptance criteria and accessibility states have been checked.

Expo Go is not a substitute for testing a custom native module or store configuration. If a native dependency/configuration changed, create a fresh development build. Without a Mac, use EAS for the iOS artifact and a physical iPhone or cloud device for runtime inspection. Do not call visual inspection complete if no screenshot/device was available.

**Done when:** relevant checks and runtime inspection are recorded with exact target/platform and any remaining limitation.
