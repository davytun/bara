---
name: research
description: Research a product question for a React Native app before building it. Use when the user asks which features matter, compares apps or libraries, or needs current platform, policy, or service facts.
---

# Research

Frame one question and the decision it informs. Research primary sources first: current Expo and React Native docs for framework behavior, platform owners for store rules, and the project’s own docs for a library. Use public app listings and user-provided references for competitor behavior. Separate observed facts from inference and opinion.

Write a concise note under `docs/research/` with:

- question and date checked;
- findings and links to sources;
- Android/iOS differences;
- Expo Go, development build, or native CLI implications;
- cost, permission, account, and policy constraints;
- recommendation and remaining uncertainty.

Check whether a native dependency works in Expo Go, needs a development build, or requires direct native changes. Never recommend a package solely from its name or popularity. Call `app-brief` or `user-stories` with the decision-relevant findings.

**Done when:** the note answers the framed question with current sources and identifies what still needs validation on a device.
