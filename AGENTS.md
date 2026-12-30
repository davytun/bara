# BARA repository guidance

BARA is an independent React Native adaptation inspired by the MIT-licensed BAIA repository. It supports Expo and React Native Community CLI. Keep platform claims accurate for a Windows/Linux developer without a Mac.

## Layout

- Skills live at `skills/<stage>/<name>/SKILL.md`; stages are `start`, `plan`, `code`, `design`, and `ship`.
- Skill-specific references live beside `SKILL.md` and are linked with relative paths.
- `.claude-plugin/plugin.json` lists every skill path. Keep it in sync with the README table and `.claude-plugin/marketplace.json`.
- The `bara` skill is the router. Its path and skill names must match the repository.
- App-specific facts belong in project files and package scripts; never assume every React Native project has the same toolchain.

## Project path contract

- New projects ask whether to use Expo or React Native Community CLI. Expo is the recommended default, not a forced migration.
- Inspect `package.json`, lockfiles, app config, native directories, and scripts before choosing commands.
- Preserve the user’s package manager and existing architecture. Do not replace navigation, state, storage, or styling libraries without a concrete reason.
- Expo Go is for modules present in Expo Go. A development build is required for custom native modules or native configuration.
- A Windows/Linux computer can run Android locally. Local iOS builds, Simulator, Xcode, and iOS native debugging require macOS. Expo/EAS cloud builds can produce iOS builds without a local Mac; the user still needs eligible signing credentials and a way to install/test the build.
- EAS Build also supports configured React Native projects. Check current Expo docs before prescribing exact setup for a bare project.
- Never say “eject.” Describe config plugins, prebuild/CNG, or native project changes precisely.

## Writing skills

- Start each skill with valid YAML frontmatter containing `name` and a one-sentence `description` with explicit “Use when” triggers.
- Keep steps concrete and finish each skill with a checkable “Done when” condition.
- Use short sentences and active voice. Explain when a decision depends on the existing project.
- Prefer Expo and React Native primary documentation for commands that can change over time.
- Do not assume macOS, Xcode, CocoaPods, an iOS Simulator, or Apple tooling is available.
- Call another skill by its skill name and explain the handoff.

## Adding or changing a skill

Update the skill file, README skill table, plugin metadata, and router. Check that every relative reference resolves and every plugin skill path exists. Keep licensing and upstream attribution intact.
