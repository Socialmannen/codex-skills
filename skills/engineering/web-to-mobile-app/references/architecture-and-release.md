# Shared web and mobile architecture

## Choose with measured requirements

List the core 2–5 user journeys and the limitations each hits on iOS Safari, Home Screen PWA, Android Chrome and an installed test app. Decide if store presence, authenticated push, system links, hardware integration, background execution or responsiveness changes the decision. Measure on a representative lower-end Android device and the oldest supported iPhone. Check the browser support and platform policy again at implementation.

| Requirement | Start here |
| --- | --- |
| People mainly arrive from search and share public links | Public SSR/web stays canonical. Use an installable PWA if repeat visits justify it. |
| Android listing and mature owned PWA | Compare TWA with Capacitor before adding an Android-only route you would have to support. |
| Both stores and repeat work with push or verified deep links | Pilot a bundled Capacitor client. Check the App Store utility and payment decisions early. |
| Low-latency complex graphics, long background work or hardware APIs the WebView cannot support | Prototype the specific native or cross-platform UI surface and reuse appropriate shared domain contracts. |
| Public info, internal admin, template or embedded utility | Preserve the web route by default. Assess a separate store slot only if it serves an independent user need. |

## Preflight the host and separate evidence stages

Check the environment before creating native projects or spending time on emulator boots. Record availability and versions per platform:

- iOS: macOS, Xcode and the required iOS SDK; simulator or physical iPhone; signing team and provisioning access for the intended build.
- Android: full JDK, Gradle and Android SDK/build tools; ADB; physical phone or emulator. Confirm the emulator can use hardware acceleration (for example, KVM on Linux). If it cannot, select physical-device testing or an accelerated CI runner. A software-emulated boot loop, watchdog termination or missing package manager leaves installation unverified; do not bypass boot checks or report a pass.
- Delivery: the actual HTTPS test environment, mobile API route and deployed revision; the environment owner; and whether deployment is in scope. A local server or fixture is useful for development but does not establish that the installed candidate can reach its intended backend.

Keep these stages distinct in notes, PRs and review evidence:

| Stage | Record | Does not prove |
| --- | --- | --- |
| Web/client build | Command, revision, configured `webDir`, `index.html`, and asset check | Capacitor sync or a native artifact |
| Capacitor sync | Target, command and copied/generated project state | Native compilation, signing or installation |
| Native artifact | iOS archive or Android APK/AAB, package ID, version, build command and signature type | Successful install or runtime behavior; a debug signature is not store signing |
| Installed app | Device or emulator, physical/virtual status, hardware acceleration, OS, WebView version, artifact and cold launch with the dev server stopped | App Review readiness or behavior on untested platforms |
| User journey | Backend environment/revision, actual WebView origin, API `OPTIONS` and request result, offline/retry behavior, data persistence and external URL handoff | Store submission or production access unless those were tested |

Do not treat a browser test as a WebView test. A browser or fixture can verify shared UI and domain behavior, while native origins, CORS, local asset loading, system-browser intents and platform lifecycle need an installed app. Label mocks and intercepts explicitly.

For an SSR or server-function backend, test the built production server or a deployed HTTPS test environment. Send `OPTIONS` and the real request from the exact origin reported by the packaged WebView; Capacitor origins vary with platform configuration. Confirm the route exists, the expected `Access-Control-Allow-Origin` and methods are returned, and the request reaches the intended handler. A dev server may answer preflight before the application route, and a successful browser request may use a different origin or cookie path. Do not solve this by broadly allowing origins or weakening credential checks.

## Set up an isolated iOS and Android test environment

Set up one predictable backend and two native test targets before testing a user journey. Keep test accounts, records, credentials, signing and deployment separate from production.

### Backend and app configuration

1. Prefer a dedicated staging deployment over a developer laptop for physical-device testing. Create a separate backend project/database, apply the same reviewed migrations as the target branch, seed synthetic or approved test data, and deploy the exact API contract the app uses. Use HTTPS, a stable staging hostname and environment-specific credentials. Confirm the staging owner and cleanup/refresh procedure.
2. Keep the staging app API base URL in a test-only build configuration or CI secret. Make the URL visible in safe diagnostics or build metadata. Check that release builds cannot accidentally select staging and test builds cannot reach production by default. Never commit service-role keys, signing keys or copied production `.env` files.
3. For local server work, start a separate local Supabase instance/project and load only the migrations and synthetic fixtures needed by the app. Do not link the CLI to the production project or reuse its credentials. Disable unneeded services and scheduled jobs where possible. Record exact startup, seed and shutdown commands; ensure reset removes only this local instance and its test data.
4. Verify the backend route from the packaged WebView origin before opening the native app: send `OPTIONS`, then the real request and validate status, CORS origin/methods, response schema, pagination and error behavior. Confirm the backend revision and fixture version. A successful response from a mock is useful for client development, but label it and do not count it as staging integration evidence.
5. Make the endpoint reachable from the test device. A device's `localhost` is not the developer computer. For local testing, use the platform's emulator host mapping (commonly `10.0.2.2` for Android Emulator), the iOS Simulator's host-reachable address where supported, or a LAN address from a trusted network. Physical-device testing should use HTTPS staging or an explicitly secured HTTPS development tunnel. Do not weaken ATS or Android cleartext rules in a release configuration; if a temporary exception is necessary for local debug, scope and remove it before release.

If staging access or hosting work belongs to the app owner, give them this concrete checklist rather than asking them to open a guessed router port:

1. Deploy the target branch/commit to a staging app service, not production.
2. Attach a separate database/backend, apply the branch's migrations and seed synthetic test records.
3. Configure the backend URL and server-only service credential in the hosting provider's secret settings; never send or commit the credential.
4. Give the app service a stable HTTPS hostname. Route HTTPS traffic to the app server's verified internal listening port (for example, SBS's local server used port `4320`). Keep database and admin ports private (SBS's local Supabase API used `55331`); port numbers are examples and must be checked against the actual deployment.
5. Provide the HTTPS base URL for the mobile build. If the workspace only has SSH access and no HTTP ingress, the owner must provide a staging host or approve a secured HTTPS tunnel; merely opening a local port does not expose a cloud workspace to a phone.

Ask for the public base URL and a test device/build target, not for database service keys. Before using the URL, verify it resolves to staging, the route returns the expected API contract, CORS allows only the configured app origins, and a production build cannot inherit the staging endpoint accidentally.

### iOS setup

- Use a Mac with a compatible Xcode version and the app's required iOS SDK. Install the project-pinned Node/package manager and dependencies, build the client assets, then run Capacitor sync for iOS.
- For Simulator, install the required simulator runtime and create a simulator on the oldest supported iOS version plus a current version. Build and launch from Xcode or the project's documented `xcodebuild` command. The simulator does not prove camera, push, signing or other physical-only behavior.
- For a physical iPhone, enable Developer Mode, trust the Mac and select a development team/provisioning profile. Install a development-signed build. Keep signing credentials in the team's secure store, never in the repo or app bundle.
- Record Xcode/iOS SDK, simulator or device model, iOS version, app build, backend environment and API URL when reporting results.

### Android setup

- Install the project-required JDK (including `javac`), Android SDK platform/build tools, Android Gradle Plugin-compatible Gradle, and ADB. Set Android SDK configuration per the repo; accept licenses and verify the Gradle wrapper before building.
- For an emulator, install a system image for the oldest supported Android version and a current version. Confirm hardware acceleration (KVM on Linux, the relevant host accelerator elsewhere) works and `adb devices -l` reports the emulator as online. A booted window with system-service errors is not a usable test device.
- For a physical phone, enable Developer Options and USB debugging, authorize the host and verify `adb devices -l`. Build and install the debug APK or the internal test artifact, then confirm a cold launch with the development server stopped.
- Record JDK, SDK/build tools, emulator image or device model, Android version, system WebView version, app build, backend environment and API URL.

### Shared journey and environment cleanup

Build and sync each platform from the same app revision and test against the same staging API. On each target, exercise clean install, cold launch without live reload, backend success, timeout/offline and retry, data persistence after force close, and external-link handoff. Validate the required feature on both a physical device and emulator when possible; distinguish observations by device type. Capture logs without tokens or personal data.

Keep separate results for client build, Capacitor sync, native compilation, installation, API integration and installed journey. If a platform cannot be built or installed, name the missing host/tool/device and leave that stage unverified. After local testing, stop the local stack and discard ephemeral credentials/fixtures. Before sharing a test build, confirm the endpoint, fixture content and app signing configuration point to the intended staging environment.

### PWA

- Ship a responsive HTTPS app with a stable manifest ID, deliberate scope/start URL, icons/maskable icon as appropriate and an install experience users can understand. If installing changes session or storage behavior, test it independently from a browser tab.
- Use a service worker only for intended behavior, for example static shell assets, safe offline fallback or Web Push. Invalidate assets and outdated app caches reliably. Keep private data and checkout out of generic caching. Test install, update, reload, logout, denied notifications and switching back to browser.
- iOS/iPadOS Web Push is supported for Home Screen web apps starting at 16.4 under WebKit's documented conditions, with permission requested on a user gesture. PWA install and notification support are distinct from native APNs. [WebKit](https://webkit.org/blog/13878/)

### Trusted Web Activity for Android

- Use the official TWA starter flow for the owned web origin and publish `/.well-known/assetlinks.json` for the package with the correct Play app-signing certificate fingerprint. Test the actual downloaded Play test build and verify behavior when navigation leaves the verified origin. A failed association can fall back to a visible browser Custom Tab.
- Keep PWA and website releases backward compatible, with an Android build only when package-level behavior requires it. Confirm Play policy, app access, package validation and payment rules apply to the experience served inside it. [Android TWA guide](https://developer.android.com/develop/ui/views/layout/webapps/guide-trusted-web-activities-version2)

### Capacitor for iOS and Android

1. Discover exact repo commands and installed plugin versions. Choose a Capacitor major version with compatible iOS deployment targets, Android toolchain, Node, Gradle and the required store upload SDKs. Pin toolchains and automate reproducible installs. Add the supported iOS and Android projects, own their signing and preserve their stable app IDs.
2. Provide an actual build output with `index.html` and assets in the configured `webDir`. With SSR, keep public routes, server functions, DB clients and secrets on the server. Create a client entry with shared routes/components and a deliberate API boundary. Check navigation fallback, base paths, asset URLs, hydration assumptions and client-only availability of SSR data. Resolve API URLs through typed app configuration. A deployed web loader with hashed server function IDs can drift away from an older app bundle. Keep an additive/versioned HTTPS contract or version supported clients explicitly before relying on such functions.
3. Use trusted, locally packaged content for the main WebView. Use Capacitor's development live reload only during development. Test cold launch on slow/no network with purposeful fallback. Use device-appropriate dialogs, edge-to-edge insets, Android hardware back, external system browser and Share Sheet. Add plugin capabilities narrowly.
4. Sync packaged assets after the actual build, open or archive the platform projects with the supported SDK, and validate both outputs. A debug/emulator build does not verify signing, entitlements, store billing, APNs production delivery or link association. [Capacitor configuration](https://capacitorjs.com/docs/config) · [Capacitor workflow](https://capacitorjs.com/docs/basics/workflow)

### Build and diagnose the first installed version

Use the project’s package runner with its locked Capacitor CLI. For a new shell, configure the owned app ID and the actual client output directory with `cap init`, then use `cap add ios` or `cap add android` for each missing target. Preserve existing native projects. Run the client build, verify `webDir/index.html` has a head and its referenced assets exist, then run `cap sync` for each target. Open the projects with `cap open ios` and `cap open android` or use the existing platform build jobs. Make lasting changes in the source or native project, outside generated asset copies. [Capacitor installation](https://capacitorjs.com/docs/getting-started) · [Capacitor workflow](https://capacitorjs.com/docs/basics/workflow)

| Installed behavior | What to check first |
| --- | --- |
| Blank screen or missing route | Inspect the packaged index, asset base and the initial WebView request with the dev server stopped. Test a direct link after killing the app. |
| Old screen after upgrading | Compare a known asset or version marker in the new bundle to the installed screen. Check stale service-worker caches and missing build/sync steps. Scope the website’s worker and install prompt to the web target unless the bundled client explicitly needs them. Repeat the upgrade with user data in place. |
| Browser works but installed login or API request fails | Inspect the actual origin, API host, redirect registration and credential handling on device. A development server on the workstation’s localhost is unreachable at the device’s localhost. |
| Native action unavailable on one OS | Check plugin support, compatible package versions, sync output, permissions and rebuilt native target. Exercise the web fallback and the denied-permission state. |

## Shared platform interfaces

| Surface | One shared contract | Platform work to keep small |
| --- | --- | --- |
| Login and session | Same identity, roles and server authorization. Explicit callbacks with verified destinations, state and nonce where applicable, short-lived one-use code exchange, token refresh/revocation. | Use the system browser OAuth flow with PKCE where supported. Test secure local credential storage and purge on logout/deletion. A local app origin does not inherit subdomain session cookies. Avoid relaxing cookie or CORS settings just to make a wrapper work. [RFC 8252](https://www.rfc-editor.org/rfc/rfc8252) |
| Deep links | One HTTPS route format for search, object details and invitations. Capabilities and authorization checked after link resolution, with web fallback if app not installed. | Associated Domains and `apple-app-site-association` on iOS, Android App Links and `assetlinks.json`. Check cold/warm start and signed builds. Handle invalid/expired links and auth resumption without loops. Restrict exact hosts/paths and never expose session tokens in URLs or logs. [Capacitor deep links](https://capacitorjs.com/docs/guides/deep-links) |
| Notifications | One product event, user preferences and a shared dispatch service. Track delivery registrations by user, app, platform and environment, with idempotent dispatch, opt-out and token invalidation. | Web Push for supported PWA, APNs and FCM registration for native builds as applicable. Verify permission denial, token refresh, foreground/background/terminated delivery, click route and logout cleanup. Keep personal details out of lock screen payloads by default. [Capacitor push](https://capacitorjs.com/docs/apis/push-notifications) |
| Payments and access | Same server entitlement model fed by verified web and required store purchases, with source, product, expiry and lifecycle events. | StoreKit and Google Play Billing where required, or an applicable storefront program. Verify server-side transaction/webhook data, idempotency, purchase recovery, cross-device grants and refunds. Align account association and store-specific renewal, management, restore and revocation. Route external payments only in permitted scopes. |
| Files, sharing and storage | Same content and access rules. System picker and share actions map to shared intent and explicit fallback. | Pick narrow permissions, keep sensitive cache and device keys scoped, and avoid sending private notes to analytics or error reports. Track permissions and privacy declarations per binary. |
| Web origins and embeds | Same canonical URLs, validated return destinations, origin and API allowlists. | Keep untrusted or externally owned content in the system browser or an explicitly isolated surface with no native bridges. Review an in-app mini app catalogue and each app exposed inside it. |

## Delivery and upkeep

- **Reuse configuration, not app identities.** Put optional native capabilities, bundle IDs, icons, app links, reviewer instructions and explicitly selected store regions in per-app config. Share only confirmed seams. Pilot one app before adding a portfolio-wide native SDK. Template changes should create reviewable updates; preserve app-owned overrides.
- **Keep deploy scopes predictable.** Web pages and additive server data changes can usually release independently. Bundled UI updates, native plugins, store policy implications, entitlements and permission changes need a new build or review as applicable. Test web/backend changes against the oldest supported installed build. Keep local shell/API behavior versioned and do not assume live code update tools are approved for every change.
- **Build affected targets.** Share dependency installs, lint, type and domain checks. Run macOS build/signing for iOS and Android build/signing on a compatible runner per affected app. Keep environment and credentials separate, enforce input IDs, build once per candidate, retain artifacts and mapping/symbol files, and promote that candidate through test and eligible release tracks. Keep store publication deliberate.
- **Define rollback correctly.** Halt staged rollout or pause release when available and fix forward for devices already updated. Keep web rollback and schema migration backward compatibility. Check operational restore separately for store purchases, notifications, sessions and privacy settings.
- **Budget the unavoidable work.** Track actual SDK and policy deadlines, plugin/security updates, store questionnaire and assets per listing, real device QA, store accounts and review response, and version-specific on-call visibility. Assign one owner of common components and one owner per app. Drop optional native bridges and infrequently used integrations when their maintenance exceeds value.

## Minimal device and review acceptance record

Record device, OS, web/app build, environment, state and outcome. Cover iOS and Android clean install plus upgrade, tour without account where supported, system login callback, sign out, account deletion, permissions denied/changed, native back, safe areas, font scaling and screen reader. Test foreground/background/force close, stale data and reconnect, verified deep links with/without installation, notifications and payments as applicable. Add a tablet test for declared support. Note emulator and physical-device observations separately.

For multiplayer or other shared realtime state, test two roles on separate devices through backgrounding and reconnect. Verify that retried commands are idempotent and that private state for one role never appears in another role's client, logs or notifications.

## Output for a portfolio decision

For each project record store value, integration effort, compliance risks, selected route, owner, reusable modules, ongoing releases and a concrete exit criterion. If the risk or maintenance is disproportionate, keep the PWA route and state what would justify a store app. Pass the release candidate to the app-store-readiness skill for policy and review.
