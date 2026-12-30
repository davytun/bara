---
name: improve-loop
description: Work through a React Native app backlog one story at a time, implementing and verifying each change. Use when the user says to keep going, complete a milestone, or make a reference-based app match its stories.
argument-hint: "[milestone]"
---

# Improve loop

Use the project’s `docs/STORIES.md` or an explicitly named backlog. Work one story at a time:

```text
pick story -> clarify acceptance -> UX pass -> implement -> checks -> inspect device -> update story -> report
```

Choose the highest-priority `todo` story in the requested milestone. If none is marked, ask or use the top unchecked story with the smallest dependency chain. Follow existing framework and package manager. After each story, update its status and evidence. Do not make unrelated changes. Stop at the requested milestone or when a dependency requires the user.

Use Android runtime checks where locally available. For iOS without macOS, use Expo Go only for compatible modules; otherwise request or create a cloud development build and arrange physical/cloud device inspection. Clearly mark unverified surfaces.

Commit only when the user asked for commits or the repo workflow requires them. At the end, list completed stories, checks, and remaining blockers.

**Done when:** every story in scope is complete or has a specific documented blocker and the backlog reflects the result.
