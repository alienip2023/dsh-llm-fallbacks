# Fork Release Guide

This fork publishes GitHub Releases only. It does not publish the upstream npm package.

## Release flow

1. Add a changelog fragment under `.changes/unreleased/` using the English bullet format described in `.changes/unreleased/README.md`.
2. Run `pnpm release:prepare -- --patch` (or supply an explicit version), then `pnpm release:validate -- vX.Y.Z`, `pnpm test`, `pnpm typecheck`, and `pnpm build`.
3. Push the generated `release/vX.Y.Z` branch and open a PR to `main` titled `release vX.Y.Z`.
4. Merge the PR. The `Release` workflow validates and builds the version, pushes tag `vX.Y.Z`, and creates a GitHub Release from the matching `CHANGELOG.md` section.

The `Release prep` workflow can assemble and push the release branch. Open its PR manually with the required title and branch name; it does not need a PAT secret or permission to create pull requests.

## Install

Install the fork from GitHub in dsh, or use the local directory during development. The package manifest retains the upstream package name for compatibility; the fork's release workflow intentionally has no npm publish step.

## Recovery

If the GitHub Release workflow fails before creating the tag or release, fix the workflow or release data and rerun the failed workflow after checking whether the tag already exists. Do not publish this fork under the upstream npm package name.
