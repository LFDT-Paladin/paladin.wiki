# Release Guide

This guide explains how to release Paladin and what happens during the release process.

## Quick Release Guide

### How to Release

> Paladin is in pre-release development and follows a simplified versioning strategy: `v0.X.0` (only minor version bumps)

### Manual Release

If you need to trigger a release manually:

1. Go to [GitHub Actions Release Workflow](https://github.com/LF-Decentralized-Trust-labs/paladin/actions/workflows/release.yaml)
2. Click "Run workflow"
3. Enter the version tag (e.g., `v0.X.0`)
4. Choose whether to mark as latest
5. Click "Run workflow"

### CMD

Create and push a version tag:
```bash
git tag v0.X.0
git push origin v0.X.0
```
The release will be latest if the tag is higher than the latest tag.

## What Happens During Release

When you push a version tag, the following automated process begins:

### [Release Orchestrator](https://github.com/LF-Decentralized-Trust-labs/paladin/blob/main/.github/workflows/release.yaml)
The main release workflow coordinates all release activities and ensures everything happens in the correct order.

### [Docker Images](https://github.com/LF-Decentralized-Trust-labs/paladin/blob/main/.github/workflows/release-images.yaml)
- **Builds** cross-platform Docker images for `linux/amd64` and `linux/arm64`
- **Publishes** to multiple registries:
  - `ghcr.io/lf-decentralized-trust-labs/paladin`
  - `ghcr.io/lf-decentralized-trust-labs/paladin-operator`
  - `docker.io/lfdecentralizedtrust/paladin`
  - `docker.io/lfdecentralizedtrust/paladin-operator`
- **Tags** images with both the version (e.g., `v1.2.3`) and `latest`

### [Helm Charts](https://github.com/LF-Decentralized-Trust-labs/paladin/blob/main/.github/workflows/release-charts.yaml)
- **Builds** and validates Helm chart templates
- **Runs comprehensive E2E tests** using the release images:
  - Deploys Paladin operator and core components
  - Tests all example applications (swap, bond, zeto, privacy-storage, etc.)
  - Validates the complete deployment pipeline
  - **All tests must pass before the chart is published**
- **Publishes** charts to GitHub Pages helm repository
- **Creates** deployment artifacts (basenet.yaml, devnet.yaml, etc.)

### [TypeScript SDK](https://github.com/LF-Decentralized-Trust-labs/paladin/blob/main/.github/workflows/release-typescript-sdk.yaml)
- **Updates** package version to match release tag
- **Builds** and validates the SDK
- **Publishes** to npm as `@lfdecentralizedtrust/paladin-sdk`

### [Solidity Contracts](https://github.com/LF-Decentralized-Trust-labs/paladin/blob/main/.github/workflows/release-solidity-contracts.yaml)
- **Compiles** all smart contracts
- **Packages** ABIs and deployment artifacts
- **Attaches** to GitHub release

### [GitHub Release](https://github.com/LF-Decentralized-Trust-labs/paladin/blob/main/.github/workflows/release.yaml)
- **Creates** a GitHub release with the version tag
- **Attaches** all artifacts (Helm charts, contract ABIs)
- **Generates** release notes automatically
- **Marks** as latest release (if configured)

## Testing During Release

**All necessary testing happens automatically during the release process:**

### Core Code Tests
- Unit tests, integration tests, and component tests run as part of the build process
- These ensure the codebase is stable and functional

### E2E Tests
- Comprehensive end-to-end tests run in the Helm chart release workflow
- Tests the complete deployment pipeline using the actual release images
- Validates all example applications work correctly

### Local E2E Testing
If you want to test locally before releasing:
```bash
./gradlew e2e
```
This runs the same comprehensive E2E test suite that runs during the release process.

### What Gets Tested
- ✅ Paladin core functionality
- ✅ Operator deployment and operation
- ✅ All example applications (swap, bond, zeto, privacy-storage, etc.)
- ✅ Helm chart deployment and configuration
- ✅ Docker image functionality

## Release Artifacts

After a successful release, the following artifacts are available:

* Docker Images:
  * ghcr:
    * `ghcr.io/lf-decentralized-trust-labs/paladin:vX.Y.Z`
    * `ghcr.io/lf-decentralized-trust-labs/paladin-operator:vX.Y.Z`
  * Dockerhub:
    * `lfdecentralizedtrust/paladin:vX.Y.Z`
    * `lfdecentralizedtrust/paladin-operator:vX.Y.Z`
* Helm Charts
  * `https://lf-decentralized-trust-labs.github.io/paladin`
  * `https://lf-decentralized-trust-labs.github.io/paladin-operator-crd`
* TypeScript SDK
    `@lfdecentralizedtrust/paladin-sdk@vX.Y.Z`
* Contract ABIs
  * Available as attachments in the GitHub release
  * Can be downloaded and used for smart contract interactions

## Best Practices

1. **Test on main first**: Ensure all tests pass on the main branch before creating a release
2. **Use semantic versioning**: Follow `vX.Y.Z` format (e.g., `v1.2.3`)
3. **Review release notes**: Check the auto-generated release notes and update if needed
4. **Monitor the release**: Watch the GitHub Actions to ensure all steps complete successfully
5. **Verify artifacts**: After release, verify that all artifacts are accessible and functional