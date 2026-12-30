---
name: app-brief
description: Write a one-page product brief for a React Native app before implementation. Use when the user has an app idea, wants to replace an app, or has finished initial research or reference mapping.
---

# App brief

Create `docs/BRIEF.md` in the existing project. If the folder is empty, first agree on a short app name and parent folder. Keep the brief short enough to review in one sitting.

Include:

1. **Who and need:** intended users, situation, and problem.
2. **Core outcome:** the main action and visible result.
3. **First release:** three to five user-facing capabilities, plus what is out of scope.
4. **Platforms:** Android, iOS, or both; Expo or React Native CLI if known; local and cloud build limits.
5. **Data and services:** what is stored, where, account needs, network needs, and sensitive information.
6. **Risks:** permissions, background execution, native modules, policies, cost, or unknown requirements.
7. **Success check:** one observable result that shows the first version works.

Do not turn assumptions into promises. Mark unresolved decisions as questions. Keep the first version narrow enough to build and verify on the user's available devices.

**Done when:** `docs/BRIEF.md` states the user, core outcome, first-release scope, platform path, and success check.
