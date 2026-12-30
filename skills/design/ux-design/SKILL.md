---
name: ux-design
description: Design or review one React Native feature’s flow, language, states, and accessibility before implementation. Use when adding a screen or action, changing navigation, or when the user asks for a UX review.
---

# UX design

Do this before implementing any story that adds a screen, action, or user-facing words. Read `docs/BRIEF.md`, the story, `docs/DESIGN.md`, and any reference screens. Write a `UX:` block under the story’s acceptance criteria. Create `docs/GLOSSARY.md` if product terms need a shared source.

## Name the things

List the important nouns and actions people see. Choose one plain name for each concept and keep it consistent in titles, buttons, menus, errors, and accessibility labels. Prefer the user’s language over internal model names. Use platform-standard labels for system actions where those are familiar.

```markdown
| Term | Means | Avoid using |
| --- | --- | --- |
| Session | One saved focus period | run, block, event |
| Finish | Save the current session | stop, close, done |
```

**Check:** every on-screen noun and action has one stable name.

## Map the flow

Write the main journey in one line, including each entry point, result, and way back:

```text
Today screen or empty state -> New session form -> Save -> session appears in history -> Undo
```

List alternate entry points such as tabs, toolbar actions, links, notifications, or widgets only when the project supports them. Remove unnecessary steps, set safe defaults, and make the outcome visible. Ensure Android Back and iOS back gestures behave naturally in the chosen navigation library.

**Check:** every entry has an exit and the successful action has a visible result.

## Choose the right surface

Use the lightest surface that fits the task: inline change for one value, a menu for a few choices, a navigation push for details, a sheet for one short task, a full-screen route for immersive or multi-step work, and a confirmation dialog for a destructive action. Follow the existing navigation library and platform conventions. Keep one modal at a time and place the action people use most where they can find it.

**Check:** the `UX:` block says where the task opens and why that surface fits.

## Design every state

For every affected screen, specify the applicable states:

- **Empty:** explain the purpose and show the first useful action.
- **Loading:** show it only when a wait is noticeable; preserve existing content where possible.
- **Error:** state what failed and the next useful action near the problem.
- **Offline or partial:** preserve useful local content and label what is unavailable.
- **Permission denied:** explain the feature impact and offer a route forward without repeatedly prompting.
- **Success:** show the result in context; offer Undo when a change can be reversed.
- **Long content:** wrap or provide a way to inspect the full value; avoid clipping.

Use real product language and realistic content. Placeholder copy, repeated filler cards, and emoji are not substitutes for a designed empty state or finished screen.

**Check:** each acceptance state has copy and behavior, not just a visual placeholder.

## Discoverability and accessibility

Visible controls should say what they do. Icon-only controls need accessible labels. Swipes and long presses may speed up an action, but the action needs a visible route too. Use React Native roles, labels, hints, state, and focus order deliberately. Support text scaling, contrast, keyboard and switch access where relevant, reduced motion, and touch targets. Don’t rely on color alone.

**Check:** a person using TalkBack or VoiceOver can identify each control, its state, and its result.

## Write the UX block

```markdown
UX:
- Flow: Today -> New Session -> Save -> session appears in History
- Surface: push, because the person reviews and edits this saved session
- States: empty-state action; inline save error; success row with Undo
- Words: "New Session", "Save", "Cancel", "Undo"
- Access: button labels, focus order after save, scalable text, no color-only status
```

Call `native-design` for visual and platform review and `test-app` for the smallest check that proves each acceptance line.

**Done when:** the story’s `UX:` block names the flow, surface, states, words, and accessible behavior before UI code changes.
