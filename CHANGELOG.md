# Changelog

All notable changes to this repo are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Consumers should **pin to a major tag** (e.g. `@v1`) rather than `@main`.
Breaking changes only happen on major version bumps.

## [Unreleased]

## [1.2.0] — 2026-12-06

Cross-platform builds for the generic template. Backward-compatible for
consumers pinned to `@v1`.

### Added

- `build-push-generic-template.yml` — new optional inputs:
    - `platforms` (default: `''`) — build for one target platform, e.g.
      `linux/arm64`. Empty keeps the native build on the runner
      (`linux/amd64`), so existing consumers see no change. The image is
      still built, scanned with Trivy and only then pushed. The pushed
      tag is a single-platform image.
    - `setup_qemu` (default: `false`) — set up QEMU before the build.
      Needed only when the target stage `RUN`s commands on a non-native
      platform. A Dockerfile that cross-compiles on `$BUILDPLATFORM` and
      only `COPY`s into the final stage does not need it.

### Notes

- `platforms` accepts **one** platform. The scan runs on a local image,
  and Docker cannot load a multi-platform build into its local store
  (`docker exporter does not currently support exporting manifest
  lists`). A list fails the job before the build. To publish several
  platforms, call the template once per platform with its own
  `image_tag`. Scanning each platform and pushing a manifest list can
  come later, when a consumer needs it.

## [1.1.0] — 2026-05-24

Security + automation pass. Four template changes, all backward-compatible
for consumers pinned to `@v1`.

### Added

- `pr-validation-template.yml` — validates PR title and commit messages
  against the Conventional Commits spec. Posts a sticky comment on the
  PR with the verdict. Optional `require_conventional_commits` input to
  fail the workflow.
- `release-tag-template.yml` — given a semver string, creates a Git tag
  and a GitHub Release with auto-generated notes. Validates the version
  format and refuses to overwrite an existing tag. Supports prereleases
  and explicit `target_commitish`.
- `webhook-notification-template.yml` — posts a JSON `{"text": "..."}`
  payload to any Slack-compatible webhook URL (Slack, Discord,
  Mattermost). Default failure message; overridable via `message` input.

### Changed

- `build-push-generic-template.yml` — now scans the built image with
  **Trivy before pushing**. Vulnerable images never reach the registry
  by default. New optional inputs (all backward-compatible defaults):
    - `push_image` (default: `true`) — set to `false` to build + scan only.
    - `trivy_severity` (default: `'CRITICAL,HIGH'`).
    - `trivy_exit_code` (default: `'1'`) — set to `'0'` for advisory-only scanning.
    - `trivy_ignore_unfixed` (default: `true`).

  Internal refactor: `docker/build-push-action` now uses `load: true`
  instead of `push: true`, with a separate `docker push` step gated on
  `inputs.push_image`. Existing consumers see no behaviour change.

### Bumped action versions

- `actions/checkout@v3` → `@v4`
- `docker/login-action@v2` → `@v3`

## [1.0.0] — 2026-05-24

First publicly available release. This is the baseline that the AItizate
internal repos have been consuming privately for some time. No behaviour
changes from the last private commit.

### Workflows

- `build-push-template.yml` — Build a Docker image and push it to AWS ECR.
- `build-push-ecr-template.yml` — Variant of the ECR build/push.
- `build-push-generic-template.yml` — Build + push to any generic Docker registry.
- `deploy-template.yml` — `kubectl set image` on an EKS deployment.

### Added (with the public release)

- `LICENSE` — Apache 2.0.
- `CHANGELOG.md` — this file.
- `CODEOWNERS` — review ownership.
- README rewrite documenting tag-pinning convention and contribution model.

[Unreleased]: https://github.com/AItizate/gh-actions-templates/compare/v1.2.0...HEAD
[1.2.0]: https://github.com/AItizate/gh-actions-templates/releases/tag/v1.2.0
[1.1.0]: https://github.com/AItizate/gh-actions-templates/releases/tag/v1.1.0
[1.0.0]: https://github.com/AItizate/gh-actions-templates/releases/tag/v1.0.0
