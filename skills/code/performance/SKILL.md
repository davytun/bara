---
name: performance
description: Measure and improve React Native startup, responsiveness, list scrolling, memory, and bundle size. Use when a screen stutters, startup is slow, memory grows, a task blocks interaction, or the user asks to optimize.
---

# Performance

Measure the reported problem in a production-like build on a representative physical device when possible. Record device, OS, app build, scenario, and baseline. A development build can distort timing. For React Native, distinguish JavaScript thread work, native UI thread work, network wait, and rendering.

Work in this order:

1. Reproduce one scenario and take a baseline using React Native DevTools or the supported native profiler.
2. Find the costly render, calculation, asset, network request, or native operation from evidence.
3. Change one cause. Avoid reflexive memoization, premature worklets, or replacing a library with an unmeasured alternative.
4. Repeat the same measurement and check behavior and memory.
5. Record remaining limits and the device/build used.

For long lists, inspect virtualization, row complexity, stable keys, image sizing, and pagination. For startup, inspect initial bundle work, blocking requests, and expensive provider setup. For animation, keep frame-critical work on the appropriate native/UI path and measure it.

If local iOS profiling is unavailable, use Android profiling or a cloud/device service and describe the gap. Do not report iOS performance as measured from an Android run.

**Done when:** the original scenario is measurably better on the recorded setup and no acceptance behavior regressed.
