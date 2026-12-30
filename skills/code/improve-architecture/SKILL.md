---
name: improve-architecture
description: Review and improve architecture in a growing React Native app while preserving behavior. Use at a milestone, before a broad feature, when modules are tangled, or when the user asks to refactor.
---

# Improve architecture

Inspect the current project and identify one concrete source of change friction: a feature spread across unrelated modules, repeated domain rules, oversized components, tangled platform conditionals, or unclear data ownership. Do not refactor for an abstract ideal.

Write a short proposal with the current problem, target boundary, files affected, migration steps, and checks. Ask the user to choose when the refactor changes public behavior or several architectures are reasonable. Then move one cohesive seam at a time.

Preserve platform-specific code and Expo/CLI build assumptions. Before moving files, inspect Metro/Babel aliases, Jest transforms, autolinking, deep links, and native build configuration. Run the existing targeted checks after each step, then compare the diff and user-facing behavior.

**Done when:** the chosen boundary is clearer, existing behavior is covered by passing checks, and project-specific build configuration still points to the intended files.
