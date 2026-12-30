# Native design review rules

## Product identity

- Read `docs/DESIGN.md` before making visual choices. If it does not exist, write the first direction before coding: audience, feeling, visual anchor, typography, palette, shape language, density, imagery, and motion.
- Keep one or two signature choices visible throughout the app. A signature might be editorial type, a specific illustration language, a distinctive data visualization, or a product-specific interaction. Do not add multiple unrelated accents to make a screen seem unique.
- Make a real content sample the visual center. Show realistic names, values, photos, labels, or useful empty-state copy. Remove placeholder filler before sign-off.
- Use visual effects only when they support the direction or communicate hierarchy. A gradient, translucent surface, big rounded card, or floating button needs a stated role in this screen.
- Avoid defaulting to familiar AI-generated patterns: gradient hero, oversized slogan, a row of pill chips, repeated rounded cards, emoji as icon system, arbitrary badges, and chart-shaped decoration. Replace each with a composition grounded in the actual task.
- Keep a visual decision log in `docs/DESIGN.md`: decision, reason, and the screens/components where it appears.

## Layout and platform behavior

- Respect safe-area insets and Android system bars. Do not hard-code a top offset based on one device.
- Use system Back and navigation stack semantics. Confirm whether a modal dismisses or asks before losing unsaved work.
- Keep interactive targets comfortably touchable; do not shrink a button to fit a dense layout.
- Let text scale. Avoid fixed heights around paragraphs or controls with variable labels.
- Provide visible focus and pressed states. For screen readers, expose the control’s purpose, role, state, and action result.
- Use color with another cue such as text, shape, or icon.
- Ask before destructive actions and state the consequence in the confirmation.
- Avoid motion that blocks task completion. Respect reduced-motion preferences.
- Test keyboard appearance, validation, and scroll position on a phone-sized viewport.
- Follow the current official guidance for [iOS](https://developer.apple.com/design/human-interface-guidelines/designing-for-ios) and [Android Material components](https://developer.android.com/design/ui/mobile/guides/components/material-overview). Keep shared app identity, but let navigation and native controls respond to the platform.

## Visual review

1. Capture the exact changed screen with realistic content at the same viewport before and after the change.
2. Check first glance: can a person identify what this screen is for and the next action?
3. Check hierarchy: do content, headings, secondary details, and controls have distinct visual weight?
4. Check craft: compare left edges, baselines, spacing rhythm, type sizes, icon weight, image crop, and surface contrast.
5. Check uniqueness: point to the detail tied to this product. If only color distinguishes it from a generic starter template, improve the composition.
6. Check responsive behavior: narrow viewport, large text, keyboard, and long/empty/error content.
7. Check Android and iOS separately where supported. Mark a platform unverified when no compatible device/runtime was available.

Do not approve a screen from JSX or a design description alone. The rendered screenshot is the evidence.

## Platform review notes

- React Native layout values use density-independent units. When measuring a screenshot, record pixel dimensions and device scale, then compare layout in dp/pt.
- On Android, inspect status/navigation bars, gesture navigation, edge-to-edge content, and system Back.
- On iOS, inspect safe areas, system navigation, keyboard, and swipe-back behavior on a physical device or cloud runtime.
- React Native accessibility semantics differ slightly by platform; verify with TalkBack and VoiceOver when a device is available. See the [React Native accessibility guide](https://reactnative.dev/docs/accessibility).
