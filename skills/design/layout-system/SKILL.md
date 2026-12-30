---
name: layout-system
description: Fix or establish responsive layout rules in a React Native interface. Use when screens look misaligned, cramped, inconsistent, or break with safe areas, text scaling, keyboard, or different device sizes.
---

# Layout system

Inspect the rendered screen and its existing token definitions. Read the intended composition in `docs/DESIGN.md`. Measure the issue at the relevant viewport rather than guessing. Fix the layout rule that causes the drift.

- Use a small spacing scale through the project’s tokens.
- Use a 4 dp base rhythm for layout values, with common steps such as 4, 8, 12, 16, 24, and 32 dp. Keep text metrics and platform control dimensions appropriate to the platform instead of forcing every measurement onto the grid.
- Start with a 16 dp outer content margin on phone screens, then adjust for the actual composition and safe-area needs. Keep repeated content edges aligned.
- Prefer flex constraints, content-driven height, and bounded widths over device-specific absolute positions.
- Account for safe areas, system bars, keyboard, and scroll containers.
- Check long labels, font scaling, small devices, tablets if supported, and both orientations if the app supports them.
- Keep repeated alignment and spacing in shared layout primitives only when more than one real screen needs them.
- Use absolute positioning only for overlays or anchored visual elements with a clear reason.
- Align content to a deliberate set of edges. Use consistent outer margins, content columns, and baselines; let different sections vary when hierarchy calls for it.
- Establish a spacing rhythm that separates groups more than related controls, then record reusable values as tokens.
- Use a content max width on wide screens and a responsive column layout where the product needs it. Avoid scaling every dimension directly from screen width.
- Make decorative surfaces follow the composition. Do not wrap each section in a separate card by habit.

After a change, capture the target screen at the original and one edge-case size. Compare alignment, spacing, hierarchy, clipping, overlap, unexpected scroll, and unreachable controls. Check a long label and larger text size when text is part of the screen. Record the viewport and device scale with each reference screenshot; compare in dp/pt after accounting for pixel density.

**Done when:** the layout works at the checked sizes, follows the screen composition, and has no clipping or inaccessible controls.
