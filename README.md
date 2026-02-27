# Mattermost ARM64 Docker Mirror

This project mirrors Mattermost Docker images for ARM64 and publishes them to Docker Hub:

- `dotgrow/mattermost-enterprise-edition-arm64`
- `dotgrow/mattermost-team-edition-arm64`

## Why This Exists

Mattermost does not provide official ARM64 container images. This repository bridges that gap by automatically building and publishing ARM64 images based on upstream Mattermost releases.

## What It Does

1. Checks the latest release from `mattermost/mattermost` once per day.
2. For each edition (enterprise and team), resolves the matching ARM64 release package.
3. Skips work if that release tag already exists in Docker Hub.
4. Builds and publishes ARM64 images when a new release appears.

Published tags:

- `latest`
- `<version>`
- `<version>-arm64`

## Schedule

- Runs daily via GitHub Actions.
- Can also be triggered manually with `workflow_dispatch`.

## Workflow

- [`.github/workflows/mattermost-arm64.yml`](/Users/daniel/Projects/dotGrow/mattermost-mirror-arm64/.github/workflows/mattermost-arm64.yml)
