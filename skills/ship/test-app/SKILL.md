---
name: test-app
description: Choose and run the cheapest reliable tests for a React Native story or bug, from pure logic to device-level flows. Use when adding behavior, fixing a defect, preparing a build, or when the user asks to make sure it works.
---

# Test a React Native app

Read the current test setup before adding tools. Select checks by what they prove:

| Level | Proves | Examples |
| --- | --- | --- |
| Unit | Domain rules, parsing, calculations, validation | Existing Jest/Vitest setup |
| Component | Rendering, user events, accessibility states | React Native Testing Library |
| Integration | Data/service wiring and navigation boundaries | Existing project test harness |
| E2E | Real user journeys on a native runtime | Current Maestro, Detox, or project-configured runner |
| Device/manual | Camera, push, biometrics, background, actual performance | Physical Android/iPhone or authorized cloud device |

Start with the cheapest level that covers the acceptance line. A bug fix should have a check that fails before the fix when feasible. Keep tests stable by querying accessible roles and labels, not implementation details. Mock external systems at their boundary, not the component’s own behavior.

Native module and permission behavior needs a development or production build. Expo Go cannot verify native modules it does not include. Use Android locally when available; for iOS without a Mac, use a cloud-built binary and physical iPhone/cloud device. Report untested platform paths honestly.

**Done when:** the selected checks pass and each acceptance line has evidence at an appropriate level.
