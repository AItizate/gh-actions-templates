# AItizate gh-actions-templates

> Reusable GitHub Actions workflows for the AItizate ecosystem and anyone else who wants them.

A small, opinionated library of workflow templates that solve the recurring CI/CD problems we hit across our repos: build + scan + push container images, validate PRs, tag releases, notify on failures. Each template is a single file you can call from your own `.github/workflows/`.

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Latest release](https://img.shields.io/github/v/release/AItizate/gh-actions-templates)](https://github.com/AItizate/gh-actions-templates/releases)

## Why this exists

If every team writes their own `build → push → deploy` workflow, every team accumulates the same drift: missed security scans, inconsistent tags, half-rotated secrets, divergent failure handling. These templates are the version we keep current so individual repos don't have to.

## The full picture

Four diagrams explain where these templates fit in the overall lifecycle: the CI pipeline, the GitOps loop (single-cluster + multi-cluster variants), and the DevSecOps gates that cross all of them.

### CI pipeline — from commit to registry

![CI pipeline](docs/assets/architecture/ci-pipeline.png)

A developer pushes; the pipeline validates, builds, **scans with Trivy**, pushes, and tags. Templates from this repo handle each step. The dashed "coming soon" strip flags where AI agents will plug in next.

### GitOps loop

![GitOps loop — single cluster](docs/assets/architecture/gitops-loop-single-cluster.png)

The conceptual single-cluster shape: image lands in registry → IAC repo bumps the tag → ArgoCD reconciles → cluster runs the new SHA. Git is the source of truth; nobody writes to the cluster directly.

![GitOps loop — multi cluster](docs/assets/architecture/gitops-loop-multi-cluster.png)

The same pattern at scale: one IAC repo with `dev/`, `staging/`, `prod/` overlays (or one per tenant), one ArgoCD `ApplicationSet`, N target clusters. Promotion and tenant isolation use the exact same machinery.

### DevSecOps gates

![DevSecOps gates](docs/assets/architecture/devsecops-gates.png)

Where each security control lives across the lifecycle: DEV → CI → REGISTRY → IAC → CLUSTER → OPS. **Magenta-bordered chips are already shipped today** by `AItizate/gh-actions-templates` or [`AItizate/forjate`](https://github.com/AItizate/forjate); the rest are recommendations you'd compose on top.

## How to use

Pin to a **major tag** (recommended) so chart updates here don't surprise your CI:

```yaml
jobs:
  build:
    permissions:
      contents: read
      id-token: write
    uses: AItizate/gh-actions-templates/.github/workflows/build-push-generic-template.yml@v1
    with:
      branch: main
      registry_url: ghcr.io
      repository_name: my-org/my-app
      image_tag: ${{ github.sha }}
      docker_file: ./Dockerfile
    secrets:
      registry_username: ${{ secrets.GHCR_USER }}
      registry_password: ${{ secrets.GHCR_TOKEN }}
      github_package_token: ${{ secrets.GITHUB_TOKEN }}
```

| Pin you can use | Behaviour |
|-----------------|-----------|
| `@v1` (recommended) | Rolls forward inside the v1 line. New features, no breaking changes. |
| `@v1.2.3` | Exact version. Never moves. |
| `@main` | Rolling latest. **May break without warning.** Use only for testing the next release. |

## Template catalog

| Template | Use it for | Source |
|----------|------------|--------|
| `build-push-generic-template.yml` | Build + **Trivy scan** + push to any generic Docker registry (since v1.1). One non-native platform, e.g. `linux/arm64` (since v1.2) | [.yml](.github/workflows/build-push-generic-template.yml) |
| `build-push-template.yml` | Build + push to AWS ECR | [.yml](.github/workflows/build-push-template.yml) |
| `build-push-ecr-template.yml` | Build + push to AWS ECR (alternate IAM flow) | [.yml](.github/workflows/build-push-ecr-template.yml) |
| `pr-validation-template.yml` | Conventional Commits validation on PRs (sticky comment + optional blocking) (since v1.1) | [.yml](.github/workflows/pr-validation-template.yml) |
| `release-tag-template.yml` | Create a Git tag + GitHub Release with auto-generated notes (since v1.1) | [.yml](.github/workflows/release-tag-template.yml) |
| `webhook-notification-template.yml` | Post a Slack-compatible JSON payload to any webhook URL (since v1.1) | [.yml](.github/workflows/webhook-notification-template.yml) |
| `deploy-template.yml` | `kubectl set image` on EKS (legacy — prefer GitOps) | [.yml](.github/workflows/deploy-template.yml) |

See the [CHANGELOG](CHANGELOG.md) for what's in each release and what's in progress.

### Building for another platform

`build-push-generic-template.yml` builds for the runner platform (`linux/amd64`) by default. Set `platforms` to build for one other platform, for example an arm64 image for a Raspberry Pi:

```yaml
    with:
      # ...same inputs as above...
      platforms: linux/arm64
```

The flow stays the same: build, scan with Trivy, then push. The pushed tag is a single-platform image, not a multi-platform manifest list.

- **One platform only.** The scan runs on a local image, and Docker cannot load a multi-platform build into its local store. A list such as `linux/amd64,linux/arm64` fails the job before the build. To publish several platforms, call the template once per platform with its own `image_tag`.
- **QEMU is off by default.** A Dockerfile that cross-compiles in a builder stage on `$BUILDPLATFORM` and only `COPY`s into the final stage needs no emulation. If the final stage `RUN`s commands, set `setup_qemu: true`. Emulated builds are much slower.

## Conventions

- **Each template is a single workflow file** that exposes its inputs/secrets contract via `workflow_call`.
- **No hardcoded environment values.** Everything is an input or a secret.
- **One responsibility per template.** Compose templates from the calling repo, don't fork them.
- **Breaking changes get a major version bump.** Consumers pinned to `@v1` won't see them; consumers on `@main` should expect to fix things occasionally.

## Examples in the wild

- [`AItizate/forjate`](https://github.com/AItizate/forjate) — uses these templates from its consumer repos and ships `sync-app-image.yml` to close the GitOps loop.

## Contributing

1. Fork or branch off `main`.
2. Make your change. If it's a new template, copy an existing one as a starting point and respect the `workflow_call` shape.
3. Update [`CHANGELOG.md`](CHANGELOG.md) under `## [Unreleased]`.
4. Open a PR. CODEOWNERS will pick it up.

Breaking changes welcome — they just have to be honest about it (new major version, CHANGELOG entry, migration note).

## License

[Apache 2.0](LICENSE) — use these workflows in any project, public or private. Attribution appreciated but not required.
