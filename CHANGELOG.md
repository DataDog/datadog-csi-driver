# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.6.6] - 2026-12-09

### Security

- Refreshed the final-stage Alpine image packages to pick up OpenSSL `libcrypto3` 3.5.10-r0 or newer, remediating CVE-2026-121482 (excessive CPU usage when verifying crafted CMS or PKCS#7 messages with CRL checking enabled).

## [1.6.5] - 2026-11-16

### Security

- Added `apk upgrade --no-cache` to the final-stage image build so OS packages are patched at build time rather than relying on the `alpine:latest` base snapshot. This picks up `zlib` 1.4-r0, remediating CVE-2026-4738 (the fix is published in Alpine's repositories but not yet baked into the base image).

## [1.6.4] - 2026-11-11

### Security

- Upgraded `github.com/andybalholm/brotli` from v1.2.0 to v1.2.7 to remediate CVE-2026-111497 (denial of service through excessive allocations when decompressing crafted Brotli streams).

### Changed

- SSI (Single Step Instrumentation) support (`DatadogLibrary` and `DatadogInjectorPreload` volumes) is now generally available.

## [1.6.3] - 2026-10-27

### Security

- Refreshed the final-stage Alpine base image (`alpine:latest`) to pick up Alpine's 2026-10-21 security release, bringing in OpenSSL 3.5.9-r0 and fixing CVE-2026-54873, CVE-2026-72897, CVE-2026-84782, CVE-2026-84784, and additionally CVE-2026-35189, CVE-2026-42772, CVE-2026-54872, CVE-2026-54875, CVE-2026-75804, CVE-2026-75805, CVE-2026-75806, and CVE-2026-77696 from the same OpenSSL advisory, plus musl (CVE-2026-107891), zlib (CVE-2026-85091), and a `ca-certificates` update addressing the eMudhra intermediate CA compromise.

## [1.6.2] - 2026-10-20

### Security

- Bumped the Go toolchain from v1.26.9 to v1.26.10 to remediate CVE-2026-111943.
- Upgraded `golang.org/x/net` from v0.60.0 to v0.61.0. No new CVEs beyond those already fixed in v0.60.0 (CVE-2026-78663, CVE-2026-78659, CVE-2026-78669, CVE-2026-78660, CVE-2026-97032); routine patch update for parity with other repos' remediation work.

## [1.6.1] - 2026-10-16

### Security

- Bumped the Go toolchain from v1.25.13 to v1.26.9 to remediate CVE-2026-56857, CVE-2026-56866, CVE-2026-97031, CVE-2026-94439, CVE-2026-78667, CVE-2026-97030, CVE-2026-94448, CVE-2026-94440.
- Upgraded `golang.org/x/net` from v0.58.0 to v0.60.0 to remediate CVE-2026-78663, CVE-2026-78659, CVE-2026-78669, CVE-2026-78660, CVE-2026-97032.

## [1.6.0] - 2026-09-22

### Security

- Minor version bump `golang.org/x/net` v0.57.0 to v0.58.0 and patch version bumps `google.golang.org/grpc` v1.83.0 to v1.83.2, `golang.org/x/text` from v1.83.0 to v1.83.2
- Build will also bump base image from Alpine v3.24.1 to v3.24.3 addressing OpenSSL related CVE CVE-2026-14456.

## [1.5.0] - 2026-08-18

### Security

- Bumped the Go toolchain from v1.25.5 to v1.25.13, a Go security release fixing multiple CVEs (see the [Go 1.25.13 release notes](https://go.dev/doc/devel/release#go1.25.13)).

## [1.4.0] - 2026-08-10

### Security

- Upgraded `github.com/docker/cli` from v28.2.2 to v29.7.0 to remediate CVE-2025-15558 (uncontrolled search path element in Docker CLI plugins leading to local privilege escalation on Windows). The driver only builds for Linux and only imports the credential-config packages, not the affected `cli-plugins` code, so released binaries were never exposed.

### Added

- Added driver-scoped private registry authentication for `DatadogLibrary` volumes using Kubernetes image pull Secrets.

## [1.3.1] - 2026-07-21

### Security

- Upgraded `google.golang.org/grpc` from v1.70.0 to v1.79.3 to remediate CVE-2026-33186 (authorization bypass via missing leading slash in `:path`).
- Upgraded `golang.org/x/net` from v0.48.0 to v0.57.0 and `golang.org/x/sys` from v0.39.0 to v0.47.0 to remediate multiple CVEs, notably CVE-2026-39821 (Punycode label handling in `golang.org/x/net/idna`) and CVE-2026-33814 (HTTP/2 transport denial of service).

## [1.3.0] - 2026-07-01

### Added

- New `--registry-allow-list` flag (env: `DD_REGISTRY_ALLOW_LIST`) for `DatadogLibrary` volumes. When non-empty, only registries in the list are permitted; requests specifying an unlisted registry are rejected. Empty list (default) allows all registries.
- New Prometheus metrics for library lifecycle observability (the `library` label is the package name, e.g. `dd-lib-java-init`):
  - `datadog_csi_driver_library_resolutions_total{library,result}` (counter): library resolution outcomes (`cache_hit`, `downloaded`, `failed`).
  - `datadog_csi_driver_library_download_duration_seconds{library,registry}` (histogram): time spent downloading a library from the registry.
  - `datadog_csi_driver_library_cleanup_total{library,status,strategy}` (counter): cleanup attempts for unused libraries (`success`, `failed`, `skipped_in_use`).
  - `datadog_csi_driver_libraries_cached{library}` (gauge): number of versions currently stored on disk for each library.
  - `datadog_csi_driver_libraries_cached_bytes{library}` (gauge): cumulative on-disk size, in bytes, of cached versions for each library.
  - `datadog_csi_driver_library_volume_links{library}` (gauge): number of volumes currently linked to any cached version of a library.
- The on-disk bbolt database now stores, for each cached library, its package name, on-disk size and live volume reference count. Required to publish per-library gauges across restarts.

### Changed

- `librarymanager` no longer depends on `pkg/metrics`. Lifecycle events are reported through a new `libraryevents.Listener` interface defined in a dedicated, dependency-free `pkg/libraryevents` package; the metrics-publishing implementation lives in `pkg/metrics` and is wired in `pkg/driver`.
- `LinkVolume` now happens after the library has been confirmed on disk (cache hit) or recorded (successful download). This prevents dangling links if the download fails, and gives `library_volume_links` a stable library label.
- `RemoveVolume` is now a no-op when the volume was never linked.
- The on-disk bbolt schema was simplified to two flat buckets (`volumes`, `libraries`) replacing the previous nested `library-mappings`/`volume-mappings` buckets and the per-library metadata bucket. Existing databases are migrated in place on the first start after upgrade, preserving volume links and library metadata.

### Fixed

- Fixed `DatadogLibrary` volume publishing to reject library source paths that resolve outside the downloaded library directory.
- Fixed OCI archive extraction for `DatadogLibrary` volumes to prevent archive-planted symlinks from redirecting file writes outside the extraction directory.

### Fixed

- Fixed `DatadogLibrary` and `DatadogInjectorPreload` volume publishing to remount bind mounts as read-only.

### Notes

- Libraries cached on disk before this release have no metadata recorded; they are not counted in the `libraries_cached*` or `library_volume_links` gauges until they are downloaded again. The bias is expected to be short-lived because the library publisher is not yet in heavy use.

## [1.2.2] - 2026-04-21

### Fixed

- Fixed driver startup to disable SSI publishers when `storageBasePath` is not writable instead of failing initialization

## [1.2.1] - 2026-02-03

### Fixed

- Fixed library downloads pulling wrong CPU architecture on non-amd64 nodes

## [1.2.0] - 2026-02-03

### Added

- [Preview] SSI (Single Step Instrumentation) support: new `DatadogLibrary` volume type for mounting APM libraries from OCI images.

### Changed

- Migrated logging from klog to standard library `slog` with JSON format

## [1.1.1] - 2026-01-13

### Fixed

- Bumped Go version to fix CVE-2024-61729

## [1.1.0] - 2025-11-03

### Fixed

- Upgraded `golang.org/x/net` to resolve CVE-2025-22872 and CVE-2025-22870
- Bumped Go version for security fixes

## [1.0.0] - 2025-07-16

### Added

- First stable release

## [1.0.1-beta] - 2025-06-27

### Changed

- Internal build configuration updates

## [0.0.2-beta] - 2025-06-16

### Added

- E2e tests running in CI
- Support for deprecated `DatadogSocketsDirectory` volume type for backward compatibility

### Fixed

- Restored backward compatibility with previous volume type names

## [0.0.1-beta] - 2025-04-25

### Added

- Initial beta release
- CSI Node driver for mounting Datadog agent sockets
- `APMSocket` volume type for mounting APM trace agent UDS socket
- `APMSocketDirectory` volume type for mounting APM socket directory
- `DSDSocket` volume type for mounting DogStatsD UDS socket
- `DSDSocketDirectory` volume type for mounting DogStatsD socket directory
- Prometheus metrics endpoint for basic telemetry
- Multi-architecture Docker image support (linux/amd64, linux/arm64)

[Unreleased]: https://github.com/DataDog/datadog-csi-driver/compare/v1.6.6...HEAD
[1.6.6]: https://github.com/DataDog/datadog-csi-driver/compare/v1.6.5...v1.6.6
[1.6.5]: https://github.com/DataDog/datadog-csi-driver/compare/v1.6.4...v1.6.5
[1.6.4]: https://github.com/DataDog/datadog-csi-driver/compare/v1.6.3...v1.6.4
[1.6.3]: https://github.com/DataDog/datadog-csi-driver/compare/v1.6.2...v1.6.3
[1.6.2]: https://github.com/DataDog/datadog-csi-driver/compare/v1.6.1...v1.6.2
[1.6.1]: https://github.com/DataDog/datadog-csi-driver/compare/v1.6.0...v1.6.1
[1.6.0]: https://github.com/DataDog/datadog-csi-driver/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/DataDog/datadog-csi-driver/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/DataDog/datadog-csi-driver/compare/v1.3.1...v1.4.0
[1.3.1]: https://github.com/DataDog/datadog-csi-driver/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/DataDog/datadog-csi-driver/compare/v1.2.2...v1.3.0
[1.2.2]: https://github.com/DataDog/datadog-csi-driver/compare/v1.2.1...v1.2.2
[1.2.1]: https://github.com/DataDog/datadog-csi-driver/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/DataDog/datadog-csi-driver/compare/v1.1.1...v1.2.0
[1.1.1]: https://github.com/DataDog/datadog-csi-driver/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/DataDog/datadog-csi-driver/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/DataDog/datadog-csi-driver/compare/v1.0.1-beta...v1.0.0
[1.0.1-beta]: https://github.com/DataDog/datadog-csi-driver/compare/v0.0.2-beta...v1.0.1-beta
[0.0.2-beta]: https://github.com/DataDog/datadog-csi-driver/compare/v0.0.1-beta...v0.0.2-beta
[0.0.1-beta]: https://github.com/DataDog/datadog-csi-driver/releases/tag/v0.0.1-beta

