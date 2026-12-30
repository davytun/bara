---
name: debug-app
description: Find the cause of a React Native bug using a repeatable reproduction, logs, and the project’s platform tools. Use when the app crashes, hangs, shows wrong data, a build fails, or behavior differs between Android and iOS.
---

# Debug a React Native app

Use the loop:

```text
reproduce -> capture evidence -> isolate one cause -> fix -> rerun failing check -> keep regression coverage
```

1. Record expected and actual behavior, platform, OS, app build, and exact steps.
2. Reproduce with the smallest deterministic flow. Note whether the failure is JS, native, network, lifecycle, or build-time.
3. Read Metro/React Native logs, Android Logcat, crash output, network traces, or cloud build logs as appropriate. Redact credentials and personal data.
4. Compare platform implementations and library compatibility before changing code.
5. Make one cause-focused fix, add or update a regression check, and run the relevant checks.
6. Retest the original flow on the affected platform. Do not claim iOS fixed from an Android-only reproduction.

When a required iOS runtime is unavailable, gather the evidence available (static review, cloud build logs, Android comparison) and state what a physical iPhone/cloud device still needs to confirm.

**Done when:** the reported issue no longer reproduces in the original scenario and a regression check remains.
