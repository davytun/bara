---
name: app-store
description: Prepare a React Native app for Apple App Store and Google Play review and release. Use when the user asks about store requirements, listing assets, privacy disclosures, a submission, or a store rejection.
argument-hint: "[platform and version]"
---

# App stores

First identify platform, app version, build profile, target audience, privacy behavior, and release goal. Check current official Apple and Google requirements before making a compliance claim.

Prepare a review packet in `docs/release/`:

- release checklist and tested device/platform matrix;
- app name, description, category, support and privacy URLs;
- original screenshots captured from the current build at required dimensions;
- privacy/data safety disclosures based on actual SDKs and app behavior;
- permission purpose strings and user-facing rationale;
- age/content rating answers;
- version/build numbers, signing status, export/compliance answers, and known limitations;
- review notes, test account instructions, and support contact if applicable.

Use EAS Build/Submit only after checking the user’s selected accounts, credentials, app record, and distribution audience. Do not create or submit a release, change live availability, or publish an update without explicit authorization. A cloud build passing does not prove policy compliance or device behavior.

If a review rejects the app, classify the reason, link the exact current guideline, reproduce or explain the issue, and prepare the smallest correction with a new check.

**Done when:** the chosen platform’s current checklist is complete, artifacts match the submitted binary, and any remaining account/review action is named.
