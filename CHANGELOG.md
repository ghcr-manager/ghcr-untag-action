# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [v1.0.11] - 2026-12-11

### Changed

- Updated npm development toolchain dependencies and GitHub Actions used by the workflows.

### Fixed

- Updated the development dependencies `cross-spawn` to 7.1.2 and `minimatch` to 11.0.12 to address security
  vulnerabilities.

## [v1.0.10] - 2026-11-23

### Added

- Added a "Required Status Checks" CI job for the repository ruleset.

### Changed

- Consolidated linter configuration under `.github/linters/` and fixed affected paths.
- Updated npm dependencies and GitHub Actions.
- Ignore `https://x-access-token`-style URLs in Lychee link checking.
- Run release, CI, and live-test workflows on Node.js 26.

### Fixed

- Override dev-only transitive dependencies `glob`, `katex`, and `minimatch` with versions that clear known npm audit
  advisories.

## [v1.0.9] - 2026-10-24

### Added

- Add a dedicated MegaLinter CI workflow for repository linting and security checks.

### Changed

- Harden GitHub Actions workflow permissions and secret handling for the live test and release jobs.
- Run workflow linting against a built action bundle while excluding generated `dist/` files from source linters.
- Refresh the npm build, type-checking, testing, linting, and formatting toolchain dependencies.
- Refresh pinned GitHub Actions dependencies used by CI, live tests, and release automation.
- Update dependency lockfile security fixes and repository dependency-management configuration.

## [v1.0.8] - 2026-08-07

### Changed

- Bump the npm build and development toolchain dependencies, including `c8`, `eslint`, `globals`, `js-yaml`,
  `markdownlint-cli2`, `prettier`, `typescript-eslint`, and `undici`.
- Refresh pinned GitHub Actions workflow dependencies, including `actions/checkout`, `docker/login-action`, and
  `tcort/github-action-markdown-link-check`.
- Refresh transitive npm packages in `package-lock.json` to address dependency vulnerabilities.

## [v1.0.7] - 2026-07-23

### Changed

- Bump the npm build and development toolchain dependencies, including `@vercel/ncc`, `@types/node`, `eslint`,
  `eslint-plugin-yml`, `globals`, `markdownlint-cli2`, `prettier`, `tsx`, and `typescript-eslint`.
- Keep `typescript` pinned to `6.0.3` until the ESLint toolchain supports TypeScript 7.

## [v1.0.6] - 2026-06-14

### Changed

- Bump the npm build and development toolchain dependencies, including `esbuild`, `@vercel/ncc`, `typescript-eslint`,
  `prettier`, and `@types/node`.

## [v1.0.5] - 2026-06-07

### Changed

- Clarify in the README that untagging keeps existing package timestamps in place.
- Bump the npm build and development toolchain dependencies.

## [1.0.4] - 2026-05-30

### Changed

- Remove the post-delete package verification scans that walked package-version pages to prove the temporary tag and
  version were gone after deletion.
- Drop the custom `log-level` input and use GitHub Actions step debug logging for debug output instead.

## [1.0.3] - 2026-05-30

### Added

- Optional `log-level` input with `warn`, `info`, and `debug` values. The default remains `info`.

### Changed

- Expand debug logging across the untag flow to cover owner resolution, page scanning, manifest fetch and publish
  requests, temporary version lookup polling, and cleanup steps.

## [1.0.2] - 2026-05-30

### Changed

- Resolve requested source tags through GHCR manifest lookups instead of scanning GitHub package-version pages to find
  the original tagged manifest.
- Keep GitHub package-version paging only for locating and deleting the temporary detached copy created during
  untagging.
- Print a normal stack trace on action failures while keeping the failing request URL in leaf HTTP error messages.

### Fixed

- Reject `sha256:...` manifest digest references in the `tags` input early; this action rejects them and only removes
  regular tags.

## [1.0.1] - 2026-05-29

### Added

- Dependabot configuration for weekly GitHub Actions and npm dependency updates.

### Changed

- Updated `docker/login-action` from `v4.1.0` to `v4.2.0` in the live test scenario setup workflow.
- Excluded `.github/workflows/test_live-untag.yml` from the immutable-actions CI check because that workflow runs the
  locally built action from this repository.

## [1.0.0] - 2026-05-28

### Added

- First stable release of `ghcr-manager/ghcr-untag-action`.
- Remove one or more tags from a GHCR container package while leaving the underlying manifest in place for any tags that
  should continue to reference it.
- Inputs for `token`, `owner`, `package`, and newline-separated `tags`.
- Support for both user-owned and organization-owned packages.
- Automatic handling for the temporary manifest copy and cleanup workflow required to emulate tag removal in GHCR.
- Unit tests covering configuration parsing, HTTP helpers, registry operations, manifest detaching, owner resolution,
  package version lookup, polling, and the end-to-end untag flow.
- Live GHCR test workflows covering multiple manifest scenarios, including image manifests, single-platform indexes, and
  artifact manifests, for both single-tag and multi-tag untag operations.
- Release automation that validates release tags, rebuilds the bundled action, creates detached immutable release tags,
  and publishes GitHub releases.
- Project documentation covering usage, token requirements, implementation notes, and live test package setup.

### Constraints

- Documented and enforced the GHCR limitation that the last remaining tag on a package cannot be removed by this action.
