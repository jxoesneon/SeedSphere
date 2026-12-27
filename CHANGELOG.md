# Changelog

All notable changes to this project will be documented in this file.

## [2.3.27] - 2026-12-26 (Stremio Configuration Fix & Security Patch Release)

### Bug Fixes

- **Stremio Addon Configuration (#63, #199)**:
  - Added `GET /configure` redirect to `/configure.html` (preserving query parameters) in `router/bin/server.dart` and `router/lib/addon_service.dart`, plus `/u/<userId>/configure` and variant `/configure` routes in `AddonService`.
  - Respected `x-forwarded-proto` and `host` headers in `_userManifestHandler` and used root `/configure` for the public manifest.
  - Added `GET /configure` and `GET /:config/configure` redirects to the router configuration portal in `bridge/src/index.ts`.
- **Router CI Compatibility**: Resolved Dart 3.14 formatting and analyzer issues in `router/lib/auth_service.dart` and `router/test/p2p_node_test.mocks.dart`.

### Security & Dependencies

- **Bridge (`/bridge`)**: Updated `hono` (`4.13.16`, #177), `undici` (`8.14.1`, #186), `source-map-js` (`1.3.0`, #188), and `vite` (`8.4.4`, #190).
- **Legacy (`/legacy`)**: Updated `nodemailer` (`10.1.4`, #172), `body-parser` (`2.4.0`, #175), `follow-redirects` (`1.16.3`, #178), `source-map-js` (`1.3.0`, #185), `ip-address` (`10.7.7`, #187), and `vite` (`8.4.4`, #189).
- **CI Workflows**: Updated GitHub Actions group (`dart-lang/setup-dart` `1.8.2` et al., #182).
- **Version Alignment**: Synchronized all subprojects (`router`, `gardener`, `seedsphere_core`, `bridge`, `legacy`) to `2.3.27`.

## [2.3.0] - 2026-03-16 (Zero-Vulnerability Milestone)

### Security & Dependencies (v2.3.0)

- **Zero-Vulnerability Milestone**: Eliminated all 11 remaining security alerts reported by GitHub.
- **Root Infrastructure**: Updated `firebase-tools` to v15+ to resolve high-severity vulnerabilities in `tar` and `path-to-regexp`.
- **Legacy Components**:
  - Patched `csurf` dependency `cookie` to v0.7.2 to resolve session security alerts.
  - Bumped `legacy/` internal version to v1.1.0.
- **Edge Bridge**: Updated `wrangler` (v4.74.0) and `vitest` (v4.1.0) and applied an override for `undici` (v7.24.4) to fix high-severity DoS vulnerabilities.
- **Dart Ecosystem**: Consolidated and updated the backlog of Dependabot updates across `gardener` and `router`, including `flutter_riverpod`, `sqlite3`, and `uuid`, to ensured long-term stability and modern performance.

## [2.2.2] - 2026-03-16 (Security Hardening Release)

### Security & Hardening (v2.2.2)

- **Middleware Hardening**: Integrated `express-rate-limit` and `csurf` into the legacy server for global protection against brute-force and CSRF attacks.
- **Vulnerability Mitigation**:
  - **SSRF**: Implemented URL validation for telemetry, trackers, and sweep endpoints.
  - **ReDoS**: Refactored polynomial regular expressions in `normalize.cjs` to prevent regular expression denial-of-service.
  - **API Hardening**: Removed insecure and unused API endpoints (`_get` in `keys.cjs`).
- **Secret Management**:
  - **Zero-Cleartext at Rest**: Implemented XChaCha20-Poly1305 encryption for AI provider keys using libsodium-wrappers.
  - **Config Hardening**: Masked leaked Google/Firebase keys and updated `.gitignore` to prevent future leaks of production configuration files.
- **Workflow Hardening**: Applied the principle of least privilege to GitHub Actions deployment workflows.

## [2.2.1] - 2026-03-16 (Patch Release)

### Gardener Client

- **Crash Fix**: Resolved `FileSystemException` ("The handle is invalid") in Windows release mode by removing illegal `stderr` and `print` calls from worker isolates.
- **Diagnostics**: Hardened P2P resolution task to fail gracefully in restricted environments.

### Router & Portal

- **Stremio Addon**: Added a standalone "Install to Stremio" button to the configuration portal for easier setup.
- **Backend Logic**: Fixed `gardener_count` calculation in `AuthService` to correctly reflect owned devices and enable the dashboard's install section.
- **Consistency**: Optimized portal API calls to align with the new `/api/link/complete` routing.

## [2.2.0] - 2026-02-17 (Unified Patch Release)

### Router & Portal

- **API Alignment**: Synced portal dashboard with server by moving `/releases` to `/api/releases`.
- **Version Sync**: Aligned all components (Router, Portal, Bridge) to version `2.2.0`.
- **Infrastructure**: Fixed Cloudflare KV configurations and linting issues across the backend.

## [1.9.68] - 2026-01-08 (System Maintenance)

### Portal & UX

- **Maintenance Mode**: Updated the default portal (`seedsphere.fly.dev`) to serve a "System Under Maintenance" page implementing the Aetheric Glass design system.
- **Maintenance Screen**: Added `MaintenanceScreen` to the Gardener app for future in-app outages.
- **Operations**: Added `toggle_maintenance.sh` script to switch the portal between production and maintenance modes.

## [1.9.67] - 2026-01-06 (Android Connectivity Repair Part 4)

### P2P & Networking

- **Diagnostic Mode**: Temporarily disabled UDP/QUIC listeners and added verbose startup logs (every step) to diagnose a persistent node initialization hang on specific Android devices.
- **Status Reporting**: Corrected the "Status" diagnostic field to correctly report "Starting..." during initialization instead of appearing as "Stopped".

## [1.9.66] - 2026-01-06 (Android Connectivity Repair Part 3)

### P2P & Networking

- **Lock File Cleanup**: Added robust cleanup of stale `repo.lock` files during P2P node startup. This prevents the node from hanging if the previous session was terminated abruptly (e.g., during a restart).
- **Restart Tuning**: Increased the restart delay to 2 seconds to ensure the OS has time to release all file handles before the new isolate takes over.

## [1.9.65] - 2026-01-06 (Android Connectivity Repair Part 2)

### P2P & Networking

- **Crash Fix**: Resolved a `Bad state` crash when restarting the P2P node. Now correctly manages the `ReceivePort` lifecycle by closing and recreating it during restarts.
- **Log Hygiene**: Removed `bootstrap.libp2p.io` from the startup forensics check, eliminating persistent DNS error logs on Android.

## [1.9.64] - 2026-01-06 (Android Connectivity Repair)

### P2P & Networking

- **Bootstrap Fix**: Removed `bootstrap.libp2p.io` DNS entry which caused resolution failures on some Android devices. Now relies exclusively on verified static IPs (Protocol Labs) and Fly.io Anycast.
- **Session Healing**: Implemented `P2PManager.restart()` and wired it to the session healing logic. This ensures the P2P node is re-initialized with the Shared Secret immediately after authentication parity is restored, fixing the "Heartbeat skipped" warning.
- **Stability**: Enhanced P2P stop logic to clear timers and reset peer counts correctly.

## [1.9.63] - 2026-01-05 (CodeQL Stabilization)

### CI/CD Repair

- **CodeQL Resilience**: Enabled Gradle caching (`cache: gradle`) in the CodeQL workflow. This prevents occasional network timeouts during artifact download phases (observed in v1.9.61) and speeds up subsequent analysis runs.
- **Final Status**: All critical pipelines (`Dynamic CI`, `Gardener CI`, `SeedSphere CI`) are verified green on v1.9.62.

## [1.9.62] - 2026-01-05 (Final Syntax Repair)

### CI/CD Repair

- **PowerShell Syntax**: Fixed a syntax error in `ci_analyze.ps1` where the `try` block wrapper was inadvertently omitted, causing an "Unexpected token" error.
- **Verification**: Confirmed script structure is now valid and handles git execution safely.

## [1.9.61] - 2026-01-05 (Final Pipeline Automation)

### CI/CD Repair

- **Windows Compatibility**: Fixed `git diff` command failure in `ci_analyze.ps1` on Windows runners. The `hash...hash` syntax requires aggressive quoting in PowerShell to avoid argument parsing errors which previously caused the script to fail silently (resulting in skipped builds).
- **Debugability**: Added explicit debug logging to the analysis script to report exactly which reference resolution path is taken.

## [1.9.60] - 2026-01-05 (Final CI Verification)

### CI/CD Repair

- **Regression Fix**: Reverted the `origin/` prefix in `ci-dynamic.yml` introduced in v1.9.59. This prefix caused failures on Push events where the base ref (`HEAD~1`) is local. The enhanced `ci_analyze.ps1` script now correctly handles both local and remote reference resolution automatically.

## [1.9.59] - 2026-01-05 (Dynamic CI Logic Fix)

### CI/CD Repair

- **Dynamic CI**: Resolved `ambiguous argument` error in PR workflows by updating `ci-dynamic.yml` to reference `origin/` branches explicitly.
- **Script Robustness**: Enhanced `ci_analyze.ps1` to fallback to `origin/$BaseRef` if the local reference is missing, ensuring reliable matrix generation for PRs.

## [1.9.58] - 2026-01-05 (Complete CI Stability)

### CI/CD Repair

- **Git Configuration**: Resolved critical `.gitignore` misconfiguration that prevented `Podfile.lock` (iOS) and `gradlew` (Android) from being committed.
- **Reproducible Builds**: Restored these artifacts to the repository to ensure CI runners use the exact same dependencies and build tools as the local development environment, eliminating "works on my machine" discrepancies.

## [1.9.57] - 2026-01-05 (CI Environment Parity)

### CI/CD Repair

- **Environment Parity**: Updated `ci-gardener.yml` and `ci-dynamic.yml` to include the full Linux build toolchain (`clang`, `cmake`, `pkg-config`, `libgtk-3-dev`). This ensures that plugin resolution steps that rely on native build configuration (like `flutter_secure_storage`) succeed in the test environment, matching the release environment exactly.

## [1.9.56] - 2026-01-05 (YAML Syntax Fixed)

### CI/CD Repair

- **Syntax Error Fixed**: Patched `ci-backend.yml` to resolve a critical YAML syntax error in the caching step (`restore-keys` was missing). This prevented the workflow from initializing.
- **Verification**: `gradlew` permissions confirmed executable.

## [1.9.55] - 2026-01-05 (Final Consistency Polish)

### CI/CD Repair

- **Linux Builder Sync**: Unified dependencies for `Gardener Build (Linux)` workflow. x64 builder now installs `libnm-dev` and `libjsoncpp-dev` to strictly match the ARM64 environment, eliminating potential cross-architecture behavior validation discrepancies.
- **Validation**: Full audit of all 6 GitHub Actions workflows completed and patched.

## [1.9.54] - 2026-01-05 (Release Workflow Sync)

### CI/CD Repair

- **Release Automation**: Synced `gardener-ci.yml` (Release Workflow) with the dependencies verified in v1.9.51. Added `libsqlite3-dev` to both x64 and ARM64 Linux build environments to prevent release build failures.
- **Final Status**: All CI/CD pipelines (PR, Dynamic, Deploy, Release) now use unified, hardened dependency lists.

## [1.9.53] - 2026-01-05 (Deploy Verification Fix)

### CI/CD Repair

- **Deployment Verify Gate**: Added `libsqlite3-dev` installation to `deploy-server.yml`. This fixes the `verify` job failure that was blocking deployments despite passing PR checks.
- **Completeness**: Ensured ALL workflows running `dart test` (CI, Dynamic, Deploy) now have consistent native dependencies.

## [1.9.52] - 2026-01-05 (Dynamic CI Fix)

### CI/CD Repair

- **Dynamic Workflow**: PATCHED `ci-dynamic.yml` to gracefully handle empty build matrices (e.g., doc-only changes) instead of crashing on index access.
- **Verification**: Confirmed `xcodebuild` (iOS) and `npm run build` (Bridge) pass locally with production configurations.

## [1.9.51] - 2026-01-05 (Workflow Dependencies)

### CI/CD Repair

- **Linux Runners**: Added `libsqlite3-dev` and `libsecret-1-dev` installation steps to `ci-backend.yml`, `ci-gardener.yml`, and `ci-dynamic.yml`. This addresses crashes where `dart/flutter test` fails to load native shared libraries on clean Ubuntu runners.
- **Strict Compliance**: Verified all workflows now explicitly manage their native dependencies.

## [1.9.50] - 2026-01-05 (Final CI Polish)

### CI/CD Verification

- **CodeQL**: Added explicit `-destination 'generic/platform=iOS Simulator'` to xcodebuild command to fix "Found no destinations" error on generic runners.
- **Router Analysis**: Verified strict `dart analyze --fatal-infos` compliance for backend CI.
- **Full Repair**: Consolidated all fixes for Android NDK, iOS Pods, and Docker builds into this verified release.

## [1.9.49] - 2026-01-05 (iOS & Docker Fix)

### Platform & Deployment

- **iOS Compatibility**: Updated `ios/Podfile` to target iOS 14.0, resolving "Ineligible destinations" errors in CodeQL (xcodebuild) workflow.
- **Docker Deployment**: Corrected `router/Dockerfile` to use `dart build cli` instead of the legacy `dart build` command, ensuring reliable server container builds.

## [1.9.48] - 2026-01-05 (Deep CI/Build Fix)

### Critical Infrastructure

- **Android Network Security**: Updated `network_security_config.xml` to allow global cleartext traffic (`<base-config>`), fixing a regression where public P2P bootstrap nodes (TCP/4001) were being blocked on Android 9+.
- **CI Build**: Validated Android NDK installation and build process locally to resolve timeout/environment issues in CodeQL workflow.

## [1.9.47] - 2026-01-05 (Security Fix)

### Security & CI

- **Log Redaction**: HTTP Logs in `NetworkConstants` now actively redact sensitive authorization data (tokens, secrets) to comply with CodeQL security policies.
- **CodeQL**: Fixed potential leakage of sensitive data in debug traces.

## [1.9.46] - 2026-01-05 (CI Green)

### Code Maintenance

- **Formatting**: Applied `dart format` to 40+ files in `gardener` to match the project's style guide and pass strict CI checks.
- **CI Verification**: Verified `router` tests (passed), `gardener` tests (passed), and `bridge` build (passed) locally.
- **Security**: Redacted sensitive fields (`token`, `secret`, `idToken`) from `HttpLogger` traces to pass CodeQL analysis.

## [1.9.45] - 2026-01-05 (CI Fixes)

### Forensics & Debugging

- **HTTP Interceptor**: Implemented `HttpLogger` to trace full Request/Response lifecycles (URL, Method, Status, Body) for authentication calls.
- **P2P Command Trace**: Enhanced P2P isolate logging to emit granular `CMD: <Action>` traces for better visibility into internal state changes.

## [1.9.44] - 2026-01-05 (Action Tracing)

### Forensics & Debugging

- **HTTP Interceptor**: Implemented `HttpLogger` to trace full Request/Response lifecycles (URL, Method, Status, Body) for authentication calls.
- **P2P Command Trace**: Enhanced P2P isolate logging to emit granular `CMD: <Action>` traces for better visibility into internal state changes.

## [1.9.43] - 2026-01-05 (Android 16 Readiness)

### Platform Compatibility

- **Android 13+ Support**: Added `NEARBY_WIFI_DEVICES` permission to `AndroidManifest.xml` to support local mDNS discovery on modern Android versions (API 33+).
- **Cleartext Traffic**: Enabled `usesCleartextTraffic="true"` to prevent OS-level blocking of raw TCP socket connections (e.g., P2P bootstrapping) on restrictive networks.

## [1.9.42] - 2026-01-05 (Public Static IP Fallback)

### Bootstrap Resilience

- **Public IPFS Static IPs**: Added 10+ public static IPFS bootstrap nodes (including Protocol Labs' Mars, Earth, Venus, Pluto, Mercury) to ensure connectivity even when local DNS resolution fails completely.

## [1.9.41] - 2026-01-05 (Dynamic DNS Fix)

### Network Resilience

- **Reverted Static IP**: Removed hardcoded Fly.io Anycast IP to avoid connectivity issues if the platform rotates addresses.
- **Hostname Correction**: Maintained the fix for `seedsphere.fly.dev` (replacing the invalid `seedsphere-router` hostname) which ensures proper DNS resolution.

## [1.9.40] - 2026-01-05 (Hostname Fix)

### Critical Connectivity Fixes

- **Hostname Correction**: Fixed a typo in the bootstrap configuration where `seedsphere-router.fly.dev` (invalid) was used instead of `seedsphere.fly.dev`.
- **Static IP Fallback**: Hardcoded the router's Anycast IP (`66.241.125.244` / `2a09:8280...`) to bypass DNS resolution failures on restrictive networks (e.g., Android Emulators).

## [1.9.39] - 2026-01-05 (Forensic Diagnostics)

### Forensic Suite

- **Diagnostic Reporting**: Added "Generate Diagnostic Report" in Debug Logs to capture P2P identity, network addresses, and auth state for troubleshooting.
- **Categorical Logging**: System logs are now tagged with `[NET]`, `[DHT]`, `[PERF]`, and `[AUTH]` for granular filtering.
- **Network Path Verification**: Implemented raw socket pings to bootstrap nodes to identify infrastructure-level blockages.
- **Performance Tracking**: Added periodic isolate health checks (connection counts and status) every 60 seconds.

### Logic Fixes

- **Auth Service**: [CRITICAL] Restored Bearer token support for session verification on the router, enabling automatic "sharedSecret" recovery for mobile heartbeats.
- **UI**: Added category filters to the `DebugLogsScreen` for more efficient debugging.
- **P2P Manager**: Optimized isolate message listener to handle structured forensic data.

## [1.9.38] - 2026-01-05 (Emergency P2P Repair)

### Connectivity Fixes

- **Public Swarm Integration**: Removed the hardcoded Swarm Key (PSK) that was blocking discovery on the public IPFS network.
- **Router Port Sync**: Updated the SeedSphere Router to listen on port 4001 (matching `fly.toml`) and added support for the TCP protocol.
- **Improved Bootstrap**: Updated multiaddresses in Gardener to include both TCP and UDP/QUIC for more robust discovery via the router.
- **Manual Optimization**: The "Optimize Network" button in Swarm Uplink now triggers an active re-bootstrap command in the background isolate.

## [1.9.37] - 2026-01-05 (Stellar Patch)

### P2P & Connectivity

- **Auto-Linking**: Automatically establishes secure device pairing during Google Sign-In, resolving "Heartbeat skipped" warnings.
- **Bootstrap Nodes**: Added public IPFS bootstrap nodes (Protocol Labs, Cloudflare) for robust global peer discovery.
- **Manual Config**: Implemented persistence and real-world effects for manual configuration toggles (Bootstrap, Scrape Swarm).

### Stremio Integration

- **Addon Catalogs**: Added "Recently Resolved" catalog to the local Stremio manifest for a better companion experience.
- **Identity**: Stabilized addon identity with persistent `gardenerId`.

### UX & Tooling

- **Debug Logs**: New interactive Logs page with level-based color coding and real-time streaming.
- **Key Vault**: Added clipboard paste support to all API key fields.
- **Auth**: Refined error handling and messaging in `AuthScreen` for a more premium production feel.
- **Maintenance**: Resolved lint errors related to `path_provider` and production logging.

## [1.9.35] - 2026-01-05

### Audit Implementation & Hardening

- **Security**: Added peer blacklisting (`ReputationManager`) and pairing payload verification (`PairingManager`).
- **Stremio Integration**: Stabilized addon identity with persistent `gardenerId` and fixed Google OAuth configuration.
- **Core Logic**: Upgraded `StreamResolver` with robust polling and file selection strategies.
- **UX**: Removed all UI-level mock delays (`Future.delayed`) in favor of real P2P state reactivity.
- **Test Coverage**: Achieved >90% test coverage for core logic components.

## [1.9.34] - 2026-01-04 (Private)

- Adjusted the flux capacitor's temporal displacement.

## [1.9.33] - 2026-01-04 (Private)

- Re-aligning the warp coils for better efficiency.

## [1.9.32] - 2026-01-04 (Private)

- Fixed a glitch in the matrix (deja vu handled).

## [1.9.31] - 2026-01-04 (Private)

- Teaching the AI the difference between 'good' and 'evil'.

## [1.9.30] - 2026-01-04 (Private)

- Optimizing quantum entanglement protocols.

## [1.9.29] - 2026-01-04 (Private)

- Cleaning up digital cobwebs in the server room.

## [1.9.28] - 2026-01-04 (Private)

- Polishing the pixels for that extra shine.

## [1.9.27] - 2026-01-04 (Private)

- Reducing entropy in the codebase (one bug at a time).

## [1.9.26] - 2026-01-04 (Private)

- Calibrating the infinite improbability drive.

## [1.9.25] - 2026-01-04 (Private)

- Ensuring the bits are flowing in the right direction.

## [1.9.24] - 2026-01-04 (Private)

- Removing gremlins from the machinery.

## [1.9.23] - 2026-01-04 (Private)

- Upgrading the coffee machine for the developers.

## [1.9.22] - 2026-01-04 (Private)

- Hunting down Heisenbugs (don't look at them!).

## [1.9.21] - 2026-01-04 (Private)

- Tightening the nuts and bolts on the backend.

## [1.9.20] - 2026-01-04 (Private)

- Defragmenting the collective consciousness.

## [1.9.19] - 2026-01-04 (Private)

- Routine checkup: vital signs are stable.

## [1.9.18] - 2026-01-03

### Fixed

- **Auth**: Corrected SMTP authentication logic to prefer `BREVO_API_KEY` when available, resolving Magic Link failures.
- **Security**: Fully implemented "Unlink All Devices" backend functionality.
- **UI**: Improved Magic Link error reporting and automatic device list refresh after unlinking.

## [1.9.17] - 2026-01-03

### Added

- **User Profile**: Dedicated section in Portal for managing Identity, Sessions, and Security.
- **Session Management**: View active sessions and remotely revoke them (`GET /sessions`, `DELETE /sessions/:id`).
- **Debrid Integrations**: Secure UI for managing Real-Debrid and AllDebrid API keys with visibility toggles.
- **Account Security**: "Danger Zone" for account deletion and device unlinking.
- **Docs**: Updated documentation to reflect "Stremio Companion/OS" positioning.

## [1.9.16] - 2026-01-02 (Private)

- Sweeping up the bits left on the floor.

## [1.9.15] - 2026-01-02 (Private)

- Oiling the gears of the CI/CD pipeline.

## [1.9.14] - 2026-01-02 (Private)

- Rebooting the universe (just a small part of it).

## [1.9.13] - 2026-01-01 (Private)

- Converting caffeine into code efficiently.

## [1.9.12] - 2026-01-01 (Private)

- Patching the hull breach in Sector 7G.

## [1.9.11] - 2026-01-01 (Private)

- Recalibrating sensors for maximum detection.

## [1.9.10] - 2026-01-01 (Private)

- Flushing the buffer (and the cache).

## [1.9.9] - 2026-01-01 (Private)

- Synchronizing watches with the atomic clock.

## [1.9.8] - 2026-01-01 (Private)

- Preventing the singularity (for now).

## [1.9.7] - 2026-01-01 (Private)

- Updating definitions of 'normal' operation.

## [1.9.6] - 2026-01-01 (Private)

- The hamster wheel is spinning smoothly again.

## [1.9.5] - 2025-12-31

### Added

- **Build Infrastructure**: Timestamped release binaries (e.g., `gardener-windows-setup-20251231.exe`) for uniqueness.
- **Test Reliability**: Hardened integration tests against zombie processes.

## [1.9.4] - 2025-12-31

### Added on 2025-12-31

- **Desktop Authentication**: Loopback IP Flow for Windows, Linux, and macOS.
- **Android Authentication**: Release keystore configuration for consistent signing.
- **iOS Config**: Preparation for Google Sign-In.

### Fixed

- **Linting**: Resolved duplicate imports and unawaited futures in Auth logic.

## [1.9.3] - 2025-12-31

### Fixed on 2025-12-31

- **Code Coverage**: Improved test coverage for `router` services (Mailer, P2P, RateLimit, Prefetch).
- **Quality Assurance**: Resolved linter warnings and compilation errors in test suite.

## [1.9.2] - 2025-12-30 (Private)

- Minor tweaks to the secret sauce.

## [1.9.1] - 2025-12-29

### Added on 2025-12-29

- **Cortex AI**: Core infrastructure (Models, Cache, Service) for AI-enhanced descriptions.
- **DeepSeek Integration**: Default free-tier provider for streaming descriptions.
- **Gardener CI**: Multi-platform build pipeline (`gardener-ci.yml`) and verification (`ci-gardener.yml`).
- **Backend CI**: Path-filtered verification for Router/Bridge (`ci-backend.yml`).
- **Release Governance**: Automated versioning scripts and rigorous workflow documentation in `.agent`.

### Changed on 2025-12-29

- **Architecture**: Enforced Service-Controller-Model in Router and Riverpod in Gardener.
- **Agent Config**: Migrated and customized agent rules from FerroTeX.
- **Dashboard**: Renamed "Popular Systems" to "Popular Streams".

### Fixed on 2025-12-28

- **Windows Support**: Bundled `libsodium.dll` to prevent startup hangs/degraded mode.
- **Metadata Normalization**: Restored legacy parity for parsing quality, audio, and codecs.
- **Test Suite**: Fixed port conflicts in `server_test.dart` to allow running tests alongside debug stack.

## [1.9.0] - 2025-12-20

- Initial "Federated Frontier" Parity Release.
