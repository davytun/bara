---
name: user-stories
description: Turn a brief, research, or reference map into a prioritized React Native backlog with checkable acceptance criteria. Use after app-brief or clone, or when the user asks what to build first.
---

# User stories

Read `docs/BRIEF.md`, `docs/research/`, and `docs/screens/INDEX.md` where present. Write or update `docs/STORIES.md`. Order stories by user value and dependency. Keep each story small enough to complete and verify in one focused change.

Use this format:

```markdown
### S-001 Save a task
Status: todo
Platforms: Android, iOS
As a person using the app, I can save a task so it remains after restart.

Acceptance:
- Given ..., when ..., then ...
- Given ..., when ..., then ...

Checks: [unit] [component] [device]
```

Use only relevant check tags. Include accessibility and failure states. Mark whether a check is local Android, physical iPhone, cloud build, or store sandbox. Never treat a cloud compilation as proof of correct UI behavior.

**Done when:** each first-milestone story has a clear outcome, platform scope, and a feasible way to verify it.
