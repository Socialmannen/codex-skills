---
name: web-to-mobile-app
description: "Choose and implement a low-maintenance route from a website to an installable PWA or iOS and Android app. Används vid gör hemsidan till en app, PWA, Capacitor, iOS och Android med delad kod."
---

# Web to Mobile App

Use to choose or build a mobile delivery architecture around an existing website. Use `app-store-readiness` for policy, rejection triage and submission evidence, and `mobile-native` for responsive and touch behavior.

## Start with the mobile job

1. Identify the real website, runtime, deploy pipeline, client/server boundaries, auth providers, payments, storage, notifications, offline needs, and how acquisition depends on store discovery. Verify which native capabilities need to work on each OS. Inspect project rules before modifying a shared template or generated files.
   For a portfolio, name the repo and owner of each cross-app contract, including identity, entitlements, payments, notifications, account deletion and consent. Check the existing web integration before designing a mobile replacement so current websites keep working.
2. Preserve one product UI and backend where practical. Compare the following routes and state the expected work per release, per SDK upgrade and per incident. If store presence is a requirement, treat a PWA as a pilot or fallback.

| Route | Pick when | Ongoing cost and limits |
| --- | --- | --- |
| Responsive web plus installable PWA | Home Screen, link sharing and browser APIs cover the job | One release. Test install, permissions, service worker lifetime and Web Push support per platform. No App Store or Play listing through the PWA alone. |
| Android Trusted Web Activity | Existing high-quality owned PWA needs Android distribution and minimal device integration | Same deployed web origin, one Android launcher project, signed Digital Asset Links, Play review, yearly tooling and storefront rules. Android only. |
| Capacitor on iOS and Android | Mobile stores or first-party native features matter and shared web UI is viable | One UI/backend, two small native projects, platform plugins, real device testing and store updates. Bundle a client entry with a local start and use a hosted backend. |
| Native or cross-platform native UI | A measured performance, hardware, background or UX requirement is unworkable in web view | Shared services and domain model still help. Budget for a separate mobile UI and release effort. |

Use [the architecture reference](references/architecture-and-release.md) for sizing, SSR, auth, native adapters, deployment and device checks. Validate rules for embedded web content and comparable app value before packaging duplicates.

## Preflight tools, devices and backend

Before native setup, check the actual host and each target: macOS/Xcode and required iOS SDK, full JDK/Gradle/Android SDK, signing access, CI, and a physical device or emulator. For emulators, verify hardware acceleration such as KVM; an emulator binary alone does not establish a usable test device. Plan a physical device or accelerated runner when unavailable, and record the affected target as blocked. If the OS or `system_server` fails before the app launches, capture it as an environment blocker, not an app pass.

Confirm the HTTPS test backend, deployed route/version and owner before choosing its app URL. Check CORS from the app's actual WebView origin against the built server; a Vite preview or browser fixture can hide a missing route or preflight handled by another layer. See [host preflight and staged evidence](references/architecture-and-release.md#preflight-the-host-and-separate-evidence-stages).

Set up the test environment before relying on device verification. Prefer an isolated, HTTPS staging backend and a separate app build configuration for shared iOS/Android testing. Keep a local backend for fast development, using a local Supabase project or synthetic fixtures with migrations and seed data; never point test setup at production credentials or data. Follow [the iOS and Android test environment setup](references/architecture-and-release.md#set-up-an-isolated-ios-and-android-test-environment), including the host-to-device network route and per-platform prerequisites.

When the user asks what they need to do, give a concrete setup checklist: staging URL, isolated database and synthetic fixture, server-side environment variables, and available Mac/iOS and Android device/tooling. Distinguish the app server's internal listening port from its public HTTPS URL. If the selected workspace has no HTTP ingress, say that a local port alone will not make the app reachable; ask for the HTTPS staging URL or identify the hosting action required. Never ask the user to send service-role or signing keys in chat.

## Prove the route on one journey

For a plan, name one journey, the devices and a pass condition. For a Capacitor implementation, use the existing product repo by default. Keep the web app, its mobile client entry and the iOS/Android projects together so one change can update a shared screen. Keep signing and releases independent per app. Consider a separate repo when ownership or access actually requires it.

Build and sync the client, compile native artifacts, and install and launch them on each target platform. These are separate evidence stages: `cap sync`, a debug APK, a browser session or a mock backend does not prove the installed flow. Cold-start with the development server stopped; complete the journey against the intended HTTPS backend; test external links leave the bridged WebView; and upgrade over a prior build when one exists. Record the device, OS/WebView version, backend environment and result for each stage. If a target cannot be installed, label it unverified and keep the blocker visible. Use the [Capacitor build steps and failure checks](references/architecture-and-release.md#capacitor-for-ios-and-android) when assets, routes or plugins differ after installation.

## Build a thin shared delivery layer

- Put feature logic, accessibility, localization, design tokens and query/state handling in the existing web code. Introduce a short platform interface for app links, sharing, push, permissions and any actual platform differences. Keep per-app manifest, URL schemes, associated domains, identifiers, icons, entitlement settings and store copy in explicit configuration.
- Keep SSR and server-only code on the server. Provide a locally bootable, client-rendered entry for the app with shared screens and a supported HTTPS API contract. Handle authentication, CORS, cookies and generated server-function compatibility explicitly. Do not run Vite SSR on a phone or assume a build output with no usable `index.html` can be Capacitor's `webDir`. Use Capacitor `server.url` for development live reload, per its docs.
- Use a system browser auth session for OAuth/OIDC with PKCE where supported, verified return links and short-lived scoped tokens. Handle cold start, already running, cancel, expiry, logout and coordinated account deletion. Keep refresh credentials in appropriate platform storage where needed. Validate domains and URL paths. Keep untrusted pages, checkout pages and other projects outside a bridged WebView unless specifically reviewed and justified.
- Inventory device APIs used by the web UI against each installed WebView. Where support differs, test a narrow native adapter on physical devices before including that feature in the store scope. Plan migration for account-scoped IndexedDB, offline queues and unsynced work when moving from a PWA or browser origin to a packaged app origin. Exercise account switching and recovery after an interrupted sync.
- Add only mobile integrations that solve a real user need. Register APNs/FCM if native push is needed and keep Web Push for supported PWA use. Route delivery from a shared backend and handle notification permissions, invalid tokens, duplicate sends and deep-link navigation. Use existing browser capabilities behind the same interface where possible.
- Make failure intentional: local boot with loading/error/retry, clear stale data timestamps, safe read-only cache for relevant data, and no misleading live state. Support accessibility, safe areas, orientation, keyboard, Android back, iOS gestures, target text scaling and reduced motion.

## Keep releases cheap

1. Reuse the project’s CI and pin toolchain inputs. Run shared checks once, sync/build binaries only for affected apps or shared native changes, produce an iOS archive and signed Android App Bundle with known identifiers, and publish internal test builds only when authorized.
2. Version the backend contract and keep it compatible with supported installed clients. Define which web/backend deployments need no binary, which bundled UI updates need a store release and which permission, plugin, entitlements or payment changes need review. Avoid production live reload and review-evasive remote behavior changes.
3. Document minimum supported builds, signed key ownership and recovery, release calendar, monitoring and rollback. Roll out incrementally where available, observe crashes/ANRs and login, billing or navigation regressions, halt rollout if necessary and ship compatible fixes. Web and backend can roll back independently when their contract permits. Already installed binaries need a forward fix.
4. Deliver a per-app decision, rollout sequence, expected maintenance, test matrix and evidence with remaining gaps. For a portfolio, pilot on one app with meaningful mobile usage. Extract shared tooling when a second app needs the same working integration.
