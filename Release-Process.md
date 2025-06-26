## Pre-release testing

Before releasing:

1. Ensure that `gradle e2e` is passing
   - Currently the only workflow that automatically runs the `e2e` is the [helm charts build](https://github.com/LF-Decentralized-Trust-labs/paladin/actions/workflows/release-charts.yaml)
   - Ensure it passes cleanly on `main` before cutting the release
2. TBC - what other pre-release testing should be completed?

## Release steps
- **[Release Orchestrator](workflows/release.yaml):**  
  Triggered by a version tag (e.g., `v1.2.3`), this workflow coordinates all release activities:
  - **[Release Docker Images](workflows/release-images.yaml):**  
    Builds and **publishes Docker images** tagged with the release version (e.g., `v1.2.3`) and `latest`.
    - **Registries:** 
      - `ghcr.io/<repository-owner>`.
      - `docker.io/<repository-owner>`.
    > `latest` is configurable 
  - **[Release Helm Chart](workflows/release-charts.yaml):**
    Packages and **publishes Helm charts** to the chart repository tagged with the release version (e.g., `v1.2.3`) and `latest`.
    > `latest` is configurable 
  - **[Release TypeScript SDK](workflows/release-typescript-sdk.yaml):**  
    Updates and **publishes the TypeScript SDK** to its registry:
    - **Version:** Defined in [package.json](../sdk/typescript/package.json).

### Releasing Options: 
1. **Automatic:** Push a Git tag in the format `vX.Y.Z` (e.g., `v1.2.3`), and the workflows handle the release, marking it as the latest.
2. **Manual:** Trigger the [release workflow](https://github.com/LF-Decentralized-Trust-labs/paladin/actions/workflows/release.yaml) via the GitHub Actions interface, specifying the version and selecting the "latest" option if needed.


## Manual Actions 🛠️
Workflows can also be triggered manually when needed. Available options include:

- **[Release Orchestrator](workflows/release.yaml)**
- **[Release Docker Images](workflows/release-images.yaml)**
- **[Release Helm Chart](workflows/release-charts.yaml)**
- **[Release TypeScript SDK](workflows/release-typescript-sdk.yaml)**
- **[Build Helm Chart](workflows/build-chart.yaml)**
- **[Build Docker Images](workflows/build-image.yaml)**  
- **[Cross-Platform Docker Image Build](workflows/cross-build-images.yaml)**  
 