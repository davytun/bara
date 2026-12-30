---
name: native-design
description: Make React Native screens feel coherent on Android and iOS while respecting each platform’s interaction and accessibility conventions. Use for any screen, navigation, dialog, sheet, form, list, or visual review.
---

# Native design

Use this skill for every new screen and any UI redesign. Read `docs/BRIEF.md`, `docs/DESIGN.md`, and the relevant story first. Follow the app’s own visual direction and use platform conventions where they help people understand and operate the interface. A screen should look like this product, not like a generic dashboard assembled from popular UI trends.

## Set visual direction before code

When `docs/DESIGN.md` is missing or vague, create it before implementing the screen. Record:

- the audience and the feeling the product should create;
- three specific visual adjectives, each supported by one example;
- a visual anchor tied to the product (a physical object, material, place, data shape, or editorial reference);
- type roles, palette roles, shape language, spacing rhythm, density, imagery, icon style, and motion;
- the screen’s information hierarchy and signature detail;
- existing brand assets and reference screenshots, with their source and dimensions;
- what the interface deliberately avoids and why.

Use this structure so the direction guides code rather than sitting as mood words:

```markdown
# Design direction
## Audience and product promise
## Desired feeling
## Visual anchor and references
## Visual rules
| Area | Decision | Reason | Example use |
| Type | ... | ... | ... |
| Color | ... | ... | ... |
| Shape and surfaces | ... | ... | ... |
| Icons and imagery | ... | ... | ... |
| Spacing and density | ... | ... | ... |
| Motion | ... | ... | ... |
## Screen composition
## Signature details
## Deliberate exclusions
## Platform differences
## Decision log
```

Make each choice earn its place. Do not reach for a centered hero, gradient background, glass effect, pill-shaped everything, giant headline, or repeated floating cards as a default. Use any of these only when the product direction gives it a clear job. Avoid stock AI imagery, decorative charts, meaningless badges, and invented data. Prefer real product content and one or two distinctive choices that can be repeated consistently.

If the user gave no visual references, infer a direction from the audience and product purpose. Present one coherent direction in the design file; ask the user only when competing directions would materially change the product’s identity.

## Compose the screen

Before writing components, describe the screen as zones from top to bottom. For each zone, name its content, visual weight, alignment, and relationship to the next zone. Identify the primary action and where it belongs. Make the content, typography, and spacing establish hierarchy before adding decoration. Specify what changes on small screens, large text, loading, empty, error, and populated states.

Use the project’s existing component system first. If none exists, choose an implementation with current React Native and Expo compatibility. Do not mix multiple UI libraries without a clear need. Keep app identity consistent while letting native navigation, back behavior, permissions, and system surfaces differ between Android and iOS.

Review every changed screen for:

1. **Hierarchy:** one clear primary action, readable grouping, content before decoration.
2. **Identity:** the screen uses the approved product typography, palette roles, imagery, icon style, and signature detail from `docs/DESIGN.md`.
3. **Craft:** alignment, edge rhythm, type scale, image crops, and repeated shapes are deliberate and consistent.
4. **Platform behavior:** Android system Back and edge-to-edge behavior; iOS safe areas, navigation expectations, and platform-specific controls where needed.
5. **State:** loading, empty, error, disabled, pressed, selected, and success views.
6. **Accessibility:** semantic roles, labels, state announcements, focus order, font scaling, contrast, target size, and reduced motion.
7. **Input:** keyboard resize/avoidance, scroll-to-field, validation timing, and autofill where relevant.
8. **Layout:** small and large screens, orientation if supported, safe-area insets, and long translated text.

Capture the running screen at a representative viewport and inspect the actual image. Compare the intended visual direction against the implementation: hierarchy, contrast, spacing, typography, image quality, and whether each decorative element has a purpose. Fix the largest visual mismatch, capture again, and inspect the final result. If runtime capture is unavailable, say so and don’t call the visual review complete. See [design-rules.md](design-rules.md) for the checklist.

**Done when:** `docs/DESIGN.md` gives the screen a product-specific visual direction, the screen has a screenshot-based review on an available device, accessibility and states are checked, and unsupported platform review is named precisely.
