---
name: app-store-readiness
description: "Audit iOS and Android apps for App Store and Google Play submission, investigate rejection messages, and prepare review evidence. Används vid appbutiker, App Review, nekad app, Play Console och lanseringsgranskning."
---

# App Store Readiness

Use before a first submission, app update, new market, significant feature change, or after a rejection. Use `web-to-mobile-app` for architecture and packaging, `mobile-native` for touch behavior, and `launch-checklist` for a general web release.

## Establish the review scope

1. Inventory each **store listing and distributable build**, including embedded web pages, remotely enabled features, SDKs and cross-app journeys. Record revision, build IDs, distribution countries, support levels, account type, intended age range and available console access.
2. Read current [Apple Review Guidelines](https://developer.apple.com/app-store/review/guidelines/), [Apple upcoming requirements](https://developer.apple.com/support/upcoming-requirements/) and [Google Play policies](https://play.google.com/about/developer-content-policy/). Check dated and territory-specific requirements again before upload. For a rejection, use the actual message, current policy, exact build, affected territory and review timestamp. Preserve evidence privately and redact credentials and user data.
3. Use [the rejection catalogue](references/rejection-catalogue.md) to cover the policy families below and take its linked technical and policy references into the relevant checks. Report what was verified with the console, source code, installed build or documentation. Source inspection alone does not establish runtime or console readiness.

## Identify the candidate and its store state

Match the signed archive to the store record before diagnosing a rejection or retrying an upload. Follow only the platform and features in scope.

| Store | Evidence to match |
| --- | --- |
| Apple | Compare the bundle ID, marketing version and archived `CFBundleVersion` to the processed build selected on that App Store version. Check the submission ID and included products when applicable. TestFlight acceptance alone establishes beta availability. |
| Google Play | Compare the signed bundle’s package and `versionCode` to the release on the intended track. Read Publishing overview for the change under review, its audience and rollout state. A build profile named “production” can still target internal testers. |

If there is no upload yet, identify the local candidate and record the pending console checks. For an existing submission, report the furthest state confirmed by the store and the time observed. Check the active submission before retrying a failed CI job. A previous attempt may already have reached the store.

## Review the build and service

- **Value and scope:** walk a representative user through the main experience. Explain its mobile value with concrete steps. Inspect links, embedded apps, previews and the whole rendered surface for low utility, unintentionally duplicated apps, hidden functionality and missing rights. For a container, assess Apple 4.7 and the full catalogue when applicable. Optional native polish alone cannot establish compliance with minimum functionality.
- **Connected apps and changing content:** record the actual catalogue and remotely enabled features exposed to the reviewer in the candidate build. Check each linked app's content, age rating, permissions, purchases and reviewer access. Trace shared entitlements and account deletion across the host and linked apps, including both web and store purchase sources. Compare reachable code and feature flags with the terms and store listing, especially when game items can be assigned a real-money value.
- **Completeness and access:** test fresh install and upgrade on supported iOS and Android devices, including tablet if supported. Exercise launch on intermittent internet, login, reset, logout, expired session, deep links, permissions denied, empty and error states. Give reviewers persistent demo access to all relevant roles, paid features, invite-only flows and seeded scenarios. Check the credentials away from internal networks, locale restrictions and personal MFA. Use console review fields. Keep demo accounts limited to test data and never add a production auth bypass.
- **Accounts and privacy:** inventory data end to end, including the website in the app, analytics, ads, maps, AI, crash reporting and SDKs. Compare observed collection with Apple App Privacy, Play Data safety, retention, privacy policy and prominent disclosure/consent where required. Verify in-app deletion initiation and applicable Play web request URL, including federated account scope, deletion of associated data and Sign in with Apple revocation where applicable. Review Apple 4.8 when a third-party/social login authenticates the primary account and check the listed exceptions. Review ATT, purpose strings, manifests, declared API reasons, SDK signatures and restricted Android permissions against the actual binary.
- **Health and offline data:** where the app stores workouts, body measurements, progress images or sensor readings, trace local queues and caches as well as server storage. Verify export, deletion, retention, synchronization and third-party sharing against the actual privacy declarations and permissions.
- **Commerce:** enumerate what every paid item unlocks, where consumption takes place, each entry to a checkout (including links, profile, help and embedded pages), and allowed payment methods by storefront. Digital PRO, passes and virtual items need a rule-by-rule decision. Store billing is the usual route where required. Reader, multiplatform, companion and alternative billing rules have distinct conditions. Confirm applicable program, entitlements, disclosures, reporting, terms and fees. Test prices, cancellation, restore, pending, expired, refund and revoked states as applicable. Grants belong on the server.
- **Content and audiences:** inventory user content, room names, profiles, chat, imported listings/images, game rules, ads, AI outputs and outbound links. Verify rights, age ratings, target audience, UGC enforcement/report/block and support policies, and age/region restrictions. Audit gambling, contests, alcohol, health, children, finance or other sensitive features separately. If a capability is incomplete, exclude it from the candidate's real release scope for all users or complete it before submission.
- **Upload and listing:** verify the signed release artifact, owner, stable identifiers, version/build numbers, minimum upload SDK and target SDK, entitlements, package format and console prerequisites. Audit truthful descriptions, real current screenshots, required public URLs, encryption/export answers, tax/business details where applicable, DSA declarations, pricing, product setup and age questionnaire. For Play use the pre-launch report and check App content. Use TestFlight and Play test tracks, and validate on real phones.

## Native shells around web clients

For a Capacitor, TWA or other WebView candidate, review the exact installed experience. A source build, browser preview, `cap sync`, debug artifact or mocked API response does not prove that the packaged app works or meets store requirements.

- Demonstrate the app's mobile value in the installed candidate, with the development server stopped. Test the main journey, external links opening outside any bridged WebView, offline/retry behavior and supported upgrades on the oldest declared device/OS where feasible. Report physical-device and emulator evidence separately; an emulator boot failure is an unverified check, not an app pass.
- Trace data from the actual WebView origin to the deployed HTTPS service. Check the real route's `OPTIONS` preflight and request, response origin/method headers, privacy disclosures, and reviewer access to the relevant environment. Label local fixtures and intercepted requests as such.
- Confirm redistribution and display rights for third-party listings, images, maps and other embedded data. Check attribution placement, tile-provider terms, caching and request-identification requirements, plus ownership of outbound URLs. Record the evidence source and any territory or retention limits.
- Preserve a pilot record with source revision; client and native artifact IDs/hashes; package/bundle ID and version; signature type; backend environment/revision and actual WebView origin; device/virtual status, OS and WebView version; journey and result; and unverified checks with their blocker and owner.

## Prepare a review packet

For each platform and store listing deliver:

- Lead with the decision per store (ready to submit, blocked, or missing evidence), the largest blocker and the next check. Include the matched build, observed store state, territories, devices and dated policy sources.
- A finding table with policy reference, severity (**blocks upload**, **blocks submission/review**, **distribution or enforcement risk**, **improvement**, or **unverified**), app path, observed evidence, owner and verification step. Identify which findings require device, service or console access.
- Safe reviewer instructions for login, demo roles, seeded state, restricted regions or hardware, purchases, deletion and reports. Supply rights or regional-program evidence when relevant. Include steps to experience the core value and a short video if the flow benefits from one. The candidate must expose the same disclosed functionality during review and normal use.
- Evidence of clean install, upgrade, auth/deletion, critical purchase paths, push/deep links, permissions and device smoke checks. For web clients, distinguish browser preview, client build, native compile, installed runtime and signed store candidate. Include device/OS/WebView and backend/origin details; list unverified console or device checks with their blocker and owner.

## Handle a rejection

Record whether it is an upload validation failure, review rejection, distribution restriction, removal or suspension. Diagnose and fix the cited issue across the entire affected surface. Check if a metadata-only fix can reuse the same build. Respond through the official channel with the policy, specific fix, build or metadata change and exact reproduction steps. Appeal an evidenced misclassification or request clarification on an ambiguous finding. Read the console's reason and current process before retrying. Do not hide features, rotate identity or repackage to evade enforcement. Submit or publish only within the user's authorized scope.
