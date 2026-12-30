# React Native architecture guide

Use the smallest structure that makes feature ownership and testing clear. One reasonable starting point is:

```text
src/
  app/          # app shell, providers, navigation entry
  features/     # user-facing capabilities, each owning UI and domain rules
  components/   # shared primitives used by multiple features
  services/     # network and platform adapters
  theme/        # tokens and theme access
```

Keep the generated app entry point and native project conventions intact. A feature may own its screens, components, types, and tests. Promote code to shared modules after more than one real consumer exists.

Separate pure domain rules from React rendering and platform I/O. Define interfaces at meaningful boundaries, not for every function. Navigation should express user journeys; persistence and API details should stay behind feature or service boundaries. Avoid global state when component or screen state is enough.

Before moving files, identify import aliases, Metro/Babel config, Jest transforms, native autolinking, deep links, and generated project behavior. Move one cohesive feature, run its relevant checks, inspect the diff, then continue.
