# Reusable workflows

Org-level reusable GitHub Actions workflows for ql4b repositories.

## `terraform-module-ci.yml`

The shared CI + release pipeline for ql4b Terraform modules. It runs:

- **Validate** (every PR and push): a release-config guard, optional Node
  package checks and committed-bundle verification, `terraform fmt`, `init`,
  `validate`, `tflint`, unit tests (`terraform test`), and `checkov`.
- **Docs** (pull requests): regenerates `README.md` with a pinned
  `terraform-docs`. On a same-repo PR it commits the result to the PR branch;
  on Dependabot and fork PRs (read-only token) it fails if `README.md` is stale.
  The bot's push starts a new run, which GitHub holds for approval; approve it
  to get checks on the PR's final commit. Do not add `[skip ci]` to that commit:
  squash merges copy PR commit messages into the merge commit on `main`, where
  it would skip the release.
- **Semantic Release** (push): pushes a version tag and creates a GitHub
  release with the notes.

**Nothing pushes to the default branch.** A ruleset that requires a pull
request for every change to `main` can stay on with no bypass actor for CI.
Release notes live in GitHub Releases; no `CHANGELOG.md` is committed.

A top-level `concurrency` group serializes runs per-ref so docs commits and
release tags from runs started in quick succession don't collide.

### Usage

Add a thin caller workflow to the module repo at
`.github/workflows/release.yml`, pinned by commit SHA (Dependabot's
`github-actions` updater bumps it):

```yaml
name: Release

on:
  push:
    branches:
      - main
      - "+([0-9])?(.{+([0-9]),x}).x"
  pull_request:
    branches:
      - main
    types:
      - opened
      - synchronize
      - reopened

permissions:
  contents: read

jobs:
  ci:
    uses: ql4b/.github/.github/workflows/terraform-module-ci.yml@<sha> # main
    permissions:
      contents: write      # docs commit on PR branches; release tag
      issues: write        # semantic-release comments
      pull-requests: write # semantic-release comments
    secrets: inherit
```

The caller owns the `on:` triggers; the reusable workflow still reads
`github.event_name` to choose which jobs run.

### Module requirements

- `.releaserc.yml` must not list `@semantic-release/changelog` or
  `@semantic-release/git` (Validate fails if it does). Typical plugins:
  `commit-analyzer`, `release-notes-generator`, `github`.
- `.terraform-docs.yml` should set `settings.lockfile: false`, so the Providers
  table does not list resolved provider versions and dependency bumps do not
  change `README.md`.
- To run terraform-docs locally, use the same version as
  `terraform_docs_version`, or let the Docs job commit it to your PR.

### Inputs

| Input | Default | Purpose |
|-------|---------|---------|
| `terraform_version` | `~> 1.7` | setup-terraform version constraint |
| `working_dir` | `.` | directory to run terraform/terraform-docs in |
| `checkov_skip` | `CKV_TF_1,CKV_AWS_382` | comma-separated Checkov check IDs to skip |
| `unit_test_filter` | `tests/unit.tftest.hcl` | `terraform test` filter; empty string skips unit tests |
| `tflint_version` | `v0.66.0` | TFLint release |
| `terraform_docs_version` | `v0.25.1` | terraform-docs release; change with `terraform_docs_sha256` |
| `terraform_docs_sha256` | (v0.25.1 linux-amd64) | checksum of the terraform-docs tarball |
| `node_dir` | `""` | Node package in the module: `npm ci`, `typecheck`, `test` |
| `node_version` | `22` | Node.js for `node_dir` and semantic-release |
| `bundle_path` | `""` | committed build output; rebuilt from `node_dir` and diffed |
| `run_docs` | `true` | run the Docs job on pull requests |
| `run_release` | `true` | run semantic-release on push |

Override only what differs from the defaults:

```yaml
jobs:
  ci:
    uses: ql4b/.github/.github/workflows/terraform-module-ci.yml@<sha> # main
    with:
      terraform_version: "~> 1.9"
      checkov_skip: "CKV_TF_1"
      node_dir: handler
      bundle_path: assets/edge/index.js
    secrets: inherit
```

### Migrating a module from an earlier pin

1. Remove `@semantic-release/changelog` and `@semantic-release/git` from
   `.releaserc.yml`, and delete `CHANGELOG.md` (history stays in GitHub
   Releases and in git).
2. Set `settings.lockfile: false` in `.terraform-docs.yml`.
3. Bump the caller's pin and add the job-level `permissions` above.

### Versions

Actions are pinned by commit SHA; tools (`tflint`, `terraform-docs`,
`semantic-release` and its plugins) by exact version. semantic-release 26.x
requires Node 26.13 or later: raise `node_version` with it.
