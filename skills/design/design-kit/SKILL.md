---
name: design-kit
description: Build reusable branded React Native components with documented tokens and states. Use when the user wants custom controls, repeated screens need a shared visual language, or a design-from-app pass has defined reference measurements.
---

# Design kit

Start with `docs/DESIGN.md` and build a compact set of app-owned components in the project’s established component location. Components must carry the product’s visual direction through type, spacing, shapes, imagery, and interaction details. Start with parts in the first milestone; do not build a large generic component catalog before screens need it.

For each part, document props, platform behavior, accessibility semantics, tokens, and states: default, pressed, disabled, loading, selected, error, and focus where applicable. Include a reason for custom styling and note where the platform uses a different form. Keep native controls when they already provide the needed behavior. Do not wrap every primitive or build a gallery that adds no review value.

Create a component showcase screen only when it makes states easy to inspect. Use realistic labels and content. Verify both supported platforms and font scaling. Capture the showcase and review alignment, density, state contrast, and whether all parts feel like one family. Call `design-system` for tokens and `native-design` for platform behavior.

**Done when:** the used components have clear props, accessible states, a documented reason for their visual treatment, and a screenshot review on the supported platform surfaces.
