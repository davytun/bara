---
name: design-from-app
description: Recreate a reference app’s visual language in React Native from screenshots or recordings the user provides or can lawfully access. Use when the user names an app as a design reference or shares its screens.
argument-hint: "<app name or screenshot paths>"
---

# Design from a reference app

Use only public screenshots or material the user supplies or is authorized to inspect. Save reference files under `docs/screens/reference/` when permitted and record the source, viewport, scale, platform, and date in `docs/screens/INDEX.md`. Never remove attribution or copy the reference’s protected logo, illustrations, photography, text, or font files into the project.

## Read and measure the reference

1. Pick one representative screen with enough of the reference’s visual language to study. Add close-ups for a sheet, menu, or unusual control when needed.
2. Record the viewport, safe area, content bounds, outer margins, columns, spacing rhythm, type roles, palette roles, shapes, icon family, imagery/crop, density, and motion cues that can be observed.
3. Separate the reference’s identity from its product-specific content. Note which ideas are appropriate for the user’s app and which should remain distinct.
4. Mark guesses and evidence separately. Do not invent exact numbers from a compressed or cropped screenshot.

Add a reference section to `docs/DESIGN.md` with measured values and explain how the new product will reinterpret them. Keep a small decision log: reference observation -> product decision -> screens/components affected.

## Build and compare

Create original assets. Use the project’s own sample content and brand. Map measured relationships into `design-system` tokens and reusable components. Implement one representative screen first, then capture the running app at the same viewport and scale as the reference.

Compare the screenshots by region: page margins and columns, hierarchy, type, color, component geometry, icons, image crop, and small details. Fix one category at a time, starting with the largest visible difference. Compare actual screenshots rather than JSX or a written description. Then check a narrow viewport and larger text so the result stays responsive.

If there is no same-sized device available, compare a crop or normalized viewport and state what could not be measured. Never claim pixel-perfect similarity without aligned screenshots and measurements.

Call `design-system`, `design-kit`, and `layout-system` for implementation. Call `native-design` for the final screenshot and accessibility review.

**Done when:** `docs/DESIGN.md` records source evidence and product decisions, the representative screen has been compared with aligned screenshots, and the adapted design remains usable at an edge-case size.
