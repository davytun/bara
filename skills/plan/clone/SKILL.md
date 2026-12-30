---
name: clone
description: Map a reference mobile app into screens, states, and user stories using material the user can access. Use when the user wants to recreate, replace, or study an app’s interface or behavior.
---

# Reference app map

Use only access the user provides or public reference material: their screenshots, a screen recording, their authorized device, public store screenshots, or a public web version. Do not fetch or bypass protected app data. Ask for screenshots or a recording if the app cannot be inspected directly.

Save user-provided material under `docs/screens/` only when appropriate and permitted. Create `docs/screens/INDEX.md` with screen name, entry point, visible controls, empty/loading/error/success states, navigation, and open questions. Record platform-specific differences and viewport dimensions. Describe behavior and measurements; do not copy protected artwork or text verbatim into a new product.

For each flow, identify the smallest testable user story and link it in `docs/STORIES.md` through `user-stories`. Rebuild the interaction and visual hierarchy with original assets unless the user has rights to the reference assets.

**Done when:** the screen index covers the requested flow and each uncertain behavior is labeled for user or device verification.
