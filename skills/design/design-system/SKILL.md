---
name: design-system
description: Establish or repair a compact visual token system for a React Native app. Use when the user wants a brand, screens drift apart, themes are needed, or repeated visual values are inconsistent.
---

# Design system

Inspect current styling and `docs/DESIGN.md` before introducing tokens. Keep the system proportional to the app. Define tokens in the project’s existing theme mechanism, or create one small typed theme module if no system exists. The token set should encode this product’s visual direction, not a stock palette picked from a starter screen.

Document:

- color roles with light and dark values where both themes are supported;
- typography roles and scaling behavior;
- spacing, radius, border, elevation/shadow, and motion tokens;
- component states and when each token is used;
- accessibility contrast requirements and platform differences.
- product-specific visual anchor and the handful of details that make the app recognizable;
- values reserved for semantic meaning versus brand expression.

Use semantic role names such as `surface`, `textPrimary`, and `danger`, not names tied only to a hex value. Keep platform-specific values explicit. Define type by role, spacing as a small intentional scale, and motion by purpose. Avoid adding a token for a value used once. Migrate a screen or component group at a time and check screenshots for drift. See `design-kit` when the app needs custom reusable parts.

**Done when:** tokens are documented in `docs/DESIGN.md`, the changed UI uses them consistently, and screenshots have been reviewed for contrast and platform consistency.
